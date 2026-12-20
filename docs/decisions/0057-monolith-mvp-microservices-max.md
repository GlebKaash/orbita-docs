# 0057 — Архитектура — монолитный MVP и микросервисы в плане-максимуме

**Статус:** Принято

**Тип:** Архитектура / Планирование

## Контекст

После уточнения плана проекта владелец определил монолитный backend как архитектуру MVP и перенёс микросервисную архитектуру в план-максимум.

## Решение

- MVP — одно развёртываемое монолитное backend-приложение Spring Boot.
- План-максимум — ранее согласованные семь микросервисов ([0023](0023-service-decomposition.md)), REST и RabbitMQ, Database per Service, Topic Exchange, Transactional Outbox, независимые контейнеры и ранее утверждённые подходы к внутренней архитектуре сервисов.
- Сохранить функциональность MVP, общий технологический стек, frontend, Docker Compose, Nginx и Monorepo. Конкретную внутреннюю структуру монолита, хранение данных и механизм взаимодействия компонентов определить отдельно.
- Уточнить границы этапов в Roadmap; порядок выделения сервисов после MVP проектируется отдельно.

## Обоснование

Явное решение владельца. Ранее утверждённая микросервисная декомпозиция сохраняется как целевая архитектура плана-максимума.

## Последствия

Решение пересматривает [0012](0012-microservices.md) в части MVP и уточняет область применения решений [0023](0023-service-decomposition.md), [0024](0024-interservice-communication.md), [0026](0026-database-per-service.md), [0027](0027-transactional-outbox.md), [0028](0028-rabbitmq-topic-exchange.md), [0029](0029-domain-modeling-approaches.md), [0030](0030-hexagonal-architecture.md), [0031](0031-package-by-feature.md), [0032](0032-source-monorepo.md), [0044](0044-spring-scheduler.md), [0047](0047-docker-compose-nginx.md), [0056](0056-roadmap-milestones.md). Выбор внутренней архитектуры монолита и конкретного механизма отложенных операций остаётся открытым.

## Затронутые документы

- [docs/technical/architecture.md](../technical/architecture.md)
- [docs/technical/tech-stack.md](../technical/tech-stack.md)
- [docs/technical/deployment.md](../technical/deployment.md)
- [docs/technical/security.md](../technical/security.md)
- [docs/technical/data-model.md](../technical/data-model.md)
- [docs/technical/ai.md](../technical/ai.md)
- [docs/technical/data-flows.md](../technical/data-flows.md)
- [docs/product/roadmap.md](../product/roadmap.md)
- [docs/product/vision.md](../product/vision.md)
- [README.md](../../README.md)
- [docs/product/open-questions.md](../product/open-questions.md)
- [docs/decisions/README.md](../decisions/README.md)
- [docs/technical/website/README.md](../technical/website/README.md)
