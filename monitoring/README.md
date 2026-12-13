# Практическая работа №14 — мониторинг Docker VM

## Состав

- `compose.yml` — Prometheus, Grafana, Node Exporter, cAdvisor и ограниченный контейнер нагрузки.
- `prometheus.yml` — три scrape target: Prometheus, `node`, `cadvisor`.
- `datasources.yml` и `dashboard-provider.yml` — автоматическая настройка Prometheus и provisioning дашборда.
- `dashboard.json` — пять панелей CPU/RAM VM и контейнеров, а также состояния targets.
- `.env.example` — шаблон параметра Grafana; реальный `.env` не публикуется.

## Запуск

На Linux VM создайте локальный файл `.env` и задайте длинный уникальный пароль администратора Grafana. Затем выполните:

```bash
docker compose config -q
docker compose pull
docker compose up -d
docker compose ps
```

Сервисы привязаны к loopback VM. Для доступа с хоста используйте SSH-туннель к портам 9090 и 3000. Node Exporter слушает 9100, cAdvisor — 18080; эти endpoints доступны только локально внутри VM. На маломощной VM job cadvisor опрашивается раз в минуту с тайм-аутом 45 секунд: полный ответ содержит метрики всех контейнеров и может занимать десятки секунд. Для cAdvisor отключены ненужные в этом задании дисковые и сетевые метрики, CPU/RAM остаются включены.

## Проверка

В Prometheus откройте `/api/v1/targets`: цели `prometheus`, `node` и `cadvisor` должны иметь `health=up`. Grafana автоматически загружает дашборд `DevOps VM — Семенов` из JSON. Экспорт дашборда хранится в `dashboard.json`.

Сценарий нагрузки выполняется только в `monitoring-demo`: 64 MiB выделенной памяти, 120 секунд вычислительного цикла, лимит 0.5 CPU и 128 MiB RAM. Сравните PromQL и `docker stats --no-stream` до, во время и после теста.

Для проверки недоступности остановите Node Exporter, подождите 35–45 секунд и запросите `up{job="node"}`. При работающих остальных целях ожидается 0; после `docker compose start node-exporter` значение возвращается к 1 после следующего scrape.

Сохранение данных проверено циклом `docker compose down` и `docker compose up -d` без `-v`: именованные volumes `grafana-data` и `prometheus-data` сохраняются. Команда `down -v` удаляет данные и для обычного перезапуска не применяется.

## Результат выполнения

На VM все пять контейнеров запущены; все три Prometheus targets были UP. Контролируемая нагрузка дала около 50% CPU одного ядра и 77.6 MiB RAM контейнера; после 120 секунд память вернулась примерно к 10.3 MiB. При остановке Node Exporter наблюдалось `node=0`, остальные цели оставались `1`, после старта снова `node=1`. Dashboard API подтвердил пять панелей и один Prometheus datasource. История метрик сохранилась после `down/up`.

Приватный `.env`, пароль Grafana, Terraform state/планы и данные volumes в Git не входят.
