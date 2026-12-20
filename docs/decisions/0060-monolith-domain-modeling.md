# 0060 — Архитектура MVP — моделирование бизнес-логики

**Статус:** Принято

**Тип:** Архитектура

## Контекст

Владелец согласовал сохранение распределения подходов, утверждённого для будущих микросервисов в [0029](0029-domain-modeling-approaches.md).

## Решение

- Works — DDD.
- Gamification — DDD.
- Identity — DDD + Transaction Script.
- Analytics — Functional Domain Modeling.
- AI — Transaction Script.
- Integrations — Transaction Script.
- Notification — Domain Model + Transaction Script.

Применять подходы прагматично в соответствии с фактической сложностью задач; уточнять детали при реализации.

## Обоснование

Переход к монолитной архитектуре не меняет предметных обязанностей отдельных областей. Владелец подтвердил сохранение подходов как исходного решения.

## Последствия

Тактические паттерны, агрегаты, инварианты и конкретные реализации уточняются в процессе разработки. Изменение согласованного подхода при необходимости фиксируется отдельно.

## Затронутые документы

- [technical/architecture.md](../technical/architecture.md)
- [technical/data-model.md](../technical/data-model.md)
- [product/open-questions.md](../product/open-questions.md)
- [Реестр решений](README.md)
