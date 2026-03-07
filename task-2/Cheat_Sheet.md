# Шпаргалка разработчика событийной платформы

## Создание события

### 1. Определение типа события

Формат: `SubjectAction` (CamelCase). Примеры: `BookingCreated`, `PaymentSucceeded`.

### 2. Определение payload

Payload должен содержать идентификаторы и необходимые данные. Пример:

```json
{
  "booking_id": "12345",
  "user_id": "user-678",
  "region_id": "Moscow",
  "price": 850.50,
  "created_at": "2026-03-05T20:29:55Z"
}
```

Рекомендации:
- Использовать идентификаторы, а не полные объекты.
- Применять стандартные форматы дат (ISO 8601).
- Избегать вложенных структур глубже двух уровней.

### 3. Публикация через Transactional Outbox

Событие публикуется через outbox-таблицу в рамках транзакции с бизнес-данными.

Псевдокод:
```python
def create_booking(booking_data):
    booking = Booking.create(booking_data)
    outbox_event = OutboxEvent.create(
        event_id=generate_uuid(),
        event_type="BookingCreated",
        payload={
            "booking_id": booking.id,
            "user_id": booking.user_id,
            "region_id": booking.region_id,
            "price": booking.price,
            "created_at": booking.created_at.isoformat()
        },
        status="pending"
    )
    db.commit()
```

Инфраструктура (Debezium) автоматически отправляет событие из outbox в NATS JetStream.

## Подписка на события

### 1. Выбор топика

Топики определены в [Architecture_Overview.md](Architecture_Overview.md). Пример: `booking.events`.

### 2. Создание consumer

Псевдокод подключения к NATS JetStream:

```python
import nats

nc = nats.connect("nats://nats-server:4222")
js = nc.jetstream()
sub = js.subscribe("booking.events", queue="booking-workers")

while True:
    msg = sub.next_msg()
    event = json.loads(msg.data)
    try:
        handle_event(event)
        msg.ack()
    except Exception as e:
        logger.error(f"Ошибка обработки: {e}")
```

### 3. Обработчик

Обработчик должен быть идемпотентным и устойчивым к ошибкам.

Псевдокод:
```python
def handle_event(event):
    if cache.exists(f"processed:{event['event_id']}"):
        return
    if event["event_type"] == "BookingCreated":
        process_booking_created(event)
    cache.set(f"processed:{event['event_id']}", "1", ttl=86400)
```

## Обеспечение надёжности

### Чек-лист обработчика

- [ ] Идемпотентность — проверка `event_id`.
- [ ] Ретраи — настройка автоматических ретраев в NATS JetStream.
- [ ] Dead Letter Topic — перенаправление неудачных событий.
- [ ] Логирование — запись начала, конца и ошибок обработки.
- [ ] Метрики — инкремент счётчиков `events_processed_total`, `events_failed_total`.

### Настройка consumer

Параметры consumer в NATS JetStream:

```yaml
ack_wait: 30s
max_deliver: 5
backoff: [1s, 2s, 4s, 8s, 16s]
deliver_policy: all
```

## Примеры кода

### Публикация события

```python
import uuid
from datetime import datetime

def publish_booking_created(booking):
    event = {
        "event_id": str(uuid.uuid4()),
        "event_type": "BookingCreated",
        "timestamp": datetime.utcnow().isoformat() + "Z",
        "payload": {
            "booking_id": booking.id,
            "user_id": booking.user_id,
            "region_id": booking.region_id,
            "price": booking.price,
            "created_at": booking.created_at.isoformat()
        }
    }
    with db.transaction():
        db.execute("""
            INSERT INTO events_outbox (id, event_id, event_type, payload, status)
            VALUES (%s, %s, %s, %s, 'pending')
        """, generate_uuid(), event["event_id"], event["event_type"], json.dumps(event))
```

### Подписка на события

```python
import nats
import json
import redis

cache = redis.Redis(host='redis', port=6379)

def main():
    nc = nats.connect("nats://nats-server:4222")
    js = nc.jetstream()
    sub = js.subscribe("booking.events", queue="booking-workers")

    while True:
        msg = sub.next_msg()
        event = json.loads(msg.data)
        if cache.get(f"processed:{event['event_id']}"):
            msg.ack()
            continue
        if event["event_type"] == "BookingCreated":
            process_booking_created(event)
        msg.ack()
        cache.set(f"processed:{event['event_id']}", "1", ex=86400)

if __name__ == "__main__":
    main()
```

## Best practices

### Именование топиков

- Точечная нотация: `domain.action` (например, `booking.created`).
- Партиционируемые топики: `booking.events.region_id`.
- Избегать общих топиков типа `events`.

### Версионирование событий

- Добавлять поле `version` в событие.
- Создавать новый топик для несовместимых изменений (`booking.events.v2`).
- Поддерживать предыдущую версию для обратной совместимости.

### Логирование

- Включать `event_id` в каждое логируемое сообщение.
- Использовать структурированное логирование (JSON).
- Не логировать чувствительные данные.

### Тестирование

- Юнит-тесты для логики обработчика.
- Интеграционные тесты с NATS JetStream (testcontainers).
- Стресс-тесты для проверки идемпотентности и производительности.

## Частые ошибки

| Ошибка | Последствие | Как избежать |
|--------|-------------|--------------|
| Публикация без outbox | Потеря события при сбое | Всегда использовать Transactional Outbox. |
| Отсутствие идемпотентности | Дублирование операций | Кэшировать `event_id`. |
| Бесконечные ретраи | Зависание обработчика | Ограничить `max_deliver`, настроить DLT. |
| Игнорирование DLT | Потеря проблемных событий | Настроить алерты на рост DLT. |
| Жёсткая привязка к схеме | Слом при обновлении | Использовать версионирование. |

## Дополнительные ресурсы

- Документация NATS JetStream: [docs.nats.io](https://docs.nats.io/nats-concepts/jetstream)
- Внутренние стандарты: [Architecture_Overview.md](Architecture_Overview.md)
- Примеры кода: репозиторий `gofuture-examples`
- Slack-канал: `#event-driven-architecture`