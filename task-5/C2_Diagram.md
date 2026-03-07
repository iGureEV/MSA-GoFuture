# C2-диаграмма мультитенантной платформы

Диаграмма контейнеров (C2) показывает высокоуровневую архитектуру мультитенантной платформы GoFuture, построенную по принципам изоляции данных, централизованного IAM и автоматизированного онбординга.

```mermaid
flowchart TD
    subgraph "Пользователи и администраторы"
        PA[Партнёр-админ]
        PD[Водитель партнёра]
        PP[Пассажир партнёра]
        SA[Супер-админ GoFuture]
    end

    subgraph "Глобальные сервисы"
        IAM[IAM + SSO -- Keycloak]
        API[API Gateway]
        TMS[Tenant Management Service]
        OBS[Onboarding Service]
        MON[Monitoring Stack<br/>Prometheus + Grafana]
    end

    subgraph "Изолированные ресурсы партнёра A"
        DBA[(PostgreSQL<br/>Схема tenant_A)]
        KA[стримы NATS JetStream A_*]
        RA[Redis ключи tenant:A:*]
        SVA[Booking Service A]
    end

    subgraph "Изолированные ресурсы партнёра B"
        DBB[(PostgreSQL<br/>Схема tenant_B)]
        KB[стримы NATS JetStream B_*]
        RB[Redis ключи tenant:B:*]
        SVB[Booking Service B]
    end

    subgraph "Изолированные ресурсы партнёра C"
        DBC[(PostgreSQL<br/>Схема tenant_C)]
        KC[стримы NATS JetStream C_*]
        RC[Redis ключи tenant:C:*]
        SVC[Booking Service C]
    end

    PA --> IAM
    PD --> IAM
    PP --> IAM
    SA --> IAM

    IAM --> API
    API --> SVA
    API --> SVB
    API --> SVC

    SVA --> DBA
    SVA --> KA
    SVA --> RA

    SVB --> DBB
    SVB --> KB
    SVB --> RB

    SVC --> DBC
    SVC --> KC
    SVC --> RC

    SA --> TMS
    TMS --> DBA
    TMS --> KA
    TMS --> RA
    TMS --> DBB
    TMS --> KB
    TMS --> RB
    TMS --> DBC
    TMS --> KC
    TMS --> RC

    OBS --> TMS
    SA --> OBS

    SVA --> MON
    SVB --> MON
    SVC --> MON
    KA --> MON
    KB --> MON
    KC --> MON
```

## Пояснения к диаграмме

### Глобальные сервисы
- **IAM + SSO (Keycloak)** – единая точка аутентификации и авторизации. Выдаёт JWT-токены с claims `tenant_id` и `role`.
- **API Gateway** – маршрутизирует запросы к соответствующим сервисам, проверяет JWT, добавляет заголовок `X-Tenant-ID`.
- **Tenant Management Service** – управляет жизненным циклом тенантов: создание/удаление схем БД, топиков NATS JetStream, пространств Redis.
- **Onboarding Service** – обрабатывает заявки на партнёрство, запускает автоматическое создание тенанта после одобрения супер-админом.
- **Monitoring Stack** – собирает метрики со всех сервисов и очередей, предоставляет дашборды в Grafana.

### Изолированные ресурсы
Каждый партнёр (тенант) получает:
- **Отдельную схему в PostgreSQL** – полная изоляция данных на уровне схемы.
- **Префиксные топики в NATS JetStream** – например, `tenant_A.booking.events`.
- **Префиксные ключи в Redis** – например, `tenant:A:session:xyz`.
- **Собственный экземпляр бизнес-сервисов** (или tenant‑aware версию) – Booking Service, Payment Service и т.д.

### Потоки данных
1. Пользователь аутентифицируется через IAM, получает JWT.
2. Запрос проходит через API Gateway, который извлекает `tenant_id` из токена и добавляет его в заголовки.
3. Сервис-получатель (например, Booking Service) использует `tenant_id` для выбора соответствующей схемы БД, топика NATS JetStream и пространства Redis.
4. Все операции с данными строго ограничены контекстом тенанта.
5. Мониторинг собирает метрики с пометкой `tenant_id`, что позволяет анализировать нагрузку и ошибки в разрезе партнёров.
