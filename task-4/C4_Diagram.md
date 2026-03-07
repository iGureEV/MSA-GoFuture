# Диаграмма C4: Пайплайн данных для ML-платформы GoFuture

## Контекст

Диаграмма показывает поток данных от микросервисов платформы GoFuture через центральный брокер событий (NATS JetStream) в ML-платформу для динамического ценообразования, прогнозирования спроса и обнаружения мошенничества, а также интеграцию с BI-инструментами для аналитики.

Уровень: Контейнеры (C4 Container Diagram)
Целевая аудитория: Архитекторы, Data Engineers, ML-инженеры, продакт-менеджеры.

## Диаграмма (Mermaid)

```mermaid
C4Container
title GoFuture — ML & Data Pipeline (v2)

Person(mobile_apps, "Мобильные приложения", "iOS/Android")

Container(api_gateway, "API Gateway", "Nginx / gRPC", "Маршрутизация запросов")
Container(booking, "Booking Service", "Go", "Создание бронирований")
Container(driver, "Driver Service", "Go", "Локации водителей")
Container(pricing, "Pricing Service", "Go", "Расчёт стоимости")
Container(payments, "Payments Service", "Go", "Платежи")
Container(geography, "Geography Service", "Go", "Геозоны")
Container(fraud, "Fraud Service", "Go", "Антифрод-правила")

ContainerQueue(nats, "NATS JetStream Cluster", "NATS JetStream", "Стримы:<br/>- booking.events<br/>- driver.location<br/>- pricing.events<br/>- payments.status<br/>- fraud.events")

Container(nats_processor, "NATS JetStream Processor", "NATS JetStream", "Real-time обработка фичей")
Container(feature_store_online, "Feature Store (Online)", "Redis", "Используется для ML Inference")
Container(feature_store_offline, "Feature Store (Offline)", "ClickHouse", "Исторические фичи для обучения")

Container(ml_inference, "ML Inference", "FastAPI + ONNX", "price_model, fraud_model, demand_model")
Container(ml_training, "ML Training Pipeline", "Airflow + Spark", "Переобучение моделей: 1h/24h")

Container_Ext(bi, "BI / Analytics", "ClickHouse + DataLens", "Глобальная аналитика")
Container_Ext(monitoring, "Prometheus + Grafana", "Monitoring")

%% === Потоки данных ===
Rel(mobile_apps, api_gateway, "Создать поездку", "HTTP")
Rel(api_gateway, booking, "Создать поездку", "HTTP/gRPC")

Rel(booking, nats, "BookingCreated")
Rel(driver, nats, "DriverLocationUpdated")
Rel(payments, nats, "PaymentStatusChanged")
Rel(geography, nats, "ZoneEntered")
Rel(pricing, nats, "PricingEvent")
Rel(fraud, nats, "FraudEvent")

Rel(nats, nats_processor, "consume events")
Rel(nats_processor, feature_store_online, "write real-time features")
Rel(nats_processor, feature_store_offline, "agg metrics -> batch store")

Rel(feature_store_online, ml_inference, "read online features")
Rel(ml_inference, pricing, "predict_price()")
Rel(ml_inference, fraud, "predict_fraud_score()")

Rel(feature_store_offline, ml_training, "read historical features")
Rel(ml_training, ml_inference, "deploy new model")

Rel(feature_store_offline, bi, "OLAP queries")
Rel(nats_processor, bi, "real-time metrics")

Rel(nats, monitoring, "export metrics")
Rel(ml_inference, monitoring, "model latency / errors")
Rel(nats_processor, monitoring, "consumer lag")
```

## Описание компонентов

### 1. Микросервисы-источники данных
- Booking Service — создаёт события бронирований (`BookingCreated`).
- Driver Service — публикует обновления локаций водителей (`DriverLocationUpdated`).
- Pricing Service — генерирует события изменения цен (`PricingEvent`).
- Payments Service — отправляет статусы платежей (`PaymentStatusChanged`).
- Geography Service — отслеживает въезд/выезд из геозон (`ZoneEntered`).
- Fraud Service — сигнализирует о подозрительных действиях (`FraudEvent`).

### 2. Центральный брокер событий — NATS JetStream Cluster
- Роль: принимает все события от микросервисов, гарантирует надёжную доставку и буферизацию.
- Стримы: `booking.events`, `driver.location`, `pricing.events`, `payments.status`, `fraud.events`.
- Партиционирование: по `region_id` для географической сегментации.

### 3. Обработчик в реальном времени — NATS JetStream Processor
- Роль: потребляет события из NATS JetStream, агрегирует их, вычисляет фичи (спрос/предложение, ETA, поведенческие метрики).
- Технология: NATS JetStream (консьюмеры с поддержкой exactly‑once delivery).
- Выход: записывает результаты в онлайн‑ и оффлайн‑хранилища фичей.

### 4. Хранилища фичей (Feature Store)
- Online Feature Store (Redis) — ключ‑значение хранилище с TTL, обеспечивает миллисекундный доступ к актуальным фичам для ML‑инференса.
- Offline Feature Store (ClickHouse) — колоночное OLAP‑хранилище, хранит исторические фичи для обучения моделей и аналитики.

### 5. ML Inference Service
- Роль: предоставляет предсказания трёх моделей:
  - `predict_price()` — динамическое ценообразование.
  - `predict_fraud_score()` — оценка риска мошенничества.
  - `predict_demand()` — прогноз спроса по районам.
- Технология: FastAPI + ONNX (оптимизированные модели).
- Доступ к фичам: читает актуальные фичи из Redis.

### 6. ML Training Pipeline
- Роль: периодически переобучает модели на исторических данных.
- Оркестрация: Airflow (DAGs).
- Обработка данных: Spark (feature engineering, тренировка).
- Частота: ежечасно (pricing/demand), ежедневно (fraud).
- Выход: новая версия модели деплоится в ML Inference Service.

### 7. BI / Analytics
- Роль: аналитика и дашборды для бизнес‑пользователей.
- Технология: ClickHouse (OLAP‑запросы) + DataLens (визуализация).
- Источники данных: оффлайн‑хранилище фичей (ClickHouse) и real‑time метрики от NATS JetStream Processor.

### 8. Monitoring
- Роль: мониторинг здоровья пайплайна, качества данных и производительности моделей.
- Технология: Prometheus (сбор метрик) + Grafana (визуализация и алерты).
- Ключевые метрики: задержка инференса, lag потребителей NATS JetStream, процент валидных событий, дрейф фичей.

## Ключевые потоки данных

1. Сбор событий: микросервисы → NATS JetStream.
2. Real‑time обработка: NATS JetStream → NATS JetStream Processor → Online Feature Store (Redis).
3. Batch‑обработка: NATS JetStream Processor → Offline Feature Store (ClickHouse).
4. ML‑инференс: Online Feature Store → ML Inference → микросервисы (Pricing, Fraud).
5. Обучение моделей: Offline Feature Store → ML Training Pipeline → ML Inference.
6. Аналитика: Offline Feature Store + NATS JetStream Processor → BI / Analytics.
7. Мониторинг: все компоненты → Prometheus/Grafana.

## Ссылки на связанные документы

- [README.md](README.md) — общее описание системы.
- [Data_Quality.md](Data_Quality.md) — механизмы обеспечения качества данных в пайплайне.
- [result.md](result.md) — сравнение вариантов архитектуры и обоснование выбора v2.

---
*Если у вас есть предложения по улучшению диаграммы или нужна её версия в другом формате (PNG, PDF, PlantUML), создайте issue в репозитории или напишите в канал #architecture‑diagrams.*