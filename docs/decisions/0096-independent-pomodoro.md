# 0096 — Pomodoro — независимые фокус-сессии

**Статус:** Принято

**Тип:** Продукт / Предметная модель

## Контекст

Уточняет [0073](0073-pomodoro-focus-sessions.md).

## Решение

Pomodoro не связывается с конкретными задачами. История и аналитика фокус-сессий сохраняются на уровне пользователя; состояния задач не воздействуют на фокус-сессии.

## Обоснование

Владелец указал, что ему не требуется привязка Pomodoro к задачам.

## Последствия

Из модели и интерфейса исключается привязка к задаче и статистика времени по конкретным задачам. Остальные возможности Pomodoro и открытые вопросы геймификации и синхронизации сохраняются.

## Затронутые документы

- [docs/technical/data-model.md](../../docs/technical/data-model.md)
- [docs/product/vision.md](../../docs/product/vision.md)
- [docs/product/roadmap.md](../../docs/product/roadmap.md)
- [docs/technical/website/README.md](../../docs/technical/website/README.md)
- [docs/technical/architecture.md](../../docs/technical/architecture.md)
- [docs/decisions/README.md](README.md)
- [0073-pomodoro-focus-sessions.md](0073-pomodoro-focus-sessions.md)
