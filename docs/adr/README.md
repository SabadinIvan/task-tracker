# Журнал архитектурных решений (ADR)

Формат каждой записи: контекст, решение, рассмотренные альтернативы, последствия, когда пересмотреть. Все записи приняты 2026-12-04 по итогам архитектурной сессии. Общую картину см. в [ARCHITECTURE.md](../architecture/ARCHITECTURE.md).

| № | Решение |
|---|---|
| [0001](adr/0001-microservices-for-solo-developer.md) | Микросервисная архитектура при одном разработчике |
| [0002](adr/0002-service-split-identity-tracker-gateway.md) | Нарезка: identity + tracker + gateway |
| [0003](adr/0003-sync-rest-and-event-port.md) | Синхронный REST; события позже через outbox |
| [0004](adr/0004-single-postgres-database-per-service.md) | Один PostgreSQL, отдельная БД на сервис |
| [0005](adr/0005-multitenancy-shared-db-rls.md) | Многоарендность: общая БД, organization_id и RLS |
| [0006](adr/0006-own-authentication-standard-jwt.md) | Собственная аутентификация на стандартных JWT |
| [0007](adr/0007-permissions-and-relationship-model.md) | Модель прав: разрешения плюс связь с задачей |
| [0008](adr/0008-state-machine-and-transition-commands.md) | Конечный автомат статусов; переходы как команды |
| [0009](adr/0009-history-field-level-journal.md) | История: журнал изменений по полям |
| [0010](adr/0010-optimistic-locking-and-atomic-transitions.md) | Оптимистичная блокировка и атомарность переходов |
| [0011](adr/0011-issue-key-project-prefix-per-project-number.md) | Ключ задачи: префикс проекта и номер внутри проекта |
| [0012](adr/0012-no-physical-deletion.md) | Без физического удаления |
| [0013](adr/0013-hexagonal-tracker-two-modules.md) | Гексагональная структура tracker, два модуля |
| [0014](adr/0014-gateway-as-configuration-only.md) | Spring Cloud Gateway только как конфигурация |
| [0015](adr/0015-testing-testcontainers-no-contract-tests.md) | Тестирование: Testcontainers, без контрактных тестов |
| [0016](adr/0016-monorepo-maven-ci-without-deploy.md) | Монорепо, Maven и CI на GitHub Actions без деплоя |
| [0017](adr/0017-invitation-only-registration.md) | Регистрация только по ссылке-приглашению |
