# Паттерны обработки событий и поток событий

## Паттерны обработки событий

### 1. Фильтрация событий

**Задача:** Обрабатывать только события, удовлетворяющие определённым условиям (регион, сумма и т.д.).

**Решение:** Добавить условие перед основной логикой.

**Псевдокод:**
```python
def handle_booking_created(event):
    if event.payload.region_id != "Moscow":
        return
    if event.payload.price < 100:
        return
    process_booking(event)
```

**Использование в GoFuture:** Fraud Service игнорирует платежи меньше 10 рублей.

### 2. Обогащение событий

**Задача:** Добавить в событие недостающие данные из внешних источников.

**Решение:** Запросить дополнительные данные перед обработкой.

**Псевдокод:**
```python
def enrich_booking_event(event):
    user_info = user_service.get_user(event.payload.user_id)
    event.payload.user_email = user_info.email
    event.payload.user_phone = user_info.phone
    return event

def handle_booking_created(event):
    enriched_event = enrich_booking_event(event)
    process_enriched_booking(enriched_event)
```

**Использование в GoFuture:** Notification Service обогащает события данными о водителе.

### 3. Маршрутизация событий

**Задача:** Направить событие в разные топики или обработчики в зависимости от содержимого.

**Решение:** Использовать условную логику при публикации или потреблении.

**Псевдокод (продюсер):**
```python
def publish_booking_event(event):
    if event.payload.region_id == "Moscow":
        topic = "booking.moscow"
    elif event.payload.region_id == "Spb":
        topic = "booking.spb"
    else:
        topic = "booking.other"
    event_bus.publish(topic, event)
```

**Использование в GoFuture:** Партиционирование по `region_id`; Fraud Service направляет подозрительные платежи в отдельный топик.

### 4. Идемпотентность

**Задача:** Предотвратить повторную обработку одного и того же события.

**Решение:** Сохранять идентификаторы обработанных событий и проверять их перед обработкой.

**Псевдокод:**
```python
cache = Redis()

def handle_event(event):
    if cache.exists(f"processed:{event.event_id}"):
        return
    process_event(event)
    cache.set(f"processed:{event.event_id}", "1", ttl=86400)
```

**Использование в GoFuture:** Payments Service проверяет `event_id` перед списанием средств.

### 5. Ретраи с экспоненциальным откатом

**Задача:** Повторить обработку при временных ошибках, избегая бесконечных попыток.

**Решение:** Повторять с увеличивающимися интервалами, после исчерпания попыток отправлять в Dead Letter Topic.

**Псевдокод:**
```python
def process_with_retries(event, max_attempts=5):
    attempts = 0
    while attempts < max_attempts:
        try:
            process_event(event)
            return
        except TemporaryError:
            attempts += 1
            delay = 2 ** attempts
            sleep(delay)
    event_bus.publish("dead.letter.topic", event)
```

**Использование в GoFuture:** Все потребители NATS JetStream настроены на автоматические ретраи.

### 6. Dead Letter Topic (DLT)

**Задача:** Обеспечить хранение событий, которые не удалось обработать после всех ретраев.

**Решение:** Отправлять такие события в специальный топик для последующего анализа.

**Псевдокод:**
```python
def handle_dead_letter(event):
    logger.error(f"Событие для ручной обработки: {event.event_id}")
    if can_retry(event):
        event_bus.publish(event.original_topic, event)
```

**Использование в GoFuture:** Сервис DLT Monitor генерирует алерты на основе событий в DLT.

### Комбинация паттернов

Типичный обработчик может сочетать несколько паттернов:

```python
def handle_booking_created(event):
    # Идемпотентность
    if cache.exists(f"processed:{event.event_id}"):
        return
    # Фильтрация
    if event.payload.region_id not in ["Moscow", "Spb"]:
        return
    # Обогащение
    event = enrich_with_user_data(event)
    # Основная логика с ретраями
    try:
        process_with_retries(event)
    except PermanentError:
        event_bus.publish("dead.letter.topic", event)
        return
    # Помечаем как обработанное
    cache.set(f"processed:{event.event_id}", "1", ttl=86400)
```

## Поток событий

### Схема потока создания поездки

```mermaid
sequenceDiagram
    actor Пользователь
    participant API as API Gateway
    participant Booking as Booking Service
    participant Шина as NATS JetStream
    participant Payments as Payments Service
    participant Driver as Driver Service
    participant Notification as Notification Service

    Пользователь->>API: Создать поездку
    API->>Booking: HTTP-запрос
    Booking->>Booking: Сохранить заказ в БД
    Booking->>Шина: Событие BookingCreated
    Шина->>Payments: Доставить BookingCreated
    Payments->>Payments: Инициировать платёж
    Payments->>Шина: Событие PaymentSucceeded
    Шина->>Driver: Доставить BookingCreated
    Driver->>Driver: Найти водителя
    Driver->>Шина: Событие DriverAssigned
    Шина->>Notification: Доставить DriverAssigned
    Notification->>Пользователь: Отправить уведомление
    Notification->>Driver: Отправить уведомление
```

### Описание шагов

1. Пользователь создаёт поездку через API Gateway.
2. Booking Service сохраняет заказ в БД и публикует событие `BookingCreated` в шину NATS JetStream (используется Transactional Outbox).
3. Шина доставляет событие `BookingCreated` подписчикам:
   - Payments Service инициирует платёж и публикует `PaymentSucceeded`.
   - Driver Service находит водителя и публикует `DriverAssigned`.
4. Notification Service получает `DriverAssigned` и отправляет уведомления пользователю и водителю.

Обработка происходит асинхронно, что обеспечивает масштабируемость.

### Обработка ошибок

При отклонении платежа выполняется компенсационная логика:

```mermaid
sequenceDiagram
    participant Payments as Payments Service
    participant Шина as NATS JetStream
    participant Booking as Booking Service
    participant Notification as Notification Service

    Payments->>Шина: Событие PaymentFailed
    Шина->>Booking: Доставить PaymentFailed
    Booking->>Booking: Отменить заказ
    Booking->>Шина: Событие BookingCancelled
    Шина->>Notification: Доставить BookingCancelled
    Notification->>Пользователь: Уведомление об отмене
```

- Payments Service публикует `PaymentFailed`.
- Booking Service отменяет заказ и публикует `BookingCancelled`.
- Notification Service информирует пользователя.

### Надёжность

Механизмы надёжности (Transactional Outbox, Dead Letter Topic, идемпотентность, ретраи) обеспечивают сохранность и однократную обработку событий.

### Дополнительные сервисы

В полной архитектуре также участвуют:
- Pricing Service — динамическое ценообразование.
- Fraud Service — обнаружение мошенничества.
- Analytics Service — сбор аналитики.
- Geography Service — геопространственные операции.

Подробности в [Architecture_Overview.md](Architecture_Overview.md).

## Дальнейшие шаги

- Общая архитектура — [Architecture_Overview.md](Architecture_Overview.md).
- Шпаргалка разработчика — [Cheat_Sheet.md](Cheat_Sheet.md).
- Мониторинг — [Monitoring_Simplified.md](Monitoring_Simplified.md).
