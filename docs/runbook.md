# Runbook: реагирование на алерты

Алерты приходят в Telegram (@mifiroboalertbot) из Alertmanager. В каждом сообщении есть ссылка на раздел этого документа.

Grafana, Alertmanager и Airflow наружу не открыты, к ним подключаемся через port-forward:

```bash
source ~/.config/vkcs/credit-scoring.env
export KUBECONFIG=~/.kube/credit-scoring-prod.yaml
kubectl -n monitoring port-forward svc/kube-prometheus-stack-grafana 3000:80
kubectl -n monitoring port-forward svc/kube-prometheus-stack-alertmanager 9093:9093
kubectl -n mlops port-forward svc/airflow-api-server 8080:8080
```

После этого Grafana открывается на http://localhost:3000, Alertmanager на http://localhost:9093, Airflow на http://localhost:8080. Каждая команда port-forward работает, пока открыт терминал. В Grafana входим пользователем admin, пароль показывает `./infrastructure/scripts/tf.sh production output -raw grafana_admin_password`. В Airflow тоже admin, пароль лежит в ~/.config/vkcs/credit-scoring.env, после source его показывает `echo "${AIRFLOW_ADMIN_PASSWORD}"`.

Дашборды Grafana:

- Credit Scoring API;
- Credit Scoring: дрифт и качество модели;
- Credit Scoring: логи.

Сначала убеждаемся по дашбордам и логам, что алерт настоящий, и оцениваем, задеты ли клиенты. Потом восстанавливаем сервис, например откатываем версию или добавляем поды. Причину ищем уже после восстановления.

## CreditApiDown

Prometheus не может собрать метрики ни с одного пода API в namespace. Скорее всего, клиенты получают ошибки.

1. Смотрим поды и последние события:
   ```bash
   kubectl -n credit-scoring-prod get pods -l 'app in (credit-scoring-api-primary, credit-scoring-api)'
   kubectl -n credit-scoring-prod get events --sort-by=.lastTimestamp | tail -20
   ```
2. Если под в CrashLoopBackOff, смотрим его логи командой `kubectl -n credit-scoring-prod logs deploy/credit-scoring-api-primary -c api --previous`. Чаще всего модель по MODEL_URI не скачалась из S3. Тогда проверяем ключи в секрете credit-scoring-secrets и что версия есть в бакете mifirobo-prod-models.
3. Если сервис сломала последняя выкатка, запускаем workflow rollback с mode=version и указываем прошлый тег образа или версию модели.
4. Если поды в состоянии Pending, им не хватает узлов. Проверяем `kubectl get nodes` и max_size группы app в Terraform. Автомасштабирование добавляет узел за 3–5 минут.

## CreditApiHighErrorRate

Больше 2% ответов API за 5 минут завершились ошибкой 5xx.

1. Открываем дашборд Credit Scoring: логи и на панели "Ошибки и предупреждения" смотрим текст исключения.
2. Если ошибки начались во время canary, Flagger откатит версию сам. Если новая версия уже стала primary, запускаем rollback с mode=version.
3. Недоступный Redis ошибок не вызывает, API просто работает без кеша. Если ошибки связаны с S3 или моделью, действуем как в CreditApiDown, пункт 2.

## CreditApiHighLatency

Уже 10 минут каждый двадцатый запрос /predict отвечает дольше 300 мс (p95). Обычно ответ занимает единицы миллисекунд.

1. На дашборде API смотрим панели "Поды API" и "CPU подов API". Если CPU упирается в лимит в 1 ядро, HPA должен добавить поды, это видно в `kubectl -n credit-scoring-prod get hpa`.
2. Если HPA уже дошёл до максимума, поднимаем maxReplicas в deployment/kubernetes/base/api-hpa.yaml и выкатываем.
3. Если задержка растёт без нагрузки на CPU, смотрим панель "Инференс ONNX, p95" и Redis. Каждое обращение к недоступному Redis ждёт таймаут 200 мс, подробнее в CreditRedisUnavailable.

## CreditDefaultRateShift

Доля прогнозов "дефолт" за последний час в 1.5 раза выше, чем за прошлые сутки. Сервис при этом работает, изменились либо клиенты, либо модель.

1. На дашборде дрифта проверяем, сдвинулись ли признаки и вероятности.
2. Если недавно менялась модель (поле model_version на дашборде API), сравниваем её с прошлой версией и при сомнениях откатываем через rollback с mode=version.
3. Если сдвинулись сами входные данные, согласуем это с бизнесом. Переобучение по дрифту запустится само.

## CreditApiPodRestarting

Под API перезапустился больше 2 раз за 30 минут.

1. Причину последнего завершения показывает `kubectl -n credit-scoring-prod describe pod <pod>`. Если это OOMKilled, поднимаем limits.memory, сейчас лимит 512 МБ.
2. Если не проходит liveness-проба, смотрим логи пода перед рестартом с флагом `--previous`.

## CreditDataDrift

Evidently нашёл сдвиг больше чем у 10% признаков или в распределении прогнозов. Клиенты это сразу не почувствуют, но модель начнёт ошибаться чаще.

1. На дашборде дрифта смотрим, какие признаки сдвинулись. Полный HTML-отчёт Evidently лежит в бакете mifirobo-prod-reports по пути drift/<время>/drift_report.html.
2. Если сдвинулись один-два признака из-за ошибки выгрузки, например сумма пришла в другой валюте, это чинится на стороне источника данных, а не переобучением.
3. Если клиенты действительно изменились, Airflow сам запустит переобучение в течение часа, но не чаще раза в сутки. Запустить его сразу можно вручную в Airflow: DAG credit_scoring_retraining с conf {"reason": "drift"}.

## CreditConceptDrift

ROC-AUC на запросах с известным исходом упал больше чем на 0.05 по сравнению с тестовой выборкой. Модель хуже отличает надёжных клиентов от ненадёжных, и решения о выдаче становятся хуже.

1. На дашборде дрифта смотрим панель "Качество на размеченных ответах" и сколько таких ответов в окне (credit_labeled_rows). ROC-AUC считается, только когда их не меньше 500.
2. Если идёт A/B-тест, сравниваем версии модели по credit_model_roc_auc_by_version.
3. Запускаем переобучение, как в CreditDataDrift, пункт 3. Новая модель выкатится, только если на свежих данных она лучше текущей и прошла canary.

## CreditDriftMonitorStale

CronJob drift-monitor больше 2 часов не присылал метрики, и дрифт сейчас никто не проверяет.

1. Смотрим `kubectl -n credit-scoring-prod get cronjob,jobs -l app=drift-monitor` и логи последнего job.
2. Чаще всего в журнале Redis меньше 200 записей, и тогда job пишет skipped и метрики не отправляет. Другие причины — нет доступа к S3 или Pushgateway.

## CreditApiErrorLogs

Алерт Loki срабатывает, когда в логах API больше 10 записей уровня ERROR за 5 минут.

1. Открываем дашборд Credit Scoring: логи, панель "Ошибки и предупреждения".
2. Дальше действуем по тексту ошибки, как в CreditApiHighErrorRate.

## CreditRedisUnavailable

Алерт Loki срабатывает, когда API пишет в логи предупреждения о недоступном Redis. API продолжает отвечать без кеша, но не записывает журнал предсказаний и ответы /feedback, поэтому мониторинг дрифта и переобучение не получают новых данных.

1. Смотрим `kubectl -n credit-scoring-prod get pods -l app=redis` и логи Redis.
2. Если под Redis не запускается из-за диска, проверяем PVC data-redis-0.
3. Данных за время простоя в журнале не будет, поэтому отчёт о дрифте за этот период строится по меньшему окну.
