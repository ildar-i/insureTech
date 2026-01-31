# Проектирование системы продажи ОСАГО - Решения и обоснования

## Обзор решения

Система ОСАГО предназначена для обработки до 2500 одновременных пользователей в пик нагрузки. Каждая заявка отправляется во все страховые компании (5-10 компаний), и предложения должны отображаться на экране пользователя в реальном времени по мере их поступления.

---

## Ключевые архитектурные решения

### 1. Новый сервис: osago-aggregator

**Обоснование выделения отдельного сервиса:**
- **Изоляция нагрузки:** ОСАГО - это высоконагруженная функциональность с пиковой нагрузкой 2500 одновременных пользователей. Выделение в отдельный сервис позволяет изолировать эту нагрузку от core-app
- **Независимое масштабирование:** osago-aggregator можно масштабировать независимо от core-app
- **Специализированная логика:** Сервис содержит специфичную логику работы с временными заявками, тайм-аутами (60 сек) и WebSocket-соединениями
- **Паттерны отказоустойчивости:** Применение Circuit Breaker, Retry, Timeout изолировано в одном сервисе

### 2. Хранилище данных для osago-aggregator

**Решение: Используется собственная база данных (PostgreSQL или Redis)**

**Обоснование:**
- **Временное хранение заявок:** Заявки хранятся в течение 60 секунд (пока идет опрос страховых компаний)
- **Кэширование предложений:** Полученные предложения от страховых компаний временно хранятся для отправки через WebSocket и Kafka
- **Состояние обработки:** Необходимо отслеживать состояние каждой заявки (отправлено в N компаний, получено M ответов)
- **TTL (Time To Live):** Redis отлично подходит для временного хранения с автоматическим удалением по истечении TTL
- **Архив:** Завершенные заявки сохраняются в PostgreSQL для аналитики и аудита

**Схема данных:**
```
Application:
- id (UUID)
- user_id
- vehicle_data (JSON)
- status (PENDING, IN_PROGRESS, COMPLETED, EXPIRED)
- created_at
- ttl (60 seconds)

Offer:
- id (UUID)
- application_id
- insurance_company_id
- price
- terms (JSON)
- received_at
```

### 3. API между core-app и osago-aggregator

**Решение: REST API с асинхронной обработкой**

**Эндпоинт:**
```
POST /api/v1/osago/applications
Request:
{
  "user_id": "uuid",
  "vehicle": {
    "vin": "...",
    "model": "...",
    "year": 2020,
    ...
  }
}

Response (200 OK):
{
  "application_id": "uuid",
  "status": "PROCESSING",
  "websocket_url": "wss://osago-aggregator/ws/applications/{application_id}"
}
```

**Обоснование:**
- **Немедленный ответ:** core-app получает application_id сразу и не блокируется
- **Асинхронная обработка:** osago-aggregator обрабатывает заявку в фоне
- **WebSocket URL:** Клиент получает адрес для подключения к WebSocket для получения предложений в реальном времени

### 4. Интеграция с веб-приложением

**Решение: WebSocket для real-time обновлений**

**Обоснование:**
- **Требование бизнеса:** Предложения должны отображаться сразу по мере поступления
- **Двунаправленная связь:** WebSocket позволяет серверу отправлять данные клиенту без повторных запросов
- **Эффективность:** Одно WebSocket-соединение вместо множества HTTP-запросов (polling)
- **Масштабируемость:** 2500 одновременных WebSocket-соединений - приемлемая нагрузка для современных серверов

**Поток работы:**
1. Пользователь заполняет заявку в веб-приложении
2. Веб-приложение отправляет POST-запрос в core-app
3. core-app перенаправляет запрос в osago-aggregator (REST)
4. osago-aggregator возвращает application_id
5. Веб-приложение подключается к WebSocket: `wss://osago-aggregator/ws/applications/{application_id}`
6. osago-aggregator отправляет заявку во все страховые компании
7. По мере получения предложений osago-aggregator отправляет их через WebSocket
8. Веб-приложение отображает предложения в реальном времени
9. После 60 секунд или получения всех ответов WebSocket-соединение закрывается

**Альтернатива: Server-Sent Events (SSE)**
- SSE также подходит, но WebSocket более гибкий (двунаправленная связь)
- SSE проще для однонаправленной передачи данных от сервера к клиенту

### 5. Интеграция через Kafka

**Решение: osago-aggregator публикует события в Kafka**

**Topic: `osago-offers`**

**Обоснование:**
- **Персистентность:** Kafka гарантирует сохранность событий даже при недоступности потребителей
- **Аналитика:** Другие сервисы могут подписаться на события для аналитики и мониторинга
- **Аудит:** История всех предложений сохраняется в Kafka
- **Дублирование каналов:** WebSocket для real-time, Kafka для надежной доставки

**Формат события:**
```json
{
  "event_type": "osago_offer_received",
  "application_id": "uuid",
  "insurance_company_id": "uuid",
  "offer": {
    "price": 5000,
    "terms": {...}
  },
  "timestamp": "2026-01-30T12:00:00Z"
}
```

---

## Паттерны отказоустойчивости

### 1. Rate Limiting

**Применение: core-app API для партнеров**

**Обоснование:**
- **Проблема:** Один из партнеров генерировал 250 RPS, превышая договоренность 20 RPS
- **Решение:** Ограничение на уровне API Gateway или в core-app
- **Реализация:**
  - Token Bucket или Sliding Window алгоритм
  - Лимит: 20 RPS на партнера (по API key)
  - При превышении: HTTP 429 Too Many Requests

**Технологии:**
- Spring Cloud Gateway + Redis Rate Limiter
- Netflix Zuul + Bucket4j
- Nginx rate limiting

**Конфигурация:**
```yaml
rate-limiter:
  partner-api:
    limit: 20
    period: 1s
    burst: 30
```

### 2. Circuit Breaker

**Применение: osago-aggregator → Страховые компании**

**Обоснование:**
- **Проблема:** При недоступности одной страховой компании запросы продолжают отправляться и блокируют потоки
- **Решение:** Circuit Breaker открывается после N неудачных попыток, перестает отправлять запросы на определенное время
- **Состояния:**
  - CLOSED: Нормальная работа
  - OPEN: Блокировка запросов после многих ошибок
  - HALF_OPEN: Пробные запросы для проверки восстановления

**Реализация:**
- Resilience4j Circuit Breaker
- Hystrix (deprecated, но еще используется)

**Конфигурация:**
```yaml
resilience4j:
  circuitbreaker:
    instances:
      insurance-company-api:
        failure-rate-threshold: 50
        wait-duration-in-open-state: 30s
        sliding-window-size: 10
        minimum-number-of-calls: 5
```

**Поведение:**
- При открытии Circuit Breaker для конкретной страховой компании:
  - Запросы к ней не отправляются
  - Пользователь просто не получает предложение от этой компании
  - Остальные страховые компании продолжают работать

### 3. Retry

**Применение: osago-aggregator → Страховые компании**

**Обоснование:**
- **Проблема:** Временные сбои сети или кратковременная недоступность страховой компании
- **Решение:** Автоматические повторные попытки с exponential backoff
- **Стратегия:**
  - Первая попытка: сразу
  - Вторая попытка: через 1 сек
  - Третья попытка: через 2 сек
  - Максимум 3 попытки
  - Общее время с учетом Timeout (60 сек) должно уместиться в бизнес-требование

**Реализация:**
- Resilience4j Retry
- Spring Retry

**Конфигурация:**
```yaml
resilience4j:
  retry:
    instances:
      insurance-company-api:
        max-attempts: 3
        wait-duration: 1s
        exponential-backoff-multiplier: 2
        retry-exceptions:
          - java.net.ConnectException
          - java.net.SocketTimeoutException
```

### 4. Timeout

**Применение: osago-aggregator → Страховые компании**

**Обоснование:**
- **Требование бизнеса:** Максимальное время ожидания ответа от страховой компании - 60 секунд
- **Решение:** Timeout на каждый запрос к страховой компании
- **Поведение:**
  - Если страховая компания не ответила за 60 сек, запрос отменяется
  - Circuit Breaker учитывает timeouts как ошибки
  - Пользователь не получает предложение от этой компании

**Реализация:**
```java
@Timeout(value = 60, unit = TimeUnit.SECONDS)
public Offer getOsagoOffer(Application application, InsuranceCompany company) {
    // HTTP call to insurance company
}
```

**Конфигурация RestTemplate/WebClient:**
```yaml
http-client:
  connection-timeout: 5s
  read-timeout: 60s
```

---

## Обработка множественных экземпляров сервисов

### Проблема
При развертывании osago-aggregator в нескольких экземплярах (pods) возникают вопросы:
1. К какому экземпляру подключается WebSocket клиента?
2. Как гарантировать, что предложения доставляются правильному клиенту?

### Решение 1: Sticky Sessions (Session Affinity)

**Описание:**
- Load Balancer направляет все запросы от одного клиента на один и тот же pod osago-aggregator
- WebSocket-соединение остается на том же pod, который обрабатывает заявку

**Реализация в Kubernetes:**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: osago-aggregator
spec:
  sessionAffinity: ClientIP
  sessionAffinityConfig:
    clientIP:
      timeoutSeconds: 300
```

**Плюсы:**
- Простота реализации
- Не требует внешних компонентов

**Минусы:**
- Неравномерное распределение нагрузки
- При падении pod'a клиент теряет соединение

### Решение 2: Redis Pub/Sub для WebSocket

**Описание:**
- Все экземпляры osago-aggregator подписаны на Redis Pub/Sub
- Когда экземпляр получает предложение от страховой компании:
  1. Сохраняет в БД
  2. Публикует в Redis channel: `osago-offers-{application_id}`
- Все экземпляры osago-aggregator слушают этот channel
- Экземпляр, у которого есть WebSocket-соединение с клиентом, отправляет предложение

**Реализация:**
```java
@Service
public class OfferBroadcaster {
    @Autowired
    private RedisTemplate<String, Offer> redisTemplate;
    
    public void broadcastOffer(Offer offer) {
        String channel = "osago-offers-" + offer.getApplicationId();
        redisTemplate.convertAndSend(channel, offer);
    }
    
    @RedisMessageListener
    public void onOfferReceived(Offer offer) {
        // Найти WebSocket-сессию для application_id
        WebSocketSession session = sessionRegistry.getSession(offer.getApplicationId());
        if (session != null && session.isOpen()) {
            session.sendMessage(new TextMessage(toJson(offer)));
        }
    }
}
```

**Плюсы:**
- Равномерное распределение нагрузки
- Клиент может подключиться к любому pod'у
- Отказоустойчивость: если pod падает, клиент переподключается к другому

**Минусы:**
- Дополнительная зависимость (Redis)
- Немного сложнее в реализации

### Решение 3: Kafka для WebSocket (альтернатива Redis)

Аналогично Redis Pub/Sub, но используется Kafka. Подходит, если уже используется Kafka в архитектуре.

### Рекомендация

**Для production: Redis Pub/Sub (Решение 2)**
- Надежность и масштабируемость
- Равномерное распределение нагрузки
- Отказоустойчивость

---

## Масштабирование и производительность

### Расчет нагрузки

**Пиковая нагрузка:**
- 2500 одновременных пользователей создают заявки
- Каждая заявка отправляется в 10 страховых компаний
- 2500 × 10 = 25,000 исходящих HTTP-запросов к страховым компаниям
- Время ожидания: до 60 секунд

**Требования к osago-aggregator:**
- 2500 активных WebSocket-соединений
- 25,000 параллельных HTTP-запросов к страховым компаниям (с учетом timeout и retry)
- Публикация событий в Kafka: ~25,000 событий в течение 60 секунд (~417 событий/сек)

### Рекомендации по масштабированию

**osago-aggregator:**
- Минимум 3-5 реплик для отказоустойчивости
- Горизонтальное масштабирование по CPU (60-70% утилизация)
- HPA (Horizontal Pod Autoscaler) с метриками:
  - CPU utilization: 60%
  - WebSocket connections count
  - HTTP client thread pool utilization

**Пример HPA:**
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: osago-aggregator-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: osago-aggregator
  minReplicas: 3
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 60
```

**Ресурсы для pod:**
```yaml
resources:
  requests:
    memory: "1Gi"
    cpu: "500m"
  limits:
    memory: "2Gi"
    cpu: "1000m"
```

**HTTP Client настройки:**
```yaml
http-client:
  max-connections: 1000
  max-connections-per-route: 200
  connection-timeout: 5s
  read-timeout: 60s
```

---

## Мониторинг и алерты

### Ключевые метрики

**osago-aggregator:**
- Количество активных WebSocket-соединений
- Количество обрабатываемых заявок
- Время обработки заявки (от создания до получения всех предложений)
- Circuit Breaker состояние для каждой страховой компании
- Количество timeout'ов для каждой страховой компании
- Количество retry попыток
- RPS к страховым компаниям

**Алерты:**
- Circuit Breaker открыт для >50% страховых компаний
- Время обработки заявки >60 секунд
- Количество активных WebSocket-соединений >2000 (приближение к пиковой нагрузке)
- Ошибки публикации в Kafka

**Инструменты:**
- Prometheus + Grafana для метрик
- ELK Stack для логов
- Jaeger для distributed tracing

---

## Заключение

Архитектура системы ОСАГО обеспечивает:
1. **Масштабируемость:** До 2500 одновременных пользователей с возможностью дальнейшего роста
2. **Отказоустойчивость:** Паттерны Circuit Breaker, Retry, Timeout защищают от каскадных сбоев
3. **Real-time обновления:** WebSocket обеспечивает мгновенное отображение предложений
4. **Изоляция нагрузки:** Выделенный сервис osago-aggregator не влияет на core-app
5. **Независимое масштабирование:** Каждый компонент масштабируется по своим метрикам
6. **Надежность:** Redis Pub/Sub обеспечивает доставку предложений при множественных экземплярах сервиса
