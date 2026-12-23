# 0133 — Возврат из формы и последовательный вывод текста

**Статус:** Принято

**Тип:** Интерфейс

## Контекст

Уточняет [0132](0132-task-goal-modal-modes.md).

## Решение

Сохранить оболочку при отмене редактирования из просмотра. Подложка действует как крестик. Подтверждение защищает черновик. Текст появляется во всех режимах.

## Обоснование

При смене режима пользователь хочет сохранить контекст и видеть единообразный вывод.

## Последствия

Повторный запуск анимации окна при смене режима исключён. Параметры демонстрации закреплены.

## Затронутые документы

- [technical/website/README.md](../technical/website/README.md)
- [technical/website/pages/tasks.md](../technical/website/pages/tasks.md)
- [technical/website/pages/goals.md](../technical/website/pages/goals.md)
- [technical/website/visual-effects.md](../technical/website/visual-effects.md)
- [decisions/README.md](README.md)
