# Практическая работа №14 — мониторинг VM

В monitoring/ находятся точные Compose, prometheus.yml, datasources.yml из PDF и подготовленный dashboard.json с пятью панелями. Дополнительный dashboard-provider.yml позволяет provision дашборда при соответствующем монтировании; базовый Compose сохранён как в задании.

Compose проверен командой docker compose config -q. Стек на VM не развёрнут: VM запущена через VirtualBox, но SSH на NAT-порту 2222 не завершает обмен banner. Хостовый Docker Desktop не подменяет требуемую VM: host networking и пути /sys,/var/lib/docker должны относиться к её Linux.

После восстановления SSH скопировать monitoring/ в ~/monitoring VM. Проверить promtool и запустить docker compose up -d. Доступ через SSH-туннели loopback 9090/3000; Grafana пароль изменить локально, не коммитить. Импортировать dashboard.json.

Нагрузка: 64 МиБ и занятое ожидание 120 секунд только в monitoring-demo с cpus=0.5 и mem_limit=128m. До/во время/после получить PromQL и docker stats. Фактических измерений пока нет.

CPU VM усредняется по всем логическим CPU, CPU контейнера выражен относительно одного ядра; на двухъядерной VM 50% ядра соответствует примерно 25% VM. Rate усредняет окно 1m, поэтому спад задерживается. RAM использует MemAvailable, контейнер — working set. up=0 означает отказ опроса конкретного target, а не выключение VM. Down сохраняет именованные тома, down -v их удаляет. JSON дашборда не содержит исторические метрики.
