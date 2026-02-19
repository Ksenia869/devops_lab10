# Практика: helm, kompose, kustomize
Берём за основу 2 docker-compose проекта из прошлых работ– flask-redis и
prometheus-grafana.
Задачи:
1. Из проекта prometheus-grafana создаём helm-chart и развёртываем в k8s
2. Из проекта flask-app создаём prod и dev окружения через kustomize

Перед началом работы удалим старые ресурсы из кластера

![img](file_lab10/res1.PNG)
Установка Helm

Установка Kompose

За основу берём работу из темы docker-compose

Kompose convert– конвертирует compose манифест helm chart
![img](file_lab10/res2.PNG)
![img](file_lab10/res3.PNG)

 в grafana-service.yaml Добавим тип сервиса LoadBalancer и укажем ExternalIPs
 ```
apiVersion: v1
kind: Service
metadata:
  annotations:
    kompose.cmd: kompose convert --chart
    kompose.version: 1.34.0 (cbf2835db)
  labels:
    io.kompose.service: grafana
  name: grafana
spec:
  type: LoadBalancer
  ports:
    - name: "3000"
      port: 3000
      targetPort: 3000
  externalIPs:
    - 10.0.2.15
  selector:
    io.kompose.service: grafana
```
изменим название чарта в файле Chart.yaml и переименуем весь каталог из compose в promgra
```
name: promgra
description: A generated Helm Chart for compose from Skippbox Kompose
version: 0.0.1
apiVersion: v2
keywords:
  - compose
sources:
home:
```
упаковываю чарт и устанавливаю релиз с именем «promgra» 

![img](file_lab10/res4.PNG)

проверяем

![img](file_lab10/res5.PNG)

Добавим values к чарту
```
apiVersion: v1
kind: Service
metadata:
  annotations:
    kompose.cmd: kompose convert --chart
    kompose.version: 1.34.0 (cbf2835db)
  labels:
    io.kompose.service: grafana
  name: grafana
spec:
  type: LoadBalancer
  ports:
    - name: "3000"
      port: {{ .Values.EXTERNAL_PORT }}
      targetPort: 3000
  externalIPs:
    - {{ .Values.EXTERNAL_IP }}
  selector:
    io.kompose.service: grafana
```
Создаём файл values.yaml рядом с Chart.yaml
```
EXTERNAL_IP: 10.0.2.15
EXTERNAL_PORT: 3113
GF_ADMIN_PASSWORD: HiGrafana
```
переопределим порт при апгрейде на 3456

![img](file_lab10/res6.PNG)

пробросим порт 3456

![img](file_lab10/res7.PNG)

Демонтаж релиза

![img](file_lab10/res8.PNG)

Задача: из одного базового проекта (flask-redis) развернуть две
инсталляции в прод и дев окружения
с кастомизированными параметрами (Kustomize)

1. Переносим манифесты flask
в отдельный каталог base

![img](file_lab10/res9.PNG)

2. Внутри base создаём
файл kustomization.yaml
```
labels:
- includeSelectors: true
  pairs:
    app: 'devops-course-2026'

resources:
- flask-service.yml
- flask.yml
- redis-service.yml
- redis.yml
```
проверяем

![img](file_lab10/res10.PNG)

Рядом с каталогом base создаём еще два каталога:
prod и dev
В каждый новый каталог кладём файл
kustomization.yaml

dev/kustomization.yaml
```
resources:
- ../base

namePrefix: dev-

labels:
- includeSelectors: true
  pairs:
    environment: dev
```
/prod/kustomization.yaml
```
resources:
- ../base

namePrefix: prod-

labels:
- includeSelectors: true
  pairs:
    environment: prod
```
проверяем

![img](file_lab10/res11.PNG)
![img](file_lab10/res12.PNG)

Создаю dev/service-patch.yaml и проверяю
```
- op: replace
  path: /spec/ports/0/port
  value: 54321
```
вношу изменения в dev/kustomization.yaml
```
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
- ../base

namePrefix: dev-

labels:
- includeSelectors: true
  pairs:
    environment: dev

patches:
- path: service-patch.yaml
  target:
    labelSelector: 'svc=flask-front'
```
и в flask-service.yml
```
apiVersion: v1
kind: Service
metadata:
  name: service-devops
  labels:
    app: flask-app
    svc: flask-front
spec:
  type: LoadBalancer
  selector:
    app: flask-app
    svc: front
  ports:
  - name: flask-port
    port: 12345
    targetPort: 5000
  externalIPs:
  - 10.0.2.15
```
результат
```
ksenia@ubuntu:~/lab10$ kubectl kustomize dev
apiVersion: v1
kind: Service
metadata:
  labels:
    app: devops-course-2026
    environment: dev
  name: dev-redis
spec:
  ports:
  - port: 6379
    targetPort: 6379
  selector:
    app: devops-course-2026
    environment: dev
    svc: db
  type: ClusterIP
---
apiVersion: v1
kind: Service
metadata:
  labels:
    app: devops-course-2026
    environment: dev
    svc: flask-front
  name: dev-service-devops
spec:
  externalIPs:
  - 10.0.2.15
  ports:
  - name: flask-port
    port: 54321
    targetPort: 5000
  selector:
    app: devops-course-2026
    environment: dev
    svc: front
  type: LoadBalancer
---
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: devops-course-2026
    environment: dev
  name: dev-flask-app
spec:
  replicas: 5
  selector:
    matchLabels:
      app: devops-course-2026
      environment: dev
      svc: front
  template:
    metadata:
      labels:
        app: devops-course-2026
        environment: dev
        svc: front
    spec:
      containers:
      - image: flask:v1
        imagePullPolicy: IfNotPresent
        name: flask
        ports:
        - containerPort: 5000
        resources:
          limits:
            memory: 256Mi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: devops-course-2026
    environment: dev
  name: dev-redis
spec:
  replicas: 1
  selector:
    matchLabels:
      app: devops-course-2026
      environment: dev
  template:
    metadata:
      labels:
        app: devops-course-2026
        environment: dev
        svc: db
    spec:
      containers:
      - image: redis:alpine
        imagePullPolicy: IfNotPresent
        name: redis
        ports:
        - containerPort: 6379
```
Применяем в кластер манифесты c dev кастомизацией

![img](file_lab10/res13.PNG)

Применяем в кластер манифесты c prod кастомизацией

![img](file_lab10/res14.PNG)

Кастомизируем количество реплик в dev окружении
Добавляем ещё один файл с патчем (на деплоймент)
Ссылаемся на него из dev/kuztomization.yaml

dev/deployment-patch.yaml
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: flask-app
spec:
  replicas: 2
```
dev/kuztomization.yaml
```
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
- ../base

namePrefix: dev-

labels:
- includeSelectors: true
  pairs:
    environment: dev

patches:
- path: service-patch.yaml
  target:
    labelSelector: 'svc=flask-front'
- path: deployment-patch.yaml
```
проверяем

![img](file_lab10/res15.PNG)

Исправляю app.py, dev/deployment-patch.yaml, prod/deployment-patch.yaml, base\flask.yml

 dev/deployment-patch.yaml
 ```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: flask-app
spec:
  replicas: 2
  template:
    spec:
      containers:
        - name: flask
          env:
            - name: REDIS_HOST
              value: 'dev-redis'
            - name: ENV
              value: 'DEVELOPMENT'
 ```
 prod/deployment-patch.yaml
  ```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: flask-app
spec:
  template:
    spec:
      containers:
        - name: flask
          env:
            - name: REDIS_HOST
              value: 'prod-redis'
            - name: ENV
              value: 'PRODUCTION'
```
пересобираю образ

![img](file_lab10/res16.PNG)

Применяю кастомизацию
```
ksenia@ubuntu:~/lab10$ kubectl apply -k prod
service/prod-redis unchanged
service/prod-service-devops unchanged
deployment.apps/prod-flask-app unchanged
deployment.apps/prod-redis unchanged
ksenia@ubuntu:~/lab10$ kubectl apply -k dev
service/dev-redis unchanged
service/dev-service-devops unchanged
deployment.apps/dev-flask-app configured
deployment.apps/dev-redis unchanged
ksenia@ubuntu:~/lab10$ 
```
проверяю

![img](file_lab10/res17.PNG)