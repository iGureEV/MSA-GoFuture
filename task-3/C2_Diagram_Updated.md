# Диаграмма C2 с инструментами защиты

## Контекст

Диаграмма C2 (Container Diagram) отображает архитектуру GoFuture после внедрения инструментов защиты, необходимых для обеспечения безопасности в мультирегиональной среде. Добавлены компоненты защиты на уровнях edge, сети, данных и мониторинга.

## Диаграмма архитектуры

```mermaid
graph TB
    %% Пользовательский слой
    User[Пользователь / Клиентское приложение]
    
    %% Защита на уровне сети
    subgraph "Edge Security"
        WAF[AWS WAF<br/>Web Application Firewall]
        Shield[AWS Shield<br/>DDoS Protection]
        CloudFront[CloudFront CDN]
    end

    %% Глобальная балансировка
    Route53[Route53 Geo DNS]
    GlobalAccel[Global Accelerator]

    %% API Gateway
    API[API Gateway<br/>Kong/Envoy]

    %% Сервисы
    Booking[Booking Service<br/>PostgreSQL]
    Driver[Driver Service<br/>MongoDB]
    Pricing[Pricing Service<br/>Redis]
    Payments[Payments Service<br/>PostgreSQL]
    Fraud[Fraud Service<br/>PostgreSQL]
    Notification[Notification Service<br/>Redis]
    Analytics[Analytics Service<br/>ClickHouse]
    Geography[Geography Service<br/>PostGIS]

    %% Event Bus
    NATS[NATS JetStream Cluster<br/>Потоки с партиционированием]
    DLT[Dead Letter Topic]

    %% Обработка событий
    Outbox[Transactional Outbox<br/>Debezium]
    Stream[NATS Stream Processor]

    %% Защита данных
    subgraph "Data Security"
        KMS[AWS KMS<br/>Key Management]
        Vault[HashiCorp Vault<br/>Secrets]
        Encryption[Encryption Gateway<br/>TLS 1.3]
    end

    %% Сетевой фаервол
    subgraph "Network Security"
        SecurityGroup[Security Groups<br/>VPC]
        NACL[Network ACLs]
        Transit[Transit Gateway<br/>PrivateLink]
    end

    %% Мониторинг безопасности
    subgraph "Security Monitoring"
        GuardDuty[AWS GuardDuty]
        Inspector[AWS Inspector]
        CloudTrail[CloudTrail Logs]
    end

    %% Мониторинг
    Prometheus[Prometheus]
    Grafana[Grafana]
    Exporter[NATS Exporter]
    Alert[Alertmanager]
    Loki[Loki]

    %% Связи
    User --> Route53
    Route53 --> GlobalAccel
    GlobalAccel --> WAF
    WAF --> Shield
    Shield --> CloudFront
    CloudFront --> API

    API --> Booking

    %% Продюсеры
    Booking --> Outbox
    Outbox --> NATS
    Driver --> NATS
    Payments --> NATS
    Pricing --> NATS
    Fraud --> NATS
    Notification --> NATS
    Analytics --> NATS
    Geography --> NATS

    %% Консьюмеры
    NATS --> Payments
    NATS --> Driver
    NATS --> Fraud
    NATS --> Analytics
    NATS --> Pricing
    NATS --> Notification
    NATS --> Geography
    NATS --> Stream

    %% Обработка потока
    Stream --> NATS

    %% Dead Letter
    NATS --> DLT
    DLT --> Alert

    %% Защита данных
    KMS -.->|Шифрование| Booking
    KMS -.->|Шифрование| Payments
    KMS -.->|Шифрование| Fraud
    Vault -.->|Секреты| API
    Encryption -.->|TLS| API
    Encryption -.->|TLS| NATS

    %% Сетевой фаервол
    SecurityGroup -.->|Ingress/Egress| Booking
    SecurityGroup -.->|Ingress/Egress| Driver
    NACL -.->|Subnet ACL| Transit
    Transit -.->|Private Link| NATS
    Transit -.->|Private Link| Booking

    %% Мониторинг безопасности
    GuardDuty --> Alert
    Inspector --> Alert
    CloudTrail --> Loki

    %% Мониторинг
    NATS --> Exporter
    Exporter --> Prometheus
    Prometheus --> Grafana
    Prometheus --> Alert
    Loki --> Grafana

    %% Легенда
    subgraph "Легенда"
        direction LR
        A[Сервис] --> B[База данных]
        C[Поток NATS] --> D[Потоковая обработка]
    end

    %% Примечания
    Note1>Партиционирование по region_id<br/>обеспечивает масштабирование по регионам]
    Note2>Saga координирует<br/>Booking -> Payment -> Driver]
```

## Слои безопасности

| Уровень | Компоненты | Что защищает |
|---------|------------|--------------|
| **Edge (граница)** | AWS WAF, AWS Shield, CloudFront | От DDoS, инъекций, ботов, географических атак |
| **Сеть** | Security Groups, NACL, Transit Gateway | От несанкционированного доступа между сервисами, изоляция трафика |
| **Данные** | AWS KMS, HashiCorp Vault, Encryption Gateway | Шифрование данных (в покое и в движении), хранение секретов |
| **Мониторинг безопасности** | AWS GuardDuty, AWS Inspector, CloudTrail | Обнаружение угроз, сканирование уязвимостей, аудит действий |
| **Event Bus** | NATS JetStream (с TLS) | Конфиденциальность и целостность сообщений между сервисами |
| **Мониторинг** | Prometheus, Grafana, Alertmanager, Loki | Отслеживание производительности, логи, алерты |

## Описание компонентов защиты

### 1. Edge Security
- **AWS WAF (Web Application Firewall)** — фильтрация HTTP/HTTPS‑трафика, защита от SQL‑инъекций, XSS, бот‑трафика.
- **AWS Shield** — защита от DDoS‑атак на уровне сети (L3/L4) и приложения (L7).
- **CloudFront CDN** — кэширование статики, дополнительный слой безопасности с географическим ограничением.

### 2. Data Security
- **AWS KMS (Key Management Service)** — управление ключами шифрования для данных в покое (RDS, S3, EBS) и в движении (TLS).
- **HashiCorp Vault** — хранение секретов (пароли, API‑ключи, токены) с автоматической ротацией.
- **Encryption Gateway** — прокси, обеспечивающий обязательное TLS 1.3 для всех внутренних коммуникаций.

### 3. Network Security
- **Security Groups** — stateful фаервол на уровне инстансов EC2/EKS, разрешающий только необходимые порты.
- **Network ACLs** — stateless фильтрация на уровне подсетей VPC.
- **Transit Gateway + PrivateLink** — изолированные каналы для межрегиональной репликации, исключающие прохождение трафика через публичный интернет.

### 4. Security Monitoring
- **AWS GuardDuty** — интеллектуальное обнаружение угроз (аномальные API‑вызовы, компрометация учётных записей).
- **AWS Inspector** — автоматическое сканирование инстансов на уязвимости (CVE, неправильные конфигурации).
- **CloudTrail** — аудит всех действий в AWS (кто, когда, что сделал), логи хранятся в S3 с WORM.

## Изменения в архитектуре

1. **Добавлен единый слой безопасности на edge** — все входящие запросы проходят через WAF и Shield перед попаданием в API Gateway.
2. **Шифрование стало обязательным на всех уровнях** — KMS интегрирован с каждым сервисом, хранящим чувствительные данные.
3. **Сеть сегментирована** — Security Groups и NACL ограничивают горизонтальное перемещение внутри VPC.
4. **Мониторинг безопасности интегрирован с основным алертингом** — события от GuardDuty и Inspector попадают в Alertmanager и уведомляют SOC.

## Обоснование

Внедрение перечисленных инструментов защиты обусловлено следующими факторами:

- **Соответствие регуляторным требованиям** (GDPR, LGPD, PDPA) — шифрование данных и контроль доступа являются обязательными.
- **Защита от современных угроз** — DDoS‑атаки, инъекции, бот‑атаки могут привести к простою сервиса и финансовым потерям.
- **Необходимость аудита** — CloudTrail и детальное логирование позволяют расследовать инциденты и отчитываться перед регуляторами.
- **Мультирегиональная архитектура** увеличивает поверхность атаки, поэтому требуется единая политика безопасности для всех регионов.

Все компоненты реализованы как managed‑сервисы AWS, что минимизирует операционные затраты и гарантирует актуальность защитных механизмов.

## Резюме

Диаграмма C2 показывает, как инструменты защиты вписаны в архитектуру GoFuture. Данная архитектура обеспечивает 99.99% доступности, низкую задержку и соответствие стандартам безопасности enterprise‑уровня.