# Задание 2. Динамическое масштабирование контейнеров
## Часть 1

Шаги к запуску:

```
minikube start --driver=docker

minikube addons enable metrics-server

kubectl apply -f deployment.yaml

# Ждем запуска 
kubectl get pods -w

kubectl apply -f service.yaml

# Ждем запуска 
kubectl get services

#Получчаем порт сервиса
minikube service scaletestapp-service --url


kubectl apply -f hpa.yaml

# По инструкции в задании открываем дашборд
minikube dashboard 

# Запускаем locust
locust


```

**Файлы:**

- **deployment.yaml** - Kubernetes Deployment
- **service.yaml** - Kubernetes Service
- **hpa.yaml** - HPA на основе памяти
- **locustfile.py** - Скрипт для нагрузочного тестирования

В настройках была одна нода, под нагрузкой в соответствии с настройками памяти стало 2.

![load test](./sub1/pre_load.png)

## Часть 2

Считаем что хелм уже установлен, а наше приложение работает с предыдущего задания. Далее:

```
# Установим prometheus
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

# Установим prometheus-values.yaml
helm install prometheus prometheus-community/prometheus -f prometheus-values.yaml

# Установим обновленный deployment (добавилась секция annotations)
kubectl apply -f deployment.yaml

# запускаем prometheus
minikube service prometheus-server --url
```

Тут можно убедиться в сборе метрик

![load test](./sub2/prom_metrics.png)

```
# Установим prometheus-adapter. Он нужен чтобы Kubernetes HPA мог читать метрики из Prometheus.
helm install prometheus-adapter prometheus-community/prometheus-adapter -f prometheus-adapter-values.yaml

# Установим новый hpa ориентированый на rps
kubectl apply -f hpa-rps.yaml

```

``
`
**Новые файлы:**

**hpa-rps.yaml** - HPA по кастомной метрике RPS
**prometheus-values.yaml** - Настройки Prometheus
**prometheus-adapter-values.yaml** - Настройки Prometheus Adapter

И результат нагрузки:

![load test](./sub2/prom_rps.png)