# 0145 — Коммерческий продукт, закрытое тестирование и каналы распространения

**Статус:** Принято

**Тип:** Продукт / Планирование

## Контекст

[0010](0010-private-deployment.md) и [0141](0141-android-client-scope.md) исключали магазины. [0144](0144-separate-hosted-instance.md) разделило личный и пользовательский экземпляры.

## Решение

Проектировать ORBITA как коммерческий продукт. Предусмотреть пользовательский сайт на публичном домене и возможность будущей публикации в Google Play и App Store. Снять прежние ограничения на публичный сервис и магазины. На этапе закрытого тестирования регистрировать только приглашённых пользователей. Сохранить отдельный полноценный Home Lab владельца.

## Обоснование

Владелец планирует предоставить сервис другим людям и контролировать состав участников тестирования.

## Последствия

Публичная доступность сайта не открывает доступ к личным данным. Механизм приглашения, модель оплаты, сроки выхода и условия регистрации после теста открыты. Возможность публикации в App Store не добавляет iOS в план-максимум.

## Затронутые документы

- [README.md](../../README.md)
- [docs/product/vision.md](../../docs/product/vision.md)
- [docs/technical/deployment.md](../../docs/technical/deployment.md)
- [docs/technical/security.md](../../docs/technical/security.md)
- [docs/technical/website/README.md](../../docs/technical/website/README.md)
- [docs/technical/android.md](../../docs/technical/android.md)
- [docs/decisions/README.md](../../docs/decisions/README.md)
- [docs/product/open-questions.md](../../docs/product/open-questions.md)
