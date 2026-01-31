# Технологическая архитектура InsureTech - Описание решения

## Обзор

Разработана технологическая архитектура для InsureTech с целью обеспечения высокой доступности (99.9%), отказоустойчивости (RTO: 45 минут, RPO: 15 минут) и единого времени загрузки для пользователей из всех регионов Российской Федерации.

---

## Основные требования

### Функциональные требования
- Обслуживание клиентов из всех часовых поясов РФ (11 часовых поясов)
- Единое время загрузки страниц независимо от географического местоположения
- Бесперебойная работа 24/7

### Нефункциональные требования
- **Доступность:** 99.9% (допустимый downtime: 8.76 часов в год)
- **RTO (Recovery Time Objective):** 45 минут
- **RPO (Recovery Point Objective):** 15 минут
- **Объем данных:** 50 GB (текущий), прогноз роста до 500 GB

---

## Архитектурные решения

### 1. Стратегия масштабирования

**Решение: Горизонтальное масштабирование**

#### Обоснование

**Почему горизонтальное, а не вертикальное?**

| Критерий | Горизонтальное | Вертикальное |
|----------|----------------|--------------|
| **Масштабируемость** | Практически безграничная (добавление новых серверов) | Ограничена максимальной конфигурацией сервера |
| **Отказоустойчивость** | Высокая (сбой одного сервера не влияет на систему) | Низкая (сбой сервера = полный downtime) |
| **Стоимость** | Линейная (можно добавлять постепенно) | Экспоненциальная (high-end серверы очень дороги) |
| **Гибкость** | Можно масштабировать отдельные компоненты | Масштабируется вся система целиком |
| **Downtime при масштабировании** | Нулевой (добавление серверов онлайн) | Требуется перезагрузка |

#### Реализация

**Kubernetes с Horizontal Pod Autoscaler (HPA):**

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: core-app-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: core-app
  minReplicas: 3
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

**Минимальное количество реплик для каждого сервиса:**

| Сервис | Min Replicas | Max Replicas | Обоснование |
|--------|--------------|--------------|-------------|
| core-app | 3 | 20 | Основной сервис, высокая нагрузка |
| osago-aggregator | 3 | 20 | Пиковая нагрузка до 2500 одновременных пользователей |
| client-info | 2 | 10 | Средняя нагрузка |
| ins-product-aggregator | 2 | 10 | Периодические обновления |
| ins-comp-settlement | 2 | 5 | Низкая нагрузка (ночные задачи) |

**Cluster Autoscaler:**
- Автоматическое добавление/удаление нодов Kubernetes при нехватке ресурсов
- Минимум 3 ноды на зону доступности (всего 12 нодов minimum)
- Максимум 40 нодов на зону доступности (всего 160 нодов maximum)

### 2. Multi-Region Deployment

**Решение: Два региона с несколькими зонами доступности**

#### Архитектура

**Регион 1: Москва (ru-central1)**
- Зона доступности 1a (ru-central1-a)
- Зона доступности 1b (ru-central1-b)
- Роль: Primary region (активная обработка Write операций)

**Регион 2: Санкт-Петербург (ru-central2)**
- Зона доступности 2a (ru-central2-a)
- Зона доступности 2b (ru-central2-b)
- Роль: Secondary region (активная обработка Read операций, Standby для Write)

#### Обоснование

**Почему два региона?**

1. **Географическое распределение:** Москва (центр) и Санкт-Петербург (северо-запад) обеспечивают покрытие европейской части России, где сосредоточено ~77% населения
2. **Отказоустойчивость:** Вероятность одновременного сбоя двух географически удаленных регионов крайне мала
3. **Соответствие RTO/RPO:** Два региона достаточно для обеспечения RTO 45 минут и RPO 15 минут
4. **Cost-эффективность:** Больше регионов = выше стоимость (репликация данных, инфраструктура)

**Почему две зоны доступности в каждом регионе?**

1. **Локальная отказоустойчивость:** Защита от сбоя отдельного дата-центра
2. **Нулевой downtime при обновлениях:** Rolling updates между зонами
3. **Соответствие best practices:** Yandex Cloud рекомендует минимум 2 зоны

#### Распределение трафика

**GeoDNS маршрутизация:**

```
if (user_location == "Москва, МО, ЦФО") {
  route to Region 1 (Москва)
} else if (user_location == "СПб, ЛО, СЗФО") {
  route to Region 2 (Санкт-Петербург)
} else {
  route to nearest region by latency
}
```

**Health Check:**
- Проверка доступности региона каждые 5 секунд
- Timeout: 3 секунды
- Unhealthy threshold: 3 последовательных неудачных проверки
- При недоступности региона: автоматическое переключение на другой регион

### 3. Конфигурация базы данных

**Решение: PostgreSQL 15 с Patroni для автоматического failover**

#### Архитектура репликации

```
                  Region 1 (Москва)
                         |
        +----------------+----------------+
        |                                 |
   Zone 1a                           Zone 1b
Read Replica 1a  <----Streaming----  Master
        |           Replication          |
        |           (Synchronous)        |
        |                                |
        +--------------------------------+
                         |
                         | Streaming Replication
                         | (Asynchronous)
                         |
        +----------------+----------------+
        |                                 |
   Region 2 (СПб)                   Region 2 (СПб)
   Zone 2a                           Zone 2b
Read Replica 2a                  Read Replica 2b
```

#### Параметры репликации

**Внутри региона (Synchronous Replication):**

```postgresql
-- postgresql.conf
synchronous_commit = on
synchronous_standby_names = 'replica1a'
```

**Преимущества:**
- Нулевая потеря данных при failover внутри региона (RPO = 0)
- Автоматический failover через Patroni (RTO = 2-5 минут)

**Между регионами (Asynchronous Replication):**

```postgresql
-- postgresql.conf
wal_level = replica
max_wal_senders = 10
max_replication_slots = 10
```

**Преимущества:**
- Низкая latency для write операций (не ждем подтверждения от удаленного региона)
- Высокая доступность (сбой в одном регионе не влияет на другой)

**Компромисс:**
- RPO = 15 минут при failover между регионами (может быть потеряно до 15 минут данных)
- Компенсируется регулярными бэкапами (WAL archiving каждые 15 минут)

#### Patroni конфигурация

**Автоматический failover:**

```yaml
patroni:
  ttl: 30
  loop_wait: 10
  retry_timeout: 30
  maximum_lag_on_failover: 1048576  # 1 MB
  
postgresql:
  parameters:
    max_connections: 500
    shared_buffers: 8GB
    effective_cache_size: 24GB
    work_mem: 64MB
    maintenance_work_mem: 2GB
    
watchdog:
  mode: automatic
  device: /dev/watchdog
  safety_margin: 5
```

**Сценарий failover:**

1. **Обнаружение сбоя Master:** Patroni обнаруживает недоступность Master через etcd (TTL expired)
2. **Выбор новой Master:** Автоматический выбор реплики с наименьшим lag
3. **Промоутирование:** Реплика промотируется в Master (2-3 минуты)
4. **Обновление конфигурации:** Остальные реплики переключаются на новый Master
5. **Обновление DNS/VIP:** Приложения автоматически подключаются к новому Master

**Итоговое RTO при сбое Master:** 2-5 минут

#### Connection Pooling через PgBouncer

**Проблема:**
- PostgreSQL максимум 500 одновременных соединений
- Каждый под приложения открывает 10-20 соединений
- При 50 подах = 500-1000 соединений (превышение лимита)

**Решение: PgBouncer**

```ini
[databases]
insuretech_prod = host=postgresql-master port=5432 dbname=insuretech

[pgbouncer]
pool_mode = transaction
max_client_conn = 10000
default_pool_size = 50
reserve_pool_size = 25
```

**Преимущества:**
- Поддержка 10,000+ клиентских соединений при 50 серверных соединениях
- Уменьшение latency (переиспользование соединений)
- Изоляция приложения от сбоев БД (retry logic)

#### Резервное копирование

**Стратегия:**

1. **Continuous WAL Archiving:**
   - WAL-сегменты архивируются в Object Storage каждые 15 минут
   - Обеспечивает RPO = 15 минут
   - Geo-replication в оба региона

2. **Full Backup:**
   - Полный бэкап базы данных раз в сутки (ночью)
   - Retention: 30 дней
   - Compression: gzip (уменьшение размера на 70-80%)

3. **Point-in-Time Recovery (PITR):**
   - Возможность восстановления на любой момент времени за последние 30 дней
   - Используется для восстановления после логических ошибок (удаление данных)

**Скрипт бэкапа:**

```bash
#!/bin/bash
# Continuous WAL archiving
archive_command = 'aws s3 cp %p s3://insuretech-wal-archive/%f --region ru-central1'

# Full backup (pg_basebackup)
pg_basebackup -D /backup/full -Ft -z -P -U replicator \
  -h postgresql-master -p 5432
  
# Upload to Object Storage
aws s3 cp /backup/full s3://insuretech-backups/$(date +%Y%m%d)/ \
  --region ru-central1
```

**Тестирование восстановления:**
- Автоматическое тестирование restore каждый месяц
- Проверка целостности бэкапов (checksum verification)
- Drill exercises для команды (симуляция сбоя)

### 4. Балансировка нагрузки

**Решение: Трёхуровневая балансировка**

#### Уровень 1: Global Load Balancer (GeoDNS)

**Технология:** Yandex Application Load Balancer + GeoDNS

**Функции:**
- Географическая маршрутизация трафика
- Health checks регионов
- Automatic failover при недоступности региона
- SSL/TLS termination

**Конфигурация:**

```yaml
global_lb:
  listeners:
    - name: https
      port: 443
      protocol: HTTPS
      ssl_certificate: letsencrypt-wildcard
      
  backend_groups:
    - name: region-1-moscow
      backends:
        - target: region1-lb.insuretech.ru
          port: 443
          weight: 100
          health_check:
            type: HTTP
            path: /health
            port: 443
            interval: 5s
            timeout: 3s
            unhealthy_threshold: 3
            healthy_threshold: 2
    
    - name: region-2-spb
      backends:
        - target: region2-lb.insuretech.ru
          port: 443
          weight: 100
          health_check:
            type: HTTP
            path: /health
            port: 443
            interval: 5s
            timeout: 3s
            unhealthy_threshold: 3
            healthy_threshold: 2
  
  routing:
    - geo_location: "Moscow,MO"
      backend_group: region-1-moscow
    - geo_location: "SPb,LO"
      backend_group: region-2-spb
    - default:
        backend_group: region-1-moscow
        failover: region-2-spb
```

#### Уровень 2: Regional Load Balancer

**Технология:** Yandex Network Load Balancer (L4)

**Функции:**
- Балансировка между зонами доступности внутри региона
- Health checks Kubernetes кластеров
- TCP/UDP load balancing

**Конфигурация:**

```yaml
regional_lb:
  name: region1-lb
  type: external
  listeners:
    - name: https
      port: 443
      protocol: TCP
      
  targets:
    - zone: ru-central1-a
      subnet: k8s-zone1a-subnet
      addresses:
        - 10.1.1.10  # K8s Ingress Zone 1a
    - zone: ru-central1-b
      subnet: k8s-zone1b-subnet
      addresses:
        - 10.1.2.10  # K8s Ingress Zone 1b
  
  health_check:
    type: TCP
    port: 443
    interval: 2s
    timeout: 1s
    unhealthy_threshold: 2
    healthy_threshold: 2
```

#### Уровень 3: Kubernetes Service (ClusterIP + Ingress)

**Ingress Controller:** Nginx Ingress Controller

**Функции:**
- L7 load balancing (HTTP/HTTPS)
- Path-based routing
- Rate limiting
- WebSocket support

**Конфигурация:**

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: insuretech-ingress
  annotations:
    nginx.ingress.kubernetes.io/rate-limit: "100"  # requests per second
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.ingress.kubernetes.io/websocket-services: "osago-aggregator"
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - api.insuretech.ru
      secretName: insuretech-tls
  rules:
    - host: api.insuretech.ru
      http:
        paths:
          - path: /api/v1/core
            pathType: Prefix
            backend:
              service:
                name: core-app
                port:
                  number: 8080
          - path: /api/v1/osago
            pathType: Prefix
            backend:
              service:
                name: osago-aggregator
                port:
                  number: 8080
```

**Service (ClusterIP):**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: core-app
spec:
  type: ClusterIP
  selector:
    app: core-app
  ports:
    - name: http
      port: 8080
      targetPort: 8080
      protocol: TCP
  sessionAffinity: None  # Round-robin balancing
```

#### Health Checks на всех уровнях

**1. Kubernetes Liveness Probe:**

```yaml
livenessProbe:
  httpGet:
    path: /actuator/health/liveness
    port: 8080
  initialDelaySeconds: 30
  periodSeconds: 10
  timeoutSeconds: 5
  failureThreshold: 3
```

**Функция:** Перезапуск пода при неработоспособности

**2. Kubernetes Readiness Probe:**

```yaml
readinessProbe:
  httpGet:
    path: /actuator/health/readiness
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 5
  timeoutSeconds: 3
  failureThreshold: 3
```

**Функция:** Исключение пода из балансировки при неготовности принимать трафик

**3. Kubernetes Startup Probe:**

```yaml
startupProbe:
  httpGet:
    path: /actuator/health/liveness
    port: 8080
  initialDelaySeconds: 0
  periodSeconds: 5
  timeoutSeconds: 3
  failureThreshold: 30  # 30 * 5 = 150 seconds max startup time
```

**Функция:** Задержка liveness/readiness проверок для медленно стартующих приложений

**4. Regional LB Health Check:**
- Проверка доступности Kubernetes Ingress
- TCP health check на порт 443
- Interval: 2 секунды

**5. Global LB Health Check:**
- Проверка доступности региона
- HTTP health check на /health endpoint
- Interval: 5 секунд

### 5. Failover-стратегия

**Цель:** Обеспечить RTO ≤ 45 минут, RPO ≤ 15 минут

#### Уровни failover

**Уровень 1: Pod failure**

- **Детекция:** Liveness probe failed
- **Действие:** Kubernetes автоматически перезапускает под
- **RTO:** 30 секунд - 1 минута
- **RPO:** 0 (нет потери данных)
- **Автоматизация:** Полностью автоматическая

**Уровень 2: Zone failure (недоступность зоны доступности)**

- **Детекция:** Все поды в зоне недоступны, health checks failed
- **Действие:** Regional Load Balancer перенаправляет трафик на другую зону
- **RTO:** 1-2 минуты
- **RPO:** 0 (нет потери данных, синхронная репликация БД)
- **Автоматизация:** Полностью автоматическая

**Уровень 3: Database Master failure**

- **Детекция:** Patroni обнаруживает недоступность Master через etcd
- **Действие:** 
  1. Patroni автоматически промотирует Read Replica в Master
  2. Остальные реплики переключаются на новый Master
  3. Приложения переподключаются через VIP/DNS
- **RTO:** 2-5 минут
- **RPO:** 0 (синхронная репликация внутри региона)
- **Автоматизация:** Полностью автоматическая (Patroni + Watchdog)

**Уровень 4: Region failure (недоступность целого региона)**

- **Детекция:** Global Load Balancer обнаруживает недоступность региона (health checks failed)
- **Действие:**
  1. Global LB переключает весь трафик на второй регион
  2. Второй регион обрабатывает как read, так и write операции
- **RTO:** 5-10 минут (автоматическое переключение трафика)
- **RPO:** До 15 минут (асинхронная репликация между регионами)
- **Автоматизация:** Автоматическое переключение трафика, но может потребоваться ручное вмешательство для промоутирования Read Replica в Master

**Уровень 5: Disaster Recovery (полная потеря Region 1)**

**Сценарий:** Катастрофический сбой в Region 1 (пожар в ДЦ, природная катастрофа и т.д.)

**Действия:**

1. **Немедленные (0-5 минут):**
   - Global LB автоматически переключает трафик на Region 2
   - Приложения в Region 2 продолжают обслуживать read запросы

2. **Промоутирование БД (5-15 минут):**
   ```bash
   # Manual promotion of Read Replica to Master
   patronictl -c /etc/patroni/patroni.yml failover \
     --master postgresql-master-region1 \
     --candidate postgresql-replica-region2a \
     --force
   ```

3. **Активация Kafka (15-20 минут):**
   ```bash
   # Stop MirrorMaker 2 replication
   kafka-mirror-maker-2-stop.sh
   
   # Reconfigure Kafka in Region 2 as primary
   kafka-configs.sh --bootstrap-server kafka-region2:9092 \
     --entity-type brokers --entity-name 0 \
     --alter --add-config leader.replication.throttled.rate=1000000000
   ```

4. **Обновление DNS (20-30 минут):**
   - Обновление DNS записей для направления трафика напрямую в Region 2
   - TTL DNS: 5 минут (быстрое распространение изменений)

5. **Проверка и мониторинг (30-45 минут):**
   - Проверка доступности всех сервисов
   - Мониторинг ошибок и latency
   - Уведомление команды о завершении failover

**Итоговое RTO:** 30-45 минут (укладываемся в требование ≤ 45 минут)

**Итоговое RPO:** До 15 минут (потеря данных, которые не успели реплицироваться)

#### Восстановление после Disaster Recovery

**Когда Region 1 восстанавливается:**

1. **Восстановление БД из бэкапа (если необходимо)**
2. **Настройка репликации от Region 2 (новый Master) к Region 1**
3. **Проверка синхронизации данных**
4. **Постепенное переключение трафика обратно на Region 1 (Blue-Green deployment)**
5. **Финальная проверка и мониторинг**

**Время восстановления:** 2-4 часа

### 6. CDN для статического контента

**Решение: Yandex CDN**

#### Функции

- Кэширование статических ресурсов (CSS, JS, images, fonts)
- Edge locations во всех регионах РФ
- Автоматическое сжатие (Gzip, Brotli)
- SSL/TLS offloading
- DDoS protection

#### Конфигурация

```yaml
cdn:
  origin:
    - domain: static.insuretech.ru
      protocol: HTTPS
  
  caching:
    - path: "*.css"
      ttl: 86400  # 24 hours
    - path: "*.js"
      ttl: 86400
    - path: "*.jpg,*.png,*.svg"
      ttl: 604800  # 7 days
    - path: "*.woff,*.woff2"
      ttl: 2592000  # 30 days
  
  compression:
    - type: gzip
      level: 6
    - type: brotli
      level: 4
  
  security:
    - ddos_protection: enabled
    - rate_limiting: 1000  # requests per second per IP
```

#### Преимущества

- **Единое время загрузки:** Пользователи из любого региона получают контент из ближайшего Edge location
- **Снижение нагрузки на origin:** 80-90% запросов обслуживаются из CDN
- **Улучшение производительности:** Latency снижается с 100-200ms до 10-30ms

### 7. Шардирование базы данных

**Решение: Не требуется на текущем этапе**

#### Анализ

**Текущее состояние:**
- Объем данных: 50 GB
- Транзакции: ~100-200 TPS (transactions per second)
- PostgreSQL эффективно работает с БД до 1-2 TB

**Прогноз роста:**
- При активном расширении: рост до 500 GB за 2-3 года
- При очень агрессивном росте: до 1 TB за 5 лет

**Рекомендация:**
- Шардирование не требуется сейчас
- Рассмотреть шардирование при достижении:
  - 500 GB данных, ИЛИ
  - 10,000+ TPS, ИЛИ
  - Latency запросов > 100ms

#### Потенциальные стратегии шардирования (для будущего)

**Вариант 1: Шардирование по client_id (Hash-based)**

```sql
-- Определение шарда по хешу client_id
shard_id = hash(client_id) % num_shards

-- Примеры:
-- Client 1 (hash: 12345) -> Shard 0
-- Client 2 (hash: 67890) -> Shard 1
-- Client 3 (hash: 11111) -> Shard 0
```

**Преимущества:**
- Равномерное распределение данных
- Простота реализации

**Недостатки:**
- Сложность join-ов между шардами
- Невозможность изменить количество шардов без полного ре-шардирования

**Вариант 2: Шардирование по региону клиента (Geo-based)**

```sql
-- Примеры:
-- Client from Moscow -> Shard Moscow
-- Client from SPb -> Shard SPb
-- Client from Novosibirsk -> Shard Novosibirsk
```

**Преимущества:**
- Географическая локальность данных (низкая latency)
- Соответствие юридическим требованиям (данные хранятся в регионе клиента)

**Недостатки:**
- Неравномерное распределение данных (Москва >> другие регионы)

**Рекомендуемый подход для будущего:**
- Комбинированное шардирование: по региону + hash внутри региона

---

## Технологический стек

### Cloud Provider

**Yandex Cloud**

**Обоснование:**
- Соответствие 152-ФЗ (данные хранятся в РФ)
- Высокая доступность инфраструктуры (99.95% SLA)
- Наличие регионов в Москве и Санкт-Петербурге
- Полный спектр управляемых сервисов

### Orchestration

**Kubernetes 1.28+**

**Компоненты:**
- Managed Kubernetes Service (Yandex Managed Service for Kubernetes)
- Calico CNI для сетевой политики
- Cilium для advanced networking (опционально)

### Database

**PostgreSQL 15**

**Дополнительные компоненты:**
- **Patroni:** автоматический failover и управление репликацией
- **PgBouncer:** connection pooling
- **pg_stat_statements:** мониторинг slow queries
- **pgAudit:** аудит операций с данными

### Cache

**Redis 7**

**Конфигурация:**
- Redis Sentinel для автоматического failover
- Replication factor: 2 (Master + 1 Replica)
- Persistence: AOF (Append-Only File) для durability

### Message Broker

**Apache Kafka 3.5**

**Компоненты:**
- **Kafka Connect:** интеграция с PostgreSQL (Transactional Outbox pattern через Debezium CDC)
- **MirrorMaker 2:** репликация между регионами
- **Schema Registry:** управление схемами сообщений

### Load Balancers

- **Global:** Yandex Application Load Balancer (L7)
- **Regional:** Yandex Network Load Balancer (L4)
- **Ingress:** Nginx Ingress Controller (L7)

### CDN

**Yandex CDN**

### Object Storage

**Yandex Object Storage (S3-compatible)**

**Использование:**
- Бэкапы БД
- Логи приложений (long-term storage)
- Статические файлы (images, documents)

### Monitoring & Observability

**Метрики:**
- **Prometheus:** сбор метрик
- **Grafana:** визуализация
- **Alertmanager:** алерты

**Логирование:**
- **ELK Stack:**
  - Elasticsearch: хранение и поиск логов
  - Logstash: обработка и трансформация логов
  - Kibana: визуализация и анализ

**Tracing:**
- **Jaeger:** distributed tracing для отладки межсервисных взаимодействий

**Uptime Monitoring:**
- **Pingdom / UptimeRobot:** внешний мониторинг доступности

### CI/CD

**Инструменты:**
- **GitLab CI / GitHub Actions:** автоматизация сборки и тестирования
- **ArgoCD:** GitOps для деплоя в Kubernetes
- **Helm:** пакетирование Kubernetes манифестов

**Pipeline:**

```yaml
stages:
  - build
  - test
  - security_scan
  - deploy_staging
  - integration_tests
  - deploy_production
  - smoke_tests

deploy_production:
  stage: deploy_production
  script:
    - argocd app sync insuretech-production
    - argocd app wait insuretech-production --health
  environment:
    name: production
    url: https://api.insuretech.ru
  only:
    - main
```

---

## SLA и расчет доступности

### Формула расчета

**Общая доступность системы (последовательные компоненты):**

```
Availability_total = Availability_1 × Availability_2 × ... × Availability_n
```

**Доступность с резервированием (параллельные компоненты):**

```
Availability_redundant = 1 - (1 - Availability_1) × (1 - Availability_2)
```

### Компоненты и их доступность

| Компонент | Доступность | Downtime/год | Обоснование |
|-----------|-------------|--------------|-------------|
| Global Load Balancer | 99.99% | 52 минуты | Managed service, multi-region |
| Regional Load Balancer | 99.95% | 4.38 часов | Managed service |
| Kubernetes Cluster (multi-zone) | 99.95% | 4.38 часов | Multi-zone deployment |
| PostgreSQL (Patroni) | 99.95% | 4.38 часов | Автоматический failover |
| Redis (Sentinel) | 99.9% | 8.76 часов | Master-Replica с Sentinel |
| Kafka (multi-broker) | 99.95% | 4.38 часов | 3 brokers, replication factor 3 |

### Расчет итоговой доступности

**Single Region (без failover):**

```
Availability_single = 0.9999 × 0.9995 × 0.9995 × 0.9995 × 0.999 × 0.9995
                    = 0.99740 ≈ 99.74%
Downtime = 22.8 часов в год
```

**Не удовлетворяет требованию 99.9%**

**Multi-Region (с автоматическим failover):**

```
Availability_region1 = 0.99740
Availability_region2 = 0.99740

Availability_multi_region = 1 - (1 - 0.99740) × (1 - 0.99740)
                          = 1 - 0.00260 × 0.00260
                          = 1 - 0.00000676
                          = 0.99999324 ≈ 99.9993%

Downtime = 0.35 часов в год = 21 минут в год
```

**Превышает требование 99.9% (допустимый downtime: 8.76 часов в год)**

### Выводы

1. **Single-region deployment НЕ обеспечивает 99.9% доступность**
2. **Multi-region deployment с автоматическим failover обеспечивает 99.9%+ доступность**
3. **Резервирование критических компонентов (БД, Kafka) является обязательным**

---

## Стоимость инфраструктуры (примерная оценка)

### Region 1 (Москва)

| Компонент | Конфигурация | Количество | Стоимость/мес (₽) |
|-----------|--------------|------------|-------------------|
| Kubernetes Nodes | 8 CPU, 32GB RAM | 12 (6 per zone) | 240,000 |
| PostgreSQL Master | 8 CPU, 64GB RAM | 1 | 60,000 |
| PostgreSQL Replica | 8 CPU, 64GB RAM | 1 | 60,000 |
| Redis | 4 CPU, 16GB RAM | 2 | 30,000 |
| Kafka | 4 CPU, 16GB RAM | 3 | 45,000 |
| Regional LB | - | 1 | 5,000 |
| Object Storage | 1 TB | - | 2,000 |

**Итого Region 1:** ~442,000 ₽/месяц

### Region 2 (Санкт-Петербург)

**Итого Region 2:** ~442,000 ₽/месяц (аналогично Region 1)

### Shared Services

| Компонент | Стоимость/мес (₽) |
|-----------|-------------------|
| Global Load Balancer | 10,000 |
| CDN (10 TB traffic) | 50,000 |
| Monitoring (Prometheus, Grafana, ELK) | 30,000 |

**Итого Shared:** ~90,000 ₽/месяц

### Общая стоимость

**Итого:** ~974,000 ₽/месяц ≈ **1,000,000 ₽/месяц** или **12,000,000 ₽/год**

**На 1 пользователя (при 100,000 активных пользователей):** 10 ₽/месяц

---

## Рекомендации по внедрению

### Этап 1: Подготовка (1 месяц)

1. Выбор и настройка облачного провайдера (Yandex Cloud)
2. Создание сетевой топологии (VPC, subnets)
3. Настройка IAM (Identity and Access Management)
4. Подготовка CI/CD pipeline

### Этап 2: Развертывание Single Region (1 месяц)

1. Развертывание Kubernetes в Region 1 (2 зоны)
2. Настройка PostgreSQL с Patroni
3. Развертывание приложений
4. Настройка мониторинга
5. Нагрузочное тестирование

### Этап 3: Развертывание Multi-Region (1 месяц)

1. Развертывание инфраструктуры в Region 2
2. Настройка репликации БД между регионами
3. Настройка Kafka MirrorMaker 2
4. Настройка Global Load Balancer
5. Тестирование failover сценариев

### Этап 4: Migration и Go-Live (1 месяц)

1. Blue-Green deployment для миграции с текущей инфраструктуры
2. Постепенное переключение трафика (Canary deployment)
3. Мониторинг и оптимизация
4. Обучение команды операционным процедурам

**Общее время внедрения:** 4 месяца

---

## Заключение

Разработанная технологическая архитектура обеспечивает:

1. **Высокую доступность:** 99.9%+ (превышает требование)
2. **Отказоустойчивость:** RTO ≤ 45 минут, RPO ≤ 15 минут
3. **Масштабируемость:** Горизонтальное масштабирование всех компонентов
4. **Географическое распределение:** Единое время загрузки для всех регионов РФ
5. **Cost-эффективность:** Оптимальное использование ресурсов через автомасштабирование

Архитектура готова к планируемому росту бизнеса и может быть расширена дополнительными регионами при необходимости.
