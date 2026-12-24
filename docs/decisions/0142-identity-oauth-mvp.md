# 0142 — OAuth 2.0 и OpenID Connect с MVP

**Статус:** Принято

**Тип:** Архитектура

## Контекст

[0064](0064-monolith-spring-security-jwt.md) откладывало протоколы до выделения сервисов.

## Решение

Применять OAuth 2.0 и OpenID Connect в Identity с MVP. Сохранить Spring Security, поддержку Authorization Server, JWT и проверку полномочий. Изменить сроки из [0064](0064-monolith-spring-security-jwt.md) и [0039](0039-oauth2-oidc-jwt.md).

## Обоснование

Сохранить клиентские контракты при переходе к микросервисам.

## Последствия

Миграция потребует отдельной настройки доверия, маршрутизации и проверок для сервисов. Схема сессий клиентов проектируется отдельно.

## Затронутые документы

- [decisions/README.md](../decisions/README.md)
- [technical/security.md](../technical/security.md)
- [technical/tech-stack.md](../technical/tech-stack.md)
- [product/roadmap.md](../product/roadmap.md)
- [technical/architecture.md](../technical/architecture.md)
