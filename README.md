# OrderFlow
## Система асинхронной обработки заказов с уведомлениями и метриками

### Общее описание системы

* Название: OrderFlow — платформа для приёма, валидации, обработки заказов и уведомлений клиентов.
* Цель: Создать отказоустойчивую, масштабируемую систему заказов, где каждый сервис делает одну вещь, общается через Kafka, мониторится через Prometheus, а все изменения БД версионируются через Liquibase.
* Бизнес-сценарий: Пользователь (клиент) отправляет заказ через API → заказ проходит валидацию → резервирование товара → сохранение → отправка email/SMS уведомления → статус заказа отслеживается.

### Архитектура микросервисов (4 сервиса + congig-сервер + discovery)

* Config Server:	Хранит конфиги всех сервисов, порт 8888
* Discovery Service (Eureka):	Регистрация и поиск сервисов, порт 8761
* Order Service:	Приём заказов, валидация, сохранение в БД (PostgreSQL), порт 8081
* Processing Service:	Резервирование товаров и обновление статуса, порт 8082
* Notification Service:	Отправка email/SMS через фоновые задачи, порт 8083
* API Gateway (Spring Cloud Gateway):	Маршрутизация, проверка JWT токена (Spring Security), порт 8080

### Взаимодействие через Kafka

Topics:
* order.created – Order Service → Processing Service
* order.processed – Processing Service → Notification Service
* order.failed – любой сервис → Dead Letter Queue (для метрик)
* Consumer groups – независимые группы для каждого сервиса.

### Технологический стек

* Java 25
* Framework:	Spring Boot 3.x, Spring Cloud 2023.x
* Security:	Spring Security + JWT
* БД (основная):	PostgreSQL 16
* БД (уведомления):	PostgreSQL (отдельная схема)
* Миграции:	Liquibase (XML или YAML)
* Очередь сообщений:	Apache Kafka + Spring Kafka
* Фоновые задачи:	@Async + ThreadPoolTaskExecutor или @Scheduled
* Мониторинг:	Micrometer + Prometheus
* Трейсинг:	Zipkin или Micrometer Tracing
* Сборка:	Maven

