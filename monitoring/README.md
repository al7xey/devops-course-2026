# Практическая работа №14 — мониторинг Docker VM

## Состав

- `compose.yml` — Prometheus, Grafana, Node Exporter, cAdvisor и ограниченный контейнер нагрузки.
- `prometheus.yml` — scrape targets Prometheus, `node` и `cadvisor`.
- `datasources.yml` и `dashboard-provider.yml` — автоматическая настройка Prometheus и provisioning дашборда.
- `dashboard.json` — пять панелей CPU/RAM VM и контейнеров, а также состояния targets.
- `.env.example` — шаблон параметра Grafana; реальный `.env` не публикуется.

## Запуск

На Linux VM создайте локальный `.env` и задайте уникальный пароль Grafana. Затем выполните:

```bash
docker compose config -q
docker compose pull
docker compose up -d
docker compose ps
```

Сервисы привязаны к loopback VM. Для доступа с хоста используйте SSH-туннель к портам 9090 и 3000. Node Exporter слушает 9100, cAdvisor — 18080; эти endpoints доступны только локально внутри VM. Из-за стоимости полного cAdvisor scrape для малого стенда job `cadvisor` опрашивается раз в минуту с timeout 45 секунд. После отключения дисковых, сетевых и process-метрик проверенный ответ стал занимать около 9 секунд. CPU и RAM остаются включены.

## Проверка

В Prometheus откройте `/api/v1/targets`: цели `prometheus`, `node` и `cadvisor` должны иметь health=up. Grafana автоматически загружает дашборд `DevOps VM — Семенов` из JSON. Для cAdvisor CPU применяется `rate(...[5m])`, чтобы окно покрывало несколько scrape. JSON дашборда хранится в `dashboard.json`.

Нагрузка выполняется только в `monitoring-demo`: 64 MiB выделенной памяти, 120 секунд вычислительного цикла, лимит 0.5 CPU и 128 MiB RAM. Сравните CPU/RAM до, во время и после теста через PromQL и `docker stats --no-stream`.

Для проверки отказа остановите Node Exporter, подождите 35–45 секунд и запросите `up{job="node"}`. При работающих остальных целях ожидается 0; после `docker compose start node-exporter` значение возвращается к 1 после следующего scrape.

Для проверки сохранения данных выполните `docker compose down`, затем `docker compose up -d` без `-v`. Именованные volumes `grafana-data` и `prometheus-data` сохраняются. Команда `down -v` удаляет данные и не применяется в обычном цикле.

## Результат выполнения

На VM все пять контейнеров запущены; все три Prometheus targets были UP. Контролируемая нагрузка дала около 50% CPU одного ядра и 77.6 MiB RAM контейнера; после 120 секунд память вернулась примерно к 10.3 MiB. Остановка Node Exporter дала `node=0` при двух остальных целях `1`; после старта снова `node=1`. Dashboard API подтвердил пять панелей и один Prometheus datasource. История Prometheus сохранилась после `down/up`.

Приватный `.env`, пароль Grafana, Terraform state/планы и данные volumes в Git не входят.
