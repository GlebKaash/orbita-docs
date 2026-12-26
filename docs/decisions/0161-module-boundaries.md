# 0161 — Принципы модульности и границы сервисов

**Статус:** Принято

**Тип:** Архитектура

## Контекст

Изменился состав функций ORBITA. [0023](0023-service-decomposition.md), [0057](0057-monolith-mvp-microservices-max.md) и [0058](0058-gradle-multi-project-monolith.md) исходили из прежнего перечня областей.

## Решение

Сохранить модульный монолит Spring Boot на Gradle Multi-Project в MVP, Hexagonal Architecture и Package by Feature с детализацией по сложности. В плане-максимуме постепенно выделять микросервисы. Прежняя численность не фиксирует итоговое разбиение.

## Обоснование

У разделов интерфейса и развёртываемых компонентов разные границы. Добавление функции само по себе не требует нового процесса.

## Последствия

Правила владения данными сохраняются: в MVP отдельная схема на модуль ([0063](0063-monolith-database-schemas.md)), после выделения отдельная логическая БД на сервис. Число схем, БД и контейнеров зависит от разбиения.

## Затронутые документы

- [README.md](../../README.md)
- [docs/product/vision.md](../../docs/product/vision.md)
- [docs/technical/data-model.md](../../docs/technical/data-model.md)
- [docs/technical/deployment.md](../../docs/technical/deployment.md)
- [docs/technical/tech-stack.md](../../docs/technical/tech-stack.md)
- [docs/technical/ai.md](../../docs/technical/ai.md)
- [docs/technical/security.md](../../docs/technical/security.md)
- [docs/technical/architecture.md](../../docs/technical/architecture.md)
- [docs/product/roadmap.md](../../docs/product/roadmap.md)
- [docs/decisions/README.md](../../docs/decisions/README.md)
- [docs/product/open-questions.md](../../docs/product/open-questions.md)
