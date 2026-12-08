# DevOps Monitoring

Практическая работа № 14. Наблюдаемость.

## Компоненты

- Prometheus — сбор и хранение метрик.
- Grafana — визуализация метрик.
- Node Exporter — метрики виртуальной машины.
- cAdvisor — метрики Docker-контейнеров.
- monitoring-demo — контейнер для нагрузочного эксперимента.

## Запуск

На виртуальной машине из каталога monitoring:

`sudo docker compose config -q`

`sudo docker compose up -d`

`sudo docker compose ps`

## Доступ

Интерфейсы мониторинга доступны только на loopback виртуальной машины. Подключение выполняется через SSH-туннель.

Prometheus — порт 9090.

Grafana — порт 3000.

Для локального SSH-проброса использовались порты 19090 и 13000 соответственно.

## Дашборд

Файл dashboard.json содержит пять панелей Grafana:

- VM CPU
- VM RAM
- Container CPU
- Container RAM
- Targets

Источник данных — Prometheus с UID prometheus-lab.

## Остановка

`sudo docker compose down`

Именованные тома сохраняют историю метрик и настройки Grafana. Пароли и содержимое томов в Git не публикуются.
