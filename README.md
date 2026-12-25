# Кредитный скоринг: промышленное развёртывание с MLOps-циклом

Итоговый проект (сессионное задание) по дисциплине "Автоматизация процессов доставки и развертывания моделей машинного обучения". Основа — итоговый проект по дисциплине "Автоматизация процессов разработки и тестирования моделей машинного обучения": PD-модель дефолта по кредитным картам (данные UCI Default of Credit Card Clients, 30000 клиентов). Новая модель — нейросеть в ONNX, сервис работает в Managed Kubernetes VK Cloud, инфраструктура описана в Terraform, выкатка идёт через GitHub Actions, Istio и Flagger, мониторинг на Prometheus, Grafana и Loki, дрифт считает Evidently, переобучение запускает Airflow.

Как устроена система: [docs/architecture.md](docs/architecture.md). Реакция на алерты: [docs/runbook.md](docs/runbook.md).

## Структура

```text
credit-scoring-mlops/
├── .github/workflows/             # build-and-test, deploy-staging, deploy-production, canary-release, rollback, mirror-images
├── airflow/dags/                  # DAG переобучения и DAG запуска по дрифту
├── data/                          # исходные данные под DVC, выборки train и test, набор Great Expectations (первая часть курса про разработку и тестирование)
├── deployment/
│   ├── docker/                    # многостадийные Dockerfile: backend, frontend, trainer, drift, mlflow
│   ├── kubernetes/                # kustomize: base и overlays staging, production
│   ├── mlops/                     # MLflow и Airflow в кластере k8s
│   ├── monitoring/dashboards/     # дашборды Grafana
│   ├── platform/                  # Istio, Flagger, gateway, права CI
│   └── seldon/                    # Seldon Core: operator и SeldonDeployment
├── docs/                          # архитектура, runbook
├── infrastructure/                # Terraform: modules (network, kubernetes, storage, monitoring), environments (staging, production)
├── loadtest/                      # Locust, генератор трафика с дрифтом
├── models/                        # нейросеть: nn/model.pt, nn/model.onnx, nn/model.int8.onnx, nn/model.pruned.onnx;
│                                  # модели sklearn: credit_default_model.pkl (первая часть курса про разработку и тестирование)
├── notebooks/                     # EDA и эксперименты (первая часть курса про разработку и тестирование)
├── reports/                       # бенчмарки, нагрузочный тест, логи демонстраций (reports/demo)
├── scripts/                       # deploy.sh, wait_canary.sh, smoke_test.sh, check_alerts.sh
├── src/
│   ├── api/                       # FastAPI: app.py, seldon_app.py (протокол Seldon), model_store.py, prediction_log.py (Redis)
│   ├── data/, features/           # загрузка, очистка, валидация Great Expectations, признаки (первая часть курса про разработку и тестирование)
│   ├── models/                    # нейросеть, ONNX, оптимизация, бенчмарк: nn.py, train_nn.py, onnx_conversion.py, optimize.py, benchmark.py;
│   │                              # модели sklearn: train.py, pipeline.py, predict.py, metrics.py (первая часть курса про разработку и тестирование)
│   ├── monitoring/                # evidently_drift.py — data drift, concept drift, качество по версиям;
│   │                              # drift.py — PSI (первая часть курса про разработку и тестирование)
│   └── pipelines/retrain.py       # переобучение и сравнение с production-моделью
├── tests/                         # pytest: API, нейросеть и ONNX, признаки, данные, валидация, метрики, PSI
└── dvc.yaml, params.yaml          # стадии prepare, train, train_nn, convert_onnx, optimize
```

## Этап 1. Модель для продакшена

На этом этапе модель готовится к работе в сервисе и выбирается железо для неё. Подробный отчёт лежит в [reports/performance.md](reports/performance.md).

Вместо моделей sklearn из первой части курса обучается небольшая нейросеть на PyTorch с двумя скрытыми слоями (src/models/nn.py). Вся предобработка встроена в саму модель, поэтому сервис передаёт ей 23 признака клиента как есть. ROC-AUC на тестовой выборке 0.7745.

Для сервиса модель переводится в формат ONNX (src/models/onnx_conversion.py). Скрипт сравнивает прогнозы ONNX и PyTorch на тестовой выборке и останавливает сборку, если они расходятся. У нашей модели прогнозы совпали.

Затем модель ускоряется (src/models/optimize.py). Перевод весов в int8 вдвое уменьшает модель и ускоряет обработку пакета запросов на 22%, а ROC-AUC теряет всего 0.0014. Эта версия потом участвует в A/B-тесте. Обнуление половины весов (pruning) ничего не дало, потому что ONNX Runtime всё равно перемножает полные матрицы.

Для выбора железа модель и API замерялись в разных конфигурациях. ONNX Runtime отвечает на одиночный запрос в 5 раз быстрее PyTorch. Видеокарта для такой маленькой модели медленнее процессора, потому что перенос данных на карту занимает больше времени, чем сам расчёт. API на одном ядре выдерживает 754 запроса в секунду, на двух 1362, на четырёх 2213. Поэтому в кластере используются обычные узлы без GPU, а при росте нагрузки добавляются поды с одним ядром.

Проверка в облаке шла 20 минут при 400 одновременных пользователях. Кластер сам увеличил число подов с 2 до 8 и добавил узлы, к концу теста API обрабатывал около 2200 запросов в секунду. Из 2.2 млн запросов ни один не завершился ошибкой, 95% ответов пришли быстрее чем за 430 мс.

```bash
dvc repro                                # данные, модели sklearn (первая часть курса про разработку и тестирование), нейросеть, ONNX, оптимизация
python -m src.models.benchmark           # reports/benchmark.md
./loadtest/run_local.sh 2                # нагрузочный тест образа backend с лимитом 2 CPU
DURATION=20m HOST_HEADER=api.<LB>.nip.io ./loadtest/run_cluster.sh   # нагрузочный тест production в кластере, 20 минут
```

## Этап 2. Инфраструктура как код

Инфраструктура описана в Terraform (infrastructure/), что и зачем она создаёт, рассказано в [docs/architecture.md](docs/architecture.md#инфраструктура).

```bash
./infrastructure/scripts/tf.sh production init
./infrastructure/scripts/tf.sh production apply
```

tf.sh берёт логин VK Cloud, токен Telegram-бота и ключи S3 для state из ~/.config/vkcs/credit-scoring.env.

## Этап 3. Контейнеры и Kubernetes

Каждый компонент системы собирается в свой образ: API, frontend, обучение, мониторинг дрифта и MLflow (deployment/docker). Сборка многостадийная. Зависимости и модель готовятся в отдельных стадиях, а в итоговый образ копируется только то, что нужно для работы. Модель нужной версии сборка забирает из S3 через DVC, поэтому образ всегда собран с известной версией модели.

В кластере API работает как Deployment (deployment/kubernetes). Новая версия заменяет старую постепенно (rolling update), и сервис при этом не прерывается. Настройки, например какую модель загружать и каким клиентам отдавать модель B, лежат в ConfigMap, а ключи S3 в Secret, поэтому их можно менять без пересборки образа. Снаружи запросы приходят через Ingress и шлюз Istio на Service API. Как приложение устроено в кластере, рассказано в [docs/architecture.md](docs/architecture.md#приложение).

## Этап 4. CI/CD

Каждое изменение идёт в production одним путём (.github/workflows). Сначала build-and-test проверяет код, данные и уязвимости и собирает образы. Затем deploy-staging выкатывает новую версию в staging способом blue-green и прогоняет smoke-тесты. После ручного подтверждения deploy-production выкатывает ту же версию в production через canary. Если метрики новой версии ухудшились, Flagger сам возвращает трафик на прежнюю версию, а через 5 минут после выкатки CI проверяет, что нет критических алертов. Ещё два workflow выкатывают новую модель без пересборки образа (canary-release) и откатывают выкатку вручную (rollback). Все шаги подробно описаны в [docs/architecture.md](docs/architecture.md#доставка).

Последний запуск deploy-production в GitHub Actions красный. Стенд работал в VK Cloud на бонусные баллы, они закончились во время этого запуска, и выкатка не дошла до кластера. В последнем коммите менялись только документация и мелкие настройки, а вся система до этого прошла полный пайплайн, включая выкатку в production: [запуск deploy-production](https://github.com/alexxkn/credit-scoring-mlops/actions/runs/51810843595).

## Этап 5. Мониторинг

Мониторинг нужен, чтобы узнать о проблеме раньше пользователей и сразу понять, что делать. Prometheus собирает метрики API и кластера, Loki собирает логи подов, а Grafana показывает их на трёх дашбордах: работа API, дрифт и качество модели, логи. На метрики и логи настроены 10 алертов, например на недоступность API, рост ошибок, задержку и дрифт данных. Уведомления приходят в Telegram, и в каждом есть ссылка на раздел [runbook](docs/runbook.md) с порядком действий. Подробнее в [docs/architecture.md](docs/architecture.md#мониторинг).

## Этап 6. Дрифт и управление моделями

Модель со временем устаревает, потому что меняются клиенты. Чтобы это заметить, API записывает каждый запрос вместе с прогнозом в журнал, а настоящий исход приходит позже через POST /feedback. Раз в час drift-monitor с помощью Evidently сравнивает свежие запросы с данными, на которых обучалась текущая модель, и проверяет качество на запросах с известным исходом. Результаты видны на дашборде, а при дрифте срабатывают алерты. Подробнее в [docs/architecture.md](docs/architecture.md#дрифт-и-переобучение).

Новую модель сначала проверяют на части клиентов. API отдаёт 20% клиентов квантованную модель nn-v1-int8, а остальным основную nn-v1, причём один клиент всегда получает одну и ту же модель. drift-monitor считает качество каждой модели отдельно, поэтому модели сравниваются на одном потоке запросов. Тот же сценарий собран и на Seldon Core, где к двум моделям добавлена третья, теневая: она получает копию запросов, но клиентам не отвечает. Подробнее в [docs/architecture.md](docs/architecture.md#обработка-запросов).

Все версии моделей хранятся в S3 и регистрируются в MLflow, а какая из них сейчас работает в production, записано в файле production.json рядом с ними.

## Этап 7. Переобучение и масштабирование

Переобучение запускается в Airflow раз в неделю, а если drift-monitor нашёл дрифт, то раньше, но не чаще раза в сутки. Новая модель обучается на исходных данных вместе с ответами из журнала и выкатывается, только если на одних и тех же данных она лучше текущей. Выкатка идёт через тот же canary, что и выкатка кода, поэтому неудачная модель откатится сама. После успешной выкатки Airflow записывает её версию в production.json.

Под нагрузкой число подов API растёт от 2 до 8, а когда подам не хватает места, кластер добавляет узлы. Повторные запросы с теми же данными отдаются из кеша Redis без расчёта. Географической репликации нет, кластер работает в одной зоне доступности VK Cloud. Поды API распределены по разным узлам, поэтому отказ одного узла сервис не останавливает.

## Развёртывание с нуля

```bash
./infrastructure/scripts/tf.sh production apply      # сеть, кластер, PostgreSQL, бакеты, мониторинг
./deployment/platform/install.sh                     # Istio, Flagger, gateway, права CI
AIRFLOW_ADMIN_PASSWORD=... ./deployment/mlops/install.sh   # MLflow, Airflow
```

Чтобы CI мог собирать образы и выкатывать их в кластер, в настройках репозитория GitHub заводятся секреты KUBECONFIG_B64, APP_S3_ACCESS_KEY, APP_S3_SECRET_KEY, DVC_AWS_ACCESS_KEY_ID, DVC_AWS_SECRET_ACCESS_KEY и переменная INGRESS_HOST. После этого push в main собирает образы и выкатывает staging, а после подтверждения и production. Seldon ставится после первой выкатки в production: ./deployment/seldon/install.sh.

Сторонние образы узлы берут из зеркала в GHCR (workflow mirror-images).

## Демонстрация работы

Логи и вывод команд лежат в reports/demo.

- Дрифт (drift-baseline.log, drift-shifted.log): сначала в API отправили обычных клиентов из тестовой выборки, дрифта не было, и качество осталось на уровне теста. Затем отправили клиентов, у которых генератор сдвинул три признака (LIMIT_BAL, PAY_0, BILL_AMT1) и изменил связь признаков с дефолтом. Evidently нашёл именно эти три признака, ROC-AUC упал с 0.77 до 0.56, и в Telegram пришли алерты CreditDataDrift и CreditConceptDrift.
- A/B (ab-test.txt): из 200 разных клиентов 42 получили nn-v1-int8, остальные nn-v1. ROC-AUC у nn-v1 0.779, у nn-v1-int8 0.777, то есть квантованная модель почти не уступает.
- Переобучение (retraining.txt): после сдвинутого трафика переобучение запустили вручную. Новая модель на свежих данных оказалась лучше nn-v1 (ROC-AUC 0.764 против 0.730), прошла canary и стала production-моделью.
- Автономный цикл (auto-retraining.txt): ночью Airflow сам увидел дрифт и запустил переобучение, и новая модель прошла canary и стала production-моделью без участия человека. Логи обоих запусков сняты до перехода canary на шаги по 20% каждые 30 секунд, поэтому в них шаги по 10% раз в минуту.
- Откат (rollback.txt): canary-release с моделью nn-broken, которая всем клиентам предсказывает дефолт. Уже на первом шаге Flagger увидел, что доля прогнозов дефолта у новой версии 100%, и после двух неудачных проверок вернул весь трафик на прежнюю модель.
- Seldon (seldon.txt): из 200 запросов 183 обработал main и 17 — challenger, shadow получил все 200.

Скриншоты (reports/screenshots):

- Grafana, API под итоговым нагрузочным тестом: рост до 2200 запросов/с, 0% 5xx, HPA до 8 подов, задержка падает после добавления узла.

  ![Grafana API](reports/screenshots/grafana-api.png)
- Grafana, дрифт и качество модели за 30 часов: сдвинутый трафик, затем обычный.

  ![Grafana дрифт](reports/screenshots/grafana-drift.png)
- Telegram: алерт о дрифте и сообщение о восстановлении со ссылкой на раздел runbook.

  ![Telegram](reports/screenshots/telegram-alerts.png)
- Airflow: оба DAG и автономный запуск переобучения.

  ![Airflow DAG](reports/screenshots/airflow-dags.png)
  ![Airflow запуск](reports/screenshots/airflow-run.png)
- MLflow: запуски переобучения, метрики кандидата и production-модели, три версии CreditScoringNN в реестре.

  ![MLflow запуски](reports/screenshots/mlflow-runs.png)
  ![MLflow запуск](reports/screenshots/mlflow-run.png)
  ![MLflow реестр](reports/screenshots/mlflow-registry.png)
