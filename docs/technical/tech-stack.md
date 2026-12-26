# Технологический стек

> Статус: черновик на основе концепции v0.3. Описанное не является подтверждением реализации. Предложения и открытые вопросы не считаются утверждёнными требованиями.

Утверждён JDK 25 LTS. Для остальных технологий выбираются наиболее актуальные стабильные версии, совместимые между собой и с JDK 25 там, где он используется. Конкретные версии определяются и фиксируются в конфигурациях при создании проекта. Отдельно отмечены утверждённые технологии.

| Компонент | Предлагаемая технология |
|---|---|
| Язык backend | Kotlin/JVM, утверждено |
| JDK | 25 LTS, утверждено |
| Фреймворк | Spring Boot, утверждено; версия уточняется |
| Система сборки backend | Gradle Kotlin DSL; Gradle Multi-Project Build для модульного монолита MVP, утверждено ([решение 0058](../decisions/0058-gradle-multi-project-monolith.md)) |
| Управление backend-зависимостями | Gradle Version Catalog (`gradle/libs.versions.toml`) и BOM, утверждено |
| Основная БД | PostgreSQL, утверждено; MVP — одна БД, отдельная схема каждого модуля ([решение 0063](../decisions/0063-monolith-database-schemas.md)); план-максимум — Database per Service в одном экземпляре PostgreSQL |
| ORM и доступ к данным | Spring Data JPA + Hibernate, утверждено |
| Миграции | Liquibase, утверждено |
| API | REST + OpenAPI (Code-first, springdoc-openapi, генерация в CI/CD), утверждено |
| Взаимодействие модулей MVP | Прямые вызовы через публичные интерфейсы и Spring Application Events; асинхронность выборочно, утверждено ([решение 0062](../decisions/0062-monolith-module-communication.md)) |
| Синхронное межсервисное взаимодействие (план-максимум) | REST (HTTP), утверждено |
| Асинхронное межсервисное взаимодействие (план-максимум) | RabbitMQ с Topic Exchange, утверждено |
| Веб-фреймворк | Spring MVC, утверждено |
| Модель конкурентности | Virtual Threads — основной механизм обработки запросов и блокирующего I/O; Kotlin Coroutines — выборочно, утверждено |
| Периодический запуск фоновых операций | Spring Scheduler (`@Scheduled`), утверждено; прикладная логика определяет операции по предметным данным ([решение 0065](../decisions/0065-mvp-spring-scheduler.md)) |
| Frontend | React + TypeScript, Vite, SPA и Package by Feature, утверждено |
| Распознавание дат в тексте | Natural Language Date Parsing в MVP; `chrono-node` — кандидат, проверка русского языка перед окончательным выбором ([решение 0071](../decisions/0071-natural-language-task-capture.md)) |
| Голосовое создание задач | Speech-to-Text + LLM через Spring AI, план-максимум; конкретные модели и провайдеры уточняются ([решение 0071](../decisions/0071-natural-language-task-capture.md)) |
| Иконки frontend | Lucide (`lucide-react`) — начальный набор иконок; тематический набор может быть подобран при дальнейшем развитии дизайна ([решение 0076](../decisions/0076-orbita-workspace-specification.md)) |
| Android | Kotlin, Kotlin Multiplatform, Jetpack Compose, MVVM, UDF, Package by Feature, Coroutines, Flow и StateFlow ([Android](android.md)) |
| Мобильный веб | Полноценный адаптивный веб-интерфейс в MVP, функциональная равноценность мобильной и десктопной версий; детали PWA проектируются отдельно ([решение 0068](../decisions/0068-responsive-web-mvp.md)) |
| AI | Spring AI, утверждено; версия уточняется |
| HTTP-клиенты (внешние API и межсервисные вызовы в плане-максимуме) | RestClient + Spring HTTP Service Clients, утверждено |
| Загрузка вложений frontend | React Dropzone для выбора и Drag & Drop файлов; собственная реализация HTTP-загрузки в MVP ([решение 0072](../decisions/0072-attachment-upload-ui.md)) |
| Объектное хранилище | S3-совместимое хранилище для вложений, утверждено; конкретная реализация и SDK уточняются |
| Аутентификация и авторизация | С MVP Identity на Spring Security с Authorization Server, OAuth 2.0, OpenID Connect, JWT Access Token, Refresh Token и PasswordEncoder ([0142](../decisions/0142-identity-oauth-mvp.md)) |
| Тестирование backend | JUnit Jupiter (основной), MockK, Testcontainers, WireMock и Spring Boot Test, утверждено |
| Контейнеризация и развёртывание | Docker + Docker Compose, утверждено |
| Reverse proxy и раздача frontend | Nginx, утверждено |
| CI/CD и реестр контейнеров | GitHub Actions + GitHub Container Registry (GHCR) в пределах бесплатного использования, утверждено |
| Наблюдаемость | Spring Boot Actuator, Micrometer, OpenTelemetry, Prometheus, Grafana, Grafana Tempo, SLF4J + Logback; весь стек утверждён для MVP и плана-максимума ([решение 0066](../decisions/0066-mvp-observability-stack.md)) |

MVP реализуется как модульный монолит на Gradle Multi-Project Build. Решения по межсервисному взаимодействию относятся к плану-максимуму; см. [решение 0057](../decisions/0057-monolith-mvp-microservices-max.md).

### Обоснование

Kotlin/JVM, Spring Boot и Gradle Kotlin DSL утверждены для монолитного backend в MVP и микросервисов плана-максимума ([решение 0033](../decisions/0033-backend-core-stack.md)). Spring Boot предоставляет широкий набор возможностей для серверной части, включая безопасность, REST, конфигурацию и доступ к данным. Для backend используется JDK 25 LTS. Версии и координаты backend-зависимостей и плагины централизованно описываются через Gradle Version Catalog (`gradle/libs.versions.toml`); для согласования версий связанных библиотек используются BOM (например, Spring Boot и Spring AI) там, где применимо. Последние совместимые стабильные версии Kotlin, Spring Boot, Gradle и других технологий определяются при создании проекта. См. [решение 0050](../decisions/0050-jdk-and-dependency-management.md).

PostgreSQL позволит показать работу с транзакциями, индексами, сложными запросами и оптимизацией. Spring Data JPA + Hibernate утверждены как основная технология доступа к данным; в обоих этапах реализации доступа к данным относятся к инфраструктурным адаптерам согласно Hexagonal Architecture. См. [решение 0035](../decisions/0035-persistence-jpa-hibernate.md). Изменения схем данных управляются Liquibase; в MVP — в схемах соответствующих модулей единой БД, в плане-максимуме — в рамках собственной БД каждого микросервиса. См. [решение 0036](../decisions/0036-liquibase-migrations.md).

Для обработки HTTP-запросов и блокирующего I/O применяется Spring MVC с Virtual Threads. Kotlin Coroutines используются выборочно, когда оправданы структурированная конкурентность, параллельное выполнение независимых операций или неблокирующие API. Блокирующие операции не требуют дополнительной обёртки в корутины; при их сочетании с императивными транзакциями необходимо сохранять транзакционный контекст. См. [решение 0034](../decisions/0034-backend-concurrency-model.md). Для исходящих REST-запросов используются RestClient и декларативные интерфейсы Spring HTTP Service Clients поверх него. См. [решение 0037](../decisions/0037-rest-http-service-clients.md).

Frontend утверждён как самостоятельное SPA на React и TypeScript со сборкой через Vite. Исходный код организуется по функциональным областям (Package by Feature). См. [решение 0040](../decisions/0040-frontend-stack-and-spa.md).

Spring AI утверждён для взаимодействия с LLM в функциональной области AI. Подробнее: [AI](ai.md) и [решение 0041](../decisions/0041-spring-ai-integration.md).

Для тестирования backend JUnit Jupiter используется как основной тестовый фреймворк. В зависимости от задачи применяются MockK (имитация зависимостей), Testcontainers (интеграционные тесты с реальными инфраструктурными компонентами), WireMock (имитация HTTP API) и Spring Boot Test (тестирование компонентов Spring и их взаимодействия). Дополнительные библиотеки подключаются там, где необходимы; см. [решение 0046](../decisions/0046-backend-testing-stack.md).

Для отдельного приложения Android в плане-максимуме (решение [0141](../decisions/0141-android-client-scope.md)) выбран Jetpack Compose. Для общего мобильного кода выбран Kotlin Multiplatform ([0163](../../docs/decisions/0163-kotlin-multiplatform.md)). Выбор JDK 25 LTS относится к серверу. Требования к инструментам сборки Android определяются отдельно.
