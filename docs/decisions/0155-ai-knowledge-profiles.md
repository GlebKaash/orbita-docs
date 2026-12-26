# 0155 — Необязательные AI Knowledge Profiles и карты содержания

**Статус:** Принято

**Тип:** Продукт / Интерфейс

## Контекст

Уточнение [0054](0054-knowledge-profiles-scope.md) о настройке работы ИИ с хранилищем.

## Решение

Использовать название AI Knowledge Profile. Профиль и карта содержания необязательны. Правила могут ссылаться на карту и определять её использование. Поддержать инструкции в ORBITA и из хранилища, свободное переключение профилей и явное сохранение правок без дополнительного подтверждения.

## Обоснование

Пользователь может начать поиск сразу и при желании использовать уже подготовленные правила навигации.

## Последствия

Проверять полномочия до передачи данных внешнему провайдеру и предупреждать пользователя. Состав полей, модель данных и детали интерфейса уточняются отдельно.

## Затронутые документы

- [docs/product/roadmap.md](../../docs/product/roadmap.md)
- [docs/product/vision.md](../../docs/product/vision.md)
- [docs/technical/integrations.md](../../docs/technical/integrations.md)
- [docs/technical/ai.md](../../docs/technical/ai.md)
- [docs/technical/security.md](../../docs/technical/security.md)
- [docs/technical/website/pages/knowledge.md](../../docs/technical/website/pages/knowledge.md)
- [docs/decisions/README.md](../../docs/decisions/README.md)
- [docs/product/open-questions.md](../../docs/product/open-questions.md)
