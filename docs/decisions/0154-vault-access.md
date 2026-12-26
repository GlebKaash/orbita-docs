# 0154 — Чтение Obsidian Vault через S3

**Статус:** Принято

**Тип:** Продукт / Архитектура

## Контекст

[0051](0051-integration-scope.md) относит Obsidian к плану-максимуму. Пользователь уже может синхронизировать своё хранилище.

## Решение

Подключать доступную копию хранилища только для чтения. Первым прототипом проверить S3-совместимый источник. Пользователь отвечает за синхронизацию, доступность и читаемость файлов.

## Обоснование

Пользователь сохраняет свой способ работы с оригиналами и синхронизации устройств.

## Последствия

Другие способы подключения и внешние источники требуют отдельного выбора. Объём индексации не определён.

## Затронутые документы

- [docs/technical/integrations.md](../../docs/technical/integrations.md)
- [docs/technical/architecture.md](../../docs/technical/architecture.md)
- [docs/technical/data-flows.md](../../docs/technical/data-flows.md)
- [docs/technical/website/pages/knowledge.md](../../docs/technical/website/pages/knowledge.md)
- [docs/product/open-questions.md](../../docs/product/open-questions.md)
- [docs/decisions/README.md](../../docs/decisions/README.md)
