# 0163 — Kotlin Multiplatform для мобильного клиента

**Статус:** Принято

**Тип:** Технологический стек

## Контекст

В [0141](0141-android-client-scope.md) определено место Android в плане разработки, в [0143](0143-android-ui-state.md) выбраны Jetpack Compose и организация состояния.

## Решение

Использовать Kotlin Multiplatform (KMP) для общего мобильного кода. Выбор Jetpack Compose для Android сохраняется.

## Обоснование

Общую логику можно будет переиспользовать при добавлении второй мобильной платформы.

## Последствия

Состав общего кода и подход к совместному использованию интерфейса обсуждаются отдельно. Выпуск iOS этим решением не назначается.

## Затронутые документы

- [docs/technical/android.md](../../docs/technical/android.md)
- [docs/technical/tech-stack.md](../../docs/technical/tech-stack.md)
- [docs/decisions/README.md](../../docs/decisions/README.md)
- [docs/product/open-questions.md](../../docs/product/open-questions.md)
