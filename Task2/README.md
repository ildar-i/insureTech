# Task 2: Динамическое масштабирование контейнеров

## Описание
Настройка автоматического масштабирования подов в Kubernetes на основе утилизации памяти.

## Файлы

### 1. deployment.yaml
Манифест Deployment для тестового приложения:
- Начальное количество реплик: 1
- Лимит памяти: 30Mi
- Requests памяти: 20Mi
- Настроены liveness и readiness пробы для мониторинга здоровья подов

### 2. service.yaml
Манифест Service для доступа к приложению:
- Тип: NodePort (для доступа из Minikube)
- Порт: 8080

### 3. hpa.yaml
Манифест Horizontal Pod Autoscaler:
- Целевая утилизация памяти: 80%
- Минимальное количество реплик: 1
- Максимальное количество реплик: 10
- Настроены политики масштабирования для плавного изменения количества подов

### 4. locustfile.py
Сценарий нагрузочного тестирования для Locust

## Инструкция по развертыванию

### 1. Запуск Minikube
```bash
minikube start
minikube addons enable metrics-server
```

### 2. Применение манифестов
```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f hpa.yaml
```

### 3. Проверка развертывания
```bash
# Проверить, что поды запущены
kubectl get pods

# Проверить состояние HPA
kubectl get hpa

# Получить URL сервиса
minikube service scaletestapp --url
```

### 4. Запуск нагрузочного теста
```bash
# Установить Locust (если еще не установлен)
pip install locust

# Запустить Locust
locust

# Открыть веб-интерфейс: http://localhost:8089
# Указать:
# - Number of users: 100-500
# - Spawn rate: 10
# - Host: URL из команды "minikube service scaletestapp --url"
```

### 5. Мониторинг масштабирования
```bash
# Смотреть в реальном времени
kubectl get hpa -w

# Или открыть Kubernetes Dashboard
minikube dashboard

# Проверить метрики подов
kubectl top pods
```

## Ожидаемое поведение

При увеличении нагрузки:
1. Утилизация памяти подов начнет расти
2. Когда утилизация превысит 80%, HPA создаст дополнительные реплики
3. Количество подов будет масштабироваться до максимума 10
4. При снижении нагрузки поды будут удаляться с задержкой (stabilizationWindowSeconds)

## Скриншоты
После выполнения нагрузочного теста необходимо сделать скриншоты:
- Kubernetes Dashboard с информацией о подах
- Вывод команды `kubectl get hpa`
- Вывод команды `kubectl top pods`
- Графики нагрузки из Locust
