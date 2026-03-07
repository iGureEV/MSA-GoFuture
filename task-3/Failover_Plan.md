# План аварийного переключения (Failover Plan)

## Контекст

GoFuture использует четыре региона AWS, что обеспечивает конфигурацию N+1: всегда есть как минимум один запасной регион, готовый принять на себя нагрузку. План описывает процедуры переключения при отказах компонентов или целых регионов.

## Диаграмма архитектуры с точками отказа (C4)

```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml

title GoFuture — Multi-Region Deployment & Failover (99.99%) с 4 регионами

' Глобальная граница / регионы
System_Boundary(global, "Global Deployment") {
    Container_Boundary(region_eu, "msk-1 (Москва)") {
        Container(api_eu, "API Gateway + Services", "EKS / EC2", "Обработка EU/RU трафика")
        ContainerDb(kafka_eu, "NATS JetStream Cluster (eu)", "NATS JetStream", "Regional event processing")
        ContainerDb(aurora_primary, "Aurora Global DB (primary)", "Amazon Aurora", "Primary writer")
        Container(redis_eu, "ElastiCache Redis (eu)", "Redis", "Local cache")
    }

    Container_Boundary(region_asia, "vn-han-1 (Ханой)") {
        Container(api_asia, "API Gateway + Services", "EKS / EC2", "Regional services")
        ContainerDb(kafka_asia, "NATS JetStream Cluster (asia)", "NATS JetStream", "Regional event processing")
        ContainerDb(aurora_replica_asia, "Aurora Replica (asia)", "Aurora Global", "Read replica / failover")
        Container(redis_asia, "ElastiCache Redis (asia)", "Redis", "Local cache")
    }

    Container_Boundary(region_sa, "ar-bue-1 (Буэнос-Айрес)") {
        Container(api_sa, "API Gateway + Services", "EKS / EC2", "Regional services")
        ContainerDb(kafka_sa, "NATS JetStream Cluster (sa)", "NATS JetStream", "Regional event processing")
        ContainerDb(aurora_replica_sa, "Aurora Replica (sa)", "Aurora Global", "Read replica / failover")
        Container(redis_sa, "ElastiCache Redis (sa)", "Redis", "Local cache")
    }

    Container_Boundary(region_syd, "kz-ast-1 (Астана)") {
        Container(api_syd, "API Gateway + Services", "EKS / EC2", "Резервный регион")
        ContainerDb(kafka_syd, "NATS JetStream Cluster (syd)", "NATS JetStream", "Regional event processing")
        ContainerDb(aurora_replica_syd, "Aurora Replica (syd)", "Aurora Global", "Read replica / failover")
        Container(redis_syd, "ElastiCache Redis (syd)", "Redis", "Local cache")
    }
}

' Внешняя / инфраструктура
Container_Ext(route53, "Route53 Geo DNS", "AWS Route53", "Geo DNS / Latency routing")
Container_Ext(glb, "Global Accelerator / ALB", "AWS Global Accelerator + ALB", "Health-aware routing")
Container_Ext(waf, "AWS WAF", "WAF", "Edge protection, rate limiting")
Container_Ext(transit, "Transit Gateway / PrivateLink", "AWS Network", "Secure inter-region channels")

Container_Ext(kafka_exporter, "NATS Exporter / Metrics", "Prometheus Exporter")
Container_Ext(prom, "Prometheus / CloudWatch", "Monitoring")
Container_Ext(grafana, "Grafana", "Dashboards")

Person(user, "Пользователь")

' Маршрутизация
Rel(user, route53, "DNS resolution (geo)")
Rel(route53, glb, "Point to closest healthy region")
Rel(glb, waf, "Route through WAF", "HTTPS")

Rel(waf, api_eu, "Route to EU services", "HTTPS")
Rel(waf, api_asia, "Route to Asia services", "HTTPS")
Rel(waf, api_sa, "Route to SA services", "HTTPS")
Rel(waf, api_syd, "Route to Astana services", "HTTPS")

' Replication links
Rel(kafka_eu, kafka_asia, "Leaf Nodes / inter‑regional NATS replication (selective)", "async")
Rel(kafka_eu, kafka_sa, "Leaf Nodes / inter‑regional NATS replication (selective)", "async")
Rel(kafka_eu, kafka_syd, "Leaf Nodes / inter‑regional NATS replication (selective)", "async")

' Aurora Global replication
Rel(aurora_primary, aurora_replica_asia, "Aurora Global Replication (physical)", "async")
Rel(aurora_primary, aurora_replica_sa, "Aurora Global Replication (physical)", "async")
Rel(aurora_primary, aurora_replica_syd, "Aurora Global Replication (physical)", "async")

' Redis / cache sync
Rel(redis_eu, redis_asia, "Cache invalidation / async sync (via NATS events)", "async")
Rel(redis_eu, redis_sa, "Cache invalidation / async sync (via NATS events)", "async")
Rel(redis_eu, redis_syd, "Cache invalidation / async sync (via NATS events)", "async")

' Network / secure links
Rel(transit, kafka_eu, "Encrypted replication channel (TLS)")
Rel(transit, kafka_asia, "Encrypted replication channel (TLS)")
Rel(transit, kafka_sa, "Encrypted replication channel (TLS)")
Rel(transit, kafka_syd, "Encrypted replication channel (TLS)")

Rel(transit, aurora_primary, "Private replication / control")
Rel(transit, aurora_replica_asia, "Private replication / control")
Rel(transit, aurora_replica_sa, "Private replication / control")
Rel(transit, aurora_replica_syd, "Private replication / control")

' Monitoring links
Rel(kafka_eu, kafka_exporter, "Export metrics")
Rel(kafka_asia, kafka_exporter, "Export metrics")
Rel(kafka_sa, kafka_exporter, "Export metrics")
Rel(kafka_syd, kafka_exporter, "Export metrics")
Rel(kafka_exporter, prom, "Scrape metrics", "HTTP")
Rel(prom, grafana, "Visualize / Dashboards", "HTTP")

Note right of region_eu
    Последовательность переключения на резервный регион:
    1) Health Check обнаруживает сбой в регионе -> Route53 исключает его из DNS
    2) Global Accelerator перенаправляет трафик в ближайший здоровый регион
    3) Aurora автоматически повышает read‑реплику до primary (или вручную)
    4) NATS переключается на реплицированные потоки в другом регионе
    5) Кэш инвалидируется/синхронизируется через события NATS
end note

@enduml
```

## Основные точки отказа и механизмы переключения

| Компонент | Точка отказа | Механизм обнаружения | Автоматическое действие | Ручное действие (если автоматика не сработала) | RTO (целевое) | RPO (целевое) |
|-----------|--------------|----------------------|-------------------------|-----------------------------------------------|---------------|---------------|
| **Регион (полный отказ)** | Все AZ в регионе недоступны | Route53 Health Check, Global Accelerator Health Check | Исключение региона из DNS, трафик перенаправляется в ближайший здоровый регион | Принудительное переключение в консоли Route53/Global Accelerator | < 2 мин | < 30 сек (для реплицированных данных) |
| **База данных (Aurora Primary)** | Сбой primary инстанса | Aurora Cluster Health, CloudWatch Metrics | Автоматический promote regional secondary (например, Ханой) | Ручной promote через AWS Console/CLI | < 1 мин | < 1 сек (синхронная репликация внутри региона) |
| **NATS JetStream Cluster** | Отказ брокеров в регионе | NATS Health Check, Prometheus Metrics | Переключение потребителей на реплицированные потоки в другом регионе | Переконфигурация NATS Leaf Nodes, перезапуск серверов | < 5 мин | < 2 сек (лаг репликации) |
| **Кэш (Redis)** | Отказ master‑узла | ElastiCache Health Check | Автоматическая failover на replica | Ручное переключение читателей на другой регион | < 1 мин | До 5 сек (инвалидация через события) |
| **API Gateway / Микросервисы** | Сбой всех инстансов в регионе | ALB Health Check, Prometheus | Исключение региона из балансировки, трафик идёт в другие регионы | Перезапуск сервисов, масштабирование | < 30 сек | 0 (запросы перенаправляются) |
| **Глобальная сеть (межрегиональная)** | Потеря связи между регионами | Network Monitor, CloudWatch | Репликация приостанавливается, регионы работают независимо | Восстановление VPN/Transit Gateway | < 10 мин | Зависит от лага репликации |
| **DNS / Global Accelerator** | Отказ edge‑локации | AWS Internal Health Checks | Автоматическое переключение на backup edge | Обращение в AWS Support | < 1 мин | 0 |

## Таблица сценариев отказа

| Сценарий отказа | Описание | Причина | Влияние на пользователей | Процедура восстановления | Ответственный |
|-----------------|----------|---------|--------------------------|--------------------------|---------------|
| **Отказ региона Ханой** | Полная недоступность всех сервисов в vn-han-1 | Стихийное бедствие, сбой энергоснабжения | Пользователи ЮВА испытывают задержки или ошибки | 1. Route53 исключает регион из DNS.<br>2. Трафик перенаправляется в Астана.<br>3. Aurora Replica в Астане повышается до primary.<br>4. NATS потребители переключаются на реплицированные потоки.<br>5. Уведомление команде SRE. | SRE Lead |
| **Сбой Aurora Primary во Москвае** | Primary инстанс БД становится недоступным | Аппаратный сбой, ошибка ПО | Невозможность записи новых данных (чтение продолжается через реплики) | 1. Aurora автоматически повышает реплику в Ханойе.<br>2. Обновление endpoint‑ов приложений.<br>3. Мониторинг репликационного лага. | DB Engineer |
| **Потеря репликации NATS между регионами** | NATS Leaf Nodes останавливается, события не реплицируются | Сетевые проблемы, конфигурационная ошибка | Глобальные события (антифрод, биллинг) не поступают в primary регион | 1. Перезапуск NATS Leaf Nodes.<br>2. Включение backup‑канала (Leaf Nodes).<br>3. Восстановление очереди из логов. | Data Engineer |
| **DDoS‑атака на регион Буэнос-Айрес** | Резкий рост трафика, перегрузка ALB и WAF | Злонамеренная атака | Задержки и отказы для пользователей Южной Америки | 1. AWS Shield активирует mitigation.<br>2. WAF блокирует подозрительные IP.<br>3. Часть трафика перенаправляется в Астана.<br>4. Уведомление SOC. | Security Engineer |
| **Сбой глобального DNS (Route53)** | DNS‑запросы не разрешаются или возвращают ошибки | Внутренний сбой AWS, конфигурационная ошибка | Пользователи не могут подключиться к API | 1. Резервный DNS‑провайдер (например, Cloudflare) активируется по failover.<br>2. Обновление NS‑записей у регистратора.<br>3. Коммуникация с AWS Support. | Network Engineer |
| **Потеря данных в кэше Redis** | Кэш сброшен из‑за сбоя или перезагрузки | Memory pressure, failover с потерей данных | Увеличение нагрузки на БД, рост задержек | 1. Warm‑up кэша из БД (через batch‑загрузку).<br>2. Увеличение TTL для критичных ключей.<br>3. Мониторинг hit‑ratio. | DevOps Engineer |

## Процедуры активации failover

### Автоматический failover

1. Мониторинг непрерывно проверяет health каждого компонента (через Route53, Global Accelerator, CloudWatch).
2. Пороговые значения определены в конфигурации алертинга (например, 3 последовательных failed health checks).
3. Триггер срабатывает, и система выполняет предопределённые действия (исключение региона из DNS, promote реплики и т.д.).
4. Уведомление отправляется в Slack/ PagerDuty с деталями инцидента.

### Ручной failover (когда автоматика не сработала)

1. Подтверждение инцидента — команда SRE анализирует метрики и логи.
2. Активация runbook — выполнение шагов, описанных в таблице выше.
3. Верификация — проверка, что трафик переключился, данные консистентны, пользователи не испытывают проблем.
4. Пост‑мортем — документирование инцидента и улучшение процедур.

## Тестирование failover

- Ежеквартальные учения — имитация отказа региона (например, отключение одного региона в тестовой среде).
- Chaos Engineering — использование AWS Fault Injection Simulator (FIS) для инъекции сбоев в производственной среде (в разрешённое время).
- Нагрузочное тестирование — проверка, что резервные регионы выдерживают дополнительный трафик.

## Резюме

План аварийного переключения обеспечивает 99.99% доступности за счёт:

- Избыточности в 4 географических регионах.
- Автоматического обнаружения и переключения на уровне DNS, БД и балансировщиков.
- Чётких процедур для каждого сценария отказа.
- Регулярного тестирования и совершенствования.

Данный план соответствует лучшим практикам AWS Well‑Architected Framework и рекомендован для внедрения в GoFuture.