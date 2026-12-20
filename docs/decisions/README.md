# Реестр решений

> Статус: черновик на основе концепции v0.3. Описанное не является подтверждением реализации. Предложения и открытые вопросы не считаются утверждёнными требованиями.

Здесь фиксируются принятые решения и история согласованных изменений документации. Ниже — актуальное состояние концепции с учётом принятых решений; колонка «Текущее решение» сохраняет предварительный статус отдельных пунктов. Это не перечень реализованных функций.

| Область | Текущее решение |
|---|---|
| Название | **ORBITA**, латиницей |
| Roadmap | 14 этапов: 10 до MVP, затем отдельный этап перехода к микросервисам и расширение функциональности; две контрольные точки без календарных сроков; сквозные процессы разработки, отдельная финализация frontend ([0069](0069-roadmap-monolith-mobile.md), [0001](0001-roadmap-without-timeframes.md)) |
| Собственные задачи | Три основных состояния: создана, в работе, завершена ([0075](0075-task-in-work-terminology.md)); отдельные признаки просрочки, настраиваемый старт работы, пять приоритетов, повторения, связь с целью/этапом ([0014](0014-task-lifecycle.md), [0013](0013-product-domain-refinement.md)) |
| Быстрое создание задач | MVP — распознавание дат и времени в тексте для планирования; план-максимум — голосовой ввод через Speech-to-Text и LLM, предварительное редактирование и подтверждение ([0071](0071-natural-language-task-capture.md)) |
| Собственные цели | Три статуса, обязательные этапы и критерии, опциональная аттестация, равный вес каждой единицы работы, архивирование только при наличии задач и 100% выполнении, визуальные чекбоксы критериев, возврат с новой задачей ([0016](0016-goal-completion-constraints.md), [0015](0015-goal-lifecycle-and-progress.md)) |
| Файловые вложения | В описании собственных задач и целей в MVP ([0042](0042-task-goal-file-attachments.md)); Works управляет метаданными в PostgreSQL, доступом и содержимым в S3-совместимом хранилище ([0043](0043-s3-attachment-storage.md)); React Dropzone, Drag & Drop, выбор и вставка файлов, собственная HTTP-загрузка ([0072](0072-attachment-upload-ui.md)) |
| Удаление и отмена | Два смысла удаления задачи; общая очередь задач и целей на пользователя: 30 секунд, максимум три, FIFO; задачи удаляемой цели сохраняются без связей ([0017](0017-deletion-and-undo.md)) |
| Ценности | Исключены из концепции ([0005](0005-task-goal-model.md)) |
| Привычки | Входят в MVP; отдельная страница в Sidebar ([0067](0067-expanded-mvp-scope.md), [0074](0074-navigation-and-interface-layout.md)); предметные детали проектируются |
| Ретроспективы | Недельная по задачам и месячная по целям; один окончательный отчёт на вид и период, без повторной генерации ([0018](0018-final-retrospectives.md), [0013](0013-product-domain-refinement.md)); отдельный анализ цели и исторический контекст — MVP ([0067](0067-expanded-mvp-scope.md)) |
| Todoist | Обязательная интеграция MVP: импорт задач; экспорт собственных задач и двусторонняя синхронизация — план-максимум ([0051](0051-integration-scope.md), пересматривает [0003](0003-mvp-integrations.md)) |
| Google Calendar | Обязательная интеграция MVP: импорт календарей и мероприятий; экспорт собственных мероприятий и двусторонняя синхронизация — план-максимум ([0051](0051-integration-scope.md)) |
| Obsidian | Интеграция в плане-максимуме ([0051](0051-integration-scope.md)) |
| Knowledge Profiles | План-максимум ([0054](0054-knowledge-profiles-scope.md)) |
| MCP | Опциональное направление плана-максимума без обязательства реализации ([0053](0053-post-mvp-features.md), [0022](0022-mcp-deferred.md)) |
| Встроенная LLM | BYOK, AI-powered features, расширяемый механизм сценариев; backend вычисляет метрики, LLM интерпретирует ([0004](0004-ai-powered-features.md)); Spring AI ([0041](0041-spring-ai-integration.md)) |
| AI-чат | Опциональное направление плана-максимума ([0053](0053-post-mvp-features.md)) |
| Орбита | Dashboard, список и Kanban в MVP; единая система профилей Kanban, удаляемый стартовый профиль со статусами, настраиваемые переходы состояний ([0077](0077-unified-kanban-profiles.md)); ручная очистка выполненных карточек; «Моё пространство» с виджетами в плане-максимуме ([0076](0076-orbita-workspace-specification.md)) |
| Календарь | Собственные мероприятия и задачи по запланированным датам в Works; импорт внешних мероприятий через Integrations ([0052](0052-calendar-events.md)); задача относится к нулю или одному мероприятию, связь не меняет дату планирования ([0055](0055-calendar-task-cardinality.md)) |
| Pomodoro | MVP: отдельная страница с входом через угловое меню, глобально доступный таймер и дополнительные оконные режимы, настройки интервалов и звука, опциональная связь с задачей, история в Works/PostgreSQL, статистика Analytics и AI ([0073](0073-pomodoro-focus-sessions.md)); синхронизация и игровые механики проектируются отдельно |
| Геймификация | XP пользователя, достижения, серии и заморозка; без персонажа, уровней и визуального роста ([0013](0013-product-domain-refinement.md), пересматривает [0006](0006-character-achievements.md)) |
| Система «орбит» | Концепция не утверждена |
| Архитектура | MVP — модульный монолит на Gradle Multi-Project ([0058](0058-gradle-multi-project-monolith.md)); план-максимум — семь микросервисов Identity, Works, Integrations, Gamification, Analytics, AI, Notification ([0057](0057-monolith-mvp-microservices-max.md), [0023](0023-service-decomposition.md)) |
| Моделирование бизнес-логики модулей MVP и будущих микросервисов ([0060](0060-monolith-domain-modeling.md)) | DDD: Works, Gamification, Identity; функциональное моделирование: Analytics; Transaction Script: AI, Integrations, Notification и Identity (совместно с доменной моделью в Notification и Identity) ([0029](0029-domain-modeling-approaches.md)) |
| Внутренняя архитектура MVP | Hexagonal Architecture (Ports and Adapters) и Package by Feature в семи предметных модулях с детализацией по необходимости ([0059](0059-hexagonal-monolith.md), [0061](0061-monolith-package-by-feature.md)) |
| Внутренняя архитектура микросервисов плана-максимума | Hexagonal Architecture (Ports and Adapters) и Package by Feature во всех семи микросервисах ([0030](0030-hexagonal-architecture.md), [0031](0031-package-by-feature.md)) |
| Репозитории | Monorepo для монолитного backend MVP, семи будущих сервисов, frontend и инфраструктурных конфигураций; отдельный репозиторий документации ([0032](0032-source-monorepo.md)) |
| Навигация и интерфейсы | MVP — семь страниц Sidebar, отдельная страница Pomodoro и интерфейс аутентификации, меню аккаунта с попапами аккаунта и настроек, угловое меню с созданием задачи, Pomodoro и уведомлениями; план-максимум — база знаний и Bottom Sheet голосового ввода ([0074](0074-navigation-and-interface-layout.md)) |
| Frontend | React + TypeScript, Vite, SPA, Package by Feature ([0040](0040-frontend-stack-and-spa.md)); начальный набор иконок Lucide ([0076](0076-orbita-workspace-specification.md)) |
| Базовый стек backend | Kotlin/JVM, Spring Boot, Gradle Kotlin DSL ([0033](0033-backend-core-stack.md)); JDK 25 LTS, Gradle Version Catalog и BOM, актуальные стабильные совместимые версии ([0050](0050-jdk-and-dependency-management.md)) |
| Веб-обработка и конкурентность | Spring MVC + Virtual Threads; Kotlin Coroutines применяются выборочно ([0034](0034-backend-concurrency-model.md)) |
| Хранение данных | PostgreSQL; MVP — одна БД, отдельные схемы и владение таблицами модулей ([0063](0063-monolith-database-schemas.md)); план-максимум — один экземпляр и отдельная БД на микросервис (Database per Service) ([0026](0026-database-per-service.md)); Spring Data JPA + Hibernate для доступа к данным ([0035](0035-persistence-jpa-hibernate.md)); Liquibase для миграций ([0036](0036-liquibase-migrations.md)) |
| Тестирование backend | JUnit Jupiter как основной фреймворк, MockK, Testcontainers, WireMock и Spring Boot Test по назначению ([0046](0046-backend-testing-stack.md)) |
| Контракты REST API | OpenAPI, Code-first, springdoc-openapi, автоматическая генерация в CI/CD ([0045](0045-openapi-code-first.md)) |
| Взаимодействие модулей MVP | Прямые вызовы через публичные интерфейсы и Spring Application Events, асинхронность выборочно ([0062](0062-monolith-module-communication.md)) |
| Межсервисное взаимодействие (план-максимум) | Синхронно REST (HTTP), асинхронно RabbitMQ с Topic Exchange; RestClient + Spring HTTP Service Clients для исходящих REST-запросов ([0037](0037-rest-http-service-clients.md)); Transactional Outbox и идемпотентная обработка событий, детали контрактов и доставки проектируются ([0024](0024-interservice-communication.md), [0027](0027-transactional-outbox.md), [0028](0028-rabbitmq-topic-exchange.md)) |
| Планирование фоновых операций | Spring Scheduler (`@Scheduled`) для периодических проверок; прикладная логика определяет подлежащие выполнению операции по предметным данным ([0065](0065-mvp-spring-scheduler.md), [0044](0044-spring-scheduler.md)) |
| Уведомления | Внутренние и браузерные push-уведомления через Notification ([0023](0023-service-decomposition.md)) |
| Инфраструктура развёртывания | Docker, Docker Compose, Nginx, контейнер монолитного backend и инфраструктура в MVP, отдельные контейнеры микросервисов в плане-максимуме ([0047](0047-docker-compose-nginx.md)) |
| CI/CD | GitHub Actions и GHCR в пределах бесплатного использования, первоначально ручной запуск развёртывания ([0048](0048-github-actions-ghcr.md)) |
| Наблюдаемость | Spring Boot Actuator, Micrometer, OpenTelemetry, Prometheus, Grafana, Grafana Tempo, SLF4J + Logback; полный стек в MVP и плане-максимуме, дополнительные метрики по необходимости ([0066](0066-mvp-observability-stack.md)) |
| Размещение | Self-hosted для личного использования: личный домен или локальная сеть, в том числе VPN; без публичного сервиса ([0010](0010-private-deployment.md)) |
| Аутентификация и авторизация | MVP: Identity на Spring Security, JWT Access Token, Refresh Token и PasswordEncoder ([0064](0064-monolith-spring-security-jwt.md)); план-максимум: Spring Authorization Server, OAuth 2.0 и OpenID Connect ([0039](0039-oauth2-oidc-jwt.md)); OAuth 2.0 внешних интеграций независим от внутреннего механизма |
| Многопользовательский режим | Изолированные учётные записи, без совместных задач или статистики других пользователей |
| Мобильный веб | Полноценная мобильная адаптация и функциональная равноценность в MVP ([0068](0068-responsive-web-mvp.md)); публикация в App Store и Google Play исключена ([0010](0010-private-deployment.md)) |
| StreamShelf | Не входит в текущий обязательный объём |

Технические решения исходной концепции являются предварительными, если не указано обратное.

## Как фиксировать новые решения

При каждом согласованном наборе изменений создаётся отдельный файл `NNNN-short-topic.md` с очередным свободным четырёхзначным номером и обновляется индекс ниже. Одна запись и один тематический коммит — одна завершённая согласованная тема или набор связанных редакторских правок. Запись описывает утверждённый итог и его обоснование; перебранные варианты обсуждения не фиксируются как решения. Запись включается в тот же набор изменений, что и сами документы. Старые записи сохраняются; при пересмотре решения новая запись ссылается на прежнюю.

Шаблон: [template.md](template.md). Статус «Принято» означает, что владелец согласовал конкретное изменение, а не что функция уже реализована. Непринятые предложения обсуждаются отдельно (см. [CONTRIBUTING.md](../../CONTRIBUTING.md)). Обязательные инструкции для LLM: [AGENTS.md](../../AGENTS.md).

## История

| № | Запись | Тип | Статус |
|---|---|---|---|
| 0001 | [Roadmap без сроков разработки](0001-roadmap-without-timeframes.md) | Планирование | Принято |
| 0002 | [Обязательное ведение истории изменений](0002-documentation-decision-history.md) | Процесс | Принято |
| 0003 | [Внешние интеграции в MVP](0003-mvp-integrations.md) | Продукт | Принято |
| 0004 | [AI-powered features, BYOK и расширяемые сценарии](0004-ai-powered-features.md) | Продукт / Архитектура | Принято |
| 0005 | [Модель задач, целей и этапов](0005-task-goal-model.md) | Продукт | Принято |
| 0006 | [Достижения и развитие персонажа](0006-character-achievements.md) | Продукт | Принято |
| 0007 | [Виды и страница ретроспектив](0007-retrospective-types.md) | Продукт | Принято |
| 0008 | [Пользовательская настройка Dashboard](0008-customizable-dashboard.md) | Продукт | Принято |
| 0009 | [Разделение открытых вопросов и принятых решений](0009-open-questions-cleanup.md) | Редакционное изменение / Процесс | Принято |
| 0010 | [Частное развёртывание ORBITA](0010-private-deployment.md) | Продукт / Архитектура | Принято |
| 0011 | [Вопросы проектирования REST API и OpenAPI](0011-api-contract-questions.md) | Планирование / Редакционное изменение | Принято |
| 0012 | [Микросервисная архитектура и вопросы межсервисного взаимодействия](0012-microservices.md) | Архитектура / Планирование | Принято |
| 0013 | [Уточнение предметной модели и продуктовых функций](0013-product-domain-refinement.md) | Продукт | Принято |
| 0014 | [Жизненный цикл задач и просроченность](0014-task-lifecycle.md) | Продукт | Принято |
| 0015 | [Жизненный цикл цели, прогресс и этапы](0015-goal-lifecycle-and-progress.md) | Продукт | Принято |
| 0016 | [Ограничения завершения цели и критерии](0016-goal-completion-constraints.md) | Продукт | Принято |
| 0017 | [Удаление задач и целей и отмена удаления](0017-deletion-and-undo.md) | Продукт | Принято |
| 0018 | [Окончательность ретроспектив](0018-final-retrospectives.md) | Продукт | Принято |
| 0019 | [Отложенные вопросы расчёта серий и XP](0019-gamification-open-questions.md) | Планирование / Редакционное изменение | Принято |
| 0020 | [Отложенный вопрос выполнения задачи после дедлайна](0020-deadline-completion-question.md) | Планирование / Редакционное изменение | Принято |
| 0021 | [Отложенный вопрос правил тематических коммитов](0021-documentation-commit-question.md) | Планирование / Редакционное изменение | Принято |
| 0022 | [Отложенный MCP-интерфейс и границы MVP](0022-mcp-deferred.md) | Продукт / Планирование | Принято |
| 0023 | [Архитектура — декомпозиция микросервисов и их ответственность](0023-service-decomposition.md) | Архитектура / Продукт | Принято |
| 0024 | [Архитектура — REST и RabbitMQ для межсервисного взаимодействия](0024-interservice-communication.md) | Архитектура | Принято |
| 0025 | [Документация — правила тематических коммитов и фиксации решений](0025-documentation-decisions-policy.md) | Процесс / Редакционное изменение | Принято |
| 0026 | [Архитектура — PostgreSQL и Database per Service](0026-database-per-service.md) | Архитектура | Принято |
| 0027 | [Архитектура — Transactional Outbox и идемпотентная обработка событий](0027-transactional-outbox.md) | Архитектура | Принято |
| 0028 | [Архитектура — маршрутизация событий RabbitMQ через Topic Exchange](0028-rabbitmq-topic-exchange.md) | Архитектура | Принято |
| 0029 | [Архитектура — подходы к моделированию бизнес-логики микросервисов](0029-domain-modeling-approaches.md) | Архитектура | Принято |
| 0030 | [Архитектура — Hexagonal Architecture во всех микросервисах](0030-hexagonal-architecture.md) | Архитектура | Принято |
| 0031 | [Архитектура — организация кода по функциональным областям](0031-package-by-feature.md) | Архитектура | Принято |
| 0032 | [Архитектура — Monorepo для исходного кода ORBITA](0032-source-monorepo.md) | Архитектура | Принято |
| 0033 | [Технологический стек — Kotlin/JVM, Spring Boot и Gradle Kotlin DSL](0033-backend-core-stack.md) | Архитектура | Принято |
| 0034 | [Технологический стек — Spring MVC, Virtual Threads и Kotlin Coroutines](0034-backend-concurrency-model.md) | Архитектура | Принято |
| 0035 | [Технологический стек — Spring Data JPA и Hibernate](0035-persistence-jpa-hibernate.md) | Архитектура | Принято |
| 0036 | [Технологический стек — миграции через Liquibase](0036-liquibase-migrations.md) | Архитектура | Принято |
| 0037 | [Технологический стек — RestClient и Spring HTTP Service Clients](0037-rest-http-service-clients.md) | Архитектура | Принято |
| 0038 | [Технологический стек — собственный Identity на Spring Security](0038-identity-spring-security.md) | Архитектура | Принято |
| 0039 | [Архитектура — аутентификация и авторизация через OAuth 2.0, OIDC и JWT](0039-oauth2-oidc-jwt.md) | Архитектура | Принято |
| 0040 | [Технологический стек — frontend на React, TypeScript и Vite (SPA)](0040-frontend-stack-and-spa.md) | Архитектура | Принято |
| 0041 | [Технологический стек — Spring AI для интеграции с LLM](0041-spring-ai-integration.md) | Архитектура | Принято |
| 0042 | [Предметная модель — файловые вложения задач и целей](0042-task-goal-file-attachments.md) | Продукт | Принято |
| 0043 | [Архитектура — S3, PostgreSQL и управление вложениями в Works](0043-s3-attachment-storage.md) | Архитектура | Принято |
| 0044 | [Технологический стек — Spring Scheduler и PostgreSQL для фоновых операций](0044-spring-scheduler.md) | Архитектура | Принято |
| 0045 | [Архитектура — REST API и OpenAPI по Code-first](0045-openapi-code-first.md) | Архитектура | Принято |
| 0046 | [Технологический стек — тестирование backend](0046-backend-testing-stack.md) | Архитектура | Принято |
| 0047 | [Инфраструктура — Docker, Docker Compose и Nginx](0047-docker-compose-nginx.md) | Архитектура | Принято |
| 0048 | [Инфраструктура — CI/CD с GitHub Actions и GHCR](0048-github-actions-ghcr.md) | Архитектура | Принято |
| 0049 | [Технологический стек — наблюдаемость](0049-observability-stack.md) | Архитектура | Принято |
| 0050 | [Технологический стек — JDK 25 LTS и управление зависимостями](0050-jdk-and-dependency-management.md) | Архитектура | Принято |
| 0051 | [Интеграции — импорт в MVP и расширение обмена после MVP](0051-integration-scope.md) | Продукт / Планирование | Принято |
| 0052 | [Календарь — собственные мероприятия и связь с задачами](0052-calendar-events.md) | Продукт / Планирование | Принято |
| 0053 | [План-максимум — аналитика, AI и привычки](0053-post-mvp-features.md) | Продукт / Планирование | Принято |
| 0054 | [Интеграции — Knowledge Profiles в плане-максимуме](0054-knowledge-profiles-scope.md) | Продукт / Планирование | Принято |
| 0055 | [Календарь — кардинальность связи задачи с мероприятием](0055-calendar-task-cardinality.md) | Продукт / Планирование | Принято |
| 0056 | [Roadmap — последовательность разработки и контрольные точки](0056-roadmap-milestones.md) | Планирование | Принято |
| 0057 | [Архитектура — монолитный MVP и микросервисы в плане-максимуме](0057-monolith-mvp-microservices-max.md) | Архитектура / Планирование | Принято |
| 0058 | [Архитектура MVP — модульный монолит на Gradle Multi-Project](0058-gradle-multi-project-monolith.md) | Архитектура | Принято |
| 0059 | [Архитектура MVP — Hexagonal Architecture в модулях монолита](0059-hexagonal-monolith.md) | Архитектура | Принято |
| 0060 | [Архитектура MVP — моделирование бизнес-логики](0060-monolith-domain-modeling.md) | Архитектура | Принято |
| 0061 | [Архитектура MVP — Package by Feature](0061-monolith-package-by-feature.md) | Архитектура | Принято |
| 0062 | [Архитектура MVP — прямые вызовы и Spring Application Events](0062-monolith-module-communication.md) | Архитектура | Принято |
| 0063 | [Архитектура MVP — PostgreSQL с отдельными схемами модулей](0063-monolith-database-schemas.md) | Архитектура | Принято |
| 0064 | [Безопасность MVP — Spring Security и JWT](0064-monolith-spring-security-jwt.md) | Архитектура | Принято |
| 0065 | [Архитектура MVP — периодические фоновые операции через Spring Scheduler](0065-mvp-spring-scheduler.md) | Архитектура | Принято |
| 0066 | [Наблюдаемость MVP — полный стек метрик, логирования и трассировки](0066-mvp-observability-stack.md) | Архитектура | Принято |
| 0067 | [Границы MVP — привычки и расширенные AI-ретроспективы](0067-expanded-mvp-scope.md) | Продукт / Планирование | Принято |
| 0068 | [Frontend MVP — полноценная мобильная адаптация](0068-responsive-web-mvp.md) | Продукт / Интерфейс | Принято |
| 0069 | [Roadmap — монолитный MVP, финализация frontend и переход к микросервисам](0069-roadmap-monolith-mobile.md) | Планирование | Принято |
| 0070 | [Pomodoro — открытые вопросы геймификации и синхронизации](0070-pomodoro-gamification-questions.md) | Редакционное изменение | Принято |
| 0071 | [Создание задач — естественные даты и голосовой ввод](0071-natural-language-task-capture.md) | Продукт / Архитектура | Принято |
| 0072 | [Файловые вложения MVP — Drag & Drop и React Dropzone](0072-attachment-upload-ui.md) | Продукт / Архитектура | Принято |
| 0073 | [Pomodoro MVP — фокус-сессии, таймер и аналитика](0073-pomodoro-focus-sessions.md) | Продукт / Архитектура | Принято |
| 0074 | [Веб-интерфейс — навигация, аккаунт, угловое меню и форматы экранов](0074-navigation-and-interface-layout.md) | Продукт / Интерфейс | Принято |
| 0075 | [Предметная модель — состояние задачи «В работе» и финальная сверка сущностей](0075-task-in-work-terminology.md) | Продукт / Редакционное изменение | Принято |
| 0076 | [Орбита — спецификация Dashboard, списка и Kanban](0076-orbita-workspace-specification.md) | Продукт / Интерфейс | Принято |
| 0077 | [Kanban — единая система профилей и действия столбцов](0077-unified-kanban-profiles.md) | Продукт / Интерфейс | Принято |
| 0078 | [Kanban — отображение действий столбцов только в настройках](0078-kanban-column-action-visibility.md) | Продукт / Интерфейс | Принято |
