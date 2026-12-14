# 0003 — Внешние интеграции в MVP

**Статус:** Принято
**Тип:** Продукт

## Контекст

Исходная концепция v0.3 ограничивала Todoist и Google Calendar чтением, а второй адаптер относила к резервным работам. Владелец пересмотрел объём MVP и направления обмена.

## Решение

- Todoist обязателен в MVP: импорт и экспорт задач.
- Google Calendar обязателен в MVP: импорт календарей и мероприятий, экспорт мероприятий.
- Экспорт календарей и включение Obsidian в MVP остаются открытыми вопросами.

## Обоснование

Владелец явно утвердил обе интеграции и операции обмена. Дополнительное обоснование выбора не указано.

## Последствия

Отменяется прежнее ограничение только чтением для Todoist и Google Calendar. Необходимо проектировать права на запись и модель обмена. Автоматическая двусторонняя синхронизация, редактирование, удаление, конфликты и дедупликация не считаются утверждёнными механизмами.

## Затронутые документы

- [Vision](../product/vision.md)
- [Roadmap](../product/roadmap.md)
- [Open questions](../product/open-questions.md)
- [Integrations](../technical/integrations.md)
- [Architecture](../technical/architecture.md)
- [Data flows](../technical/data-flows.md)
- [Data model](../technical/data-model.md)
- [Security](../technical/security.md)
- [Website](../technical/website/README.md)
- [Реестр](README.md)
