# 0051 — Интеграции — импорт в MVP и расширение обмена после MVP

**Статус:** Принято

**Тип:** Продукт / Планирование

## Контекст

В ходе уточнения границ MVP владелец пересмотрел объём внешних интеграций ([0003](0003-mvp-integrations.md)).

## Решение

- MVP: интеграции Todoist и Google Calendar с импортом задач, календарей и мероприятий.
- План-максимум: экспорт собственных задач и мероприятий во внешние инструменты и автоматическая двусторонняя синхронизация.
- Интеграция Obsidian — план-максимум.

## Обоснование

Владелец определил импорт как достаточный объём интеграций MVP.

## Последствия

Проектирование импорта, редактирования импортированных объектов и обновлений выполняется отдельно; механизмы экспорта и двусторонней синхронизации проектируются для плана-максимума. Границы и реализация Knowledge Profiles не утверждены.

## Затронутые документы

- [product/vision.md](../product/vision.md)
- [technical/integrations.md](../technical/integrations.md)
- [technical/architecture.md](../technical/architecture.md)
- [product/roadmap.md](../product/roadmap.md)
- [technical/website/README.md](../technical/website/README.md)
- [technical/data-flows.md](../technical/data-flows.md)
- [technical/security.md](../technical/security.md)
- [product/open-questions.md](../product/open-questions.md)
- [Реестр решений](README.md)
