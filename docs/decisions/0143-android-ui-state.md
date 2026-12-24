# 0143 — Интерфейс и управление состоянием Android

**Статус:** Принято

**Тип:** Архитектура / Интерфейс

## Контекст

[0141](0141-android-client-scope.md) оставляло стек открытым.

## Решение

Принять Jetpack Compose, MVVM с однонаправленным потоком данных, Package by Feature, Coroutines, Flow и StateFlow. Проектировать Android и веб совместно.

## Обоснование

Согласованный дизайн и переиспользование клиентских сценариев в разных точках входа.

## Последствия

Выбор межплатформенной части, хранения, сетевого клиента и структуры сборки остаётся открытым.

## Затронутые документы

- [decisions/README.md](../decisions/README.md)
- [technical/tech-stack.md](../technical/tech-stack.md)
- [technical/system-design.md](../technical/system-design.md)
- [product/roadmap.md](../product/roadmap.md)
- [product/open-questions.md](../product/open-questions.md)
- [technical/android.md](../technical/android.md)
