# 0090 — Цели — создание, SMART, этапы и просмотр

**Статус:** Принято

**Тип:** Продукт / Интерфейс

## Контекст

Пересмотр структуры цели в ходе проектирования интерфейса; уточняет [0013](0013-product-domain-refinement.md), [0015](0015-goal-lifecycle-and-progress.md), [0016](0016-goal-completion-constraints.md).

## Решение

Обязательные название, описание и пять полей SMART; опциональные даты начала/окончания, этапы, аттестация и задачи. Отдельные чекбоксы критериев отменяются. Этапы упорядочены, автоматически завершаются при наличии задач и выполнении всех; без задач не завершаются. Единая панель незавершённых задач без цели с Drag & Drop и множественным выбором. При создании и просмотре применяются требования [спецификации целей](../technical/website/pages/goals.md). Пять состояний цели: создана, в работе, отложена, достигнута, отменена; начальное — создана. Цветной приоритет и даты присутствуют в карточке и просмотре. Повторно отображаемые задачи считаются один раз.

## Обоснование

Владелец определил структуру цели, способ привязки задач и общие правила визуального представления.

## Последствия

Страница целей, переходы состояний, точный интерфейс редактирования и правила массовой привязки к этапам остаются предметом обсуждения.

## Затронутые документы

- [docs/technical/data-model.md](../../docs/technical/data-model.md)
- [docs/technical/website/README.md](../../docs/technical/website/README.md)
- [docs/technical/website/pages/tasks.md](../../docs/technical/website/pages/tasks.md)
- [docs/technical/website/pages/orbita.md](../../docs/technical/website/pages/orbita.md)
- [docs/product/vision.md](../../docs/product/vision.md)
- [docs/product/roadmap.md](../../docs/product/roadmap.md)
- [docs/product/open-questions.md](../../docs/product/open-questions.md)
- [docs/technical/website/pages/goals.md](../../docs/technical/website/pages/goals.md)
