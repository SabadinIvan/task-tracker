# Трекер задач

![CI](https://github.com/SabadinIvan/task-tracker/actions/workflows/ci.yml/badge.svg)

> **Статус:** итерация 0.1 — скелет репозитория и CI. Прогресс — в разделе «План и прогресс».

Упрощённый трекер задач (аналог Jira/Linear) на микросервисной архитектуре. Учебный проект: цель — практика архитектурного мышления и портфолио, а не готовый к эксплуатации продукт. Поэтому в репозитории так же важны **документация решений и тесты, доказывающие архитектурные гарантии**, как и сам код.

## Быстрый старт

> Появится в итерации 0.2 (`docker compose up`). Здесь будет запуск одной командой, адреса и демо-учётные записи.

## Архитектура

```
[Vue SPA] ──► [Spring Cloud Gateway] ──► [identity] ──► [PostgreSQL: БД identity]
                      │
                      └───────────────► [tracker]  ──► [PostgreSQL: БД tracker]
                                            │
                                            └─ внутренний REST ─► [identity]
```

- **identity** — организации, пользователи, приглашения, вход, токены.
- **tracker** — проекты, членство и разрешения, спринты, задачи, комментарии, история.
- **gateway** — единая точка входа (только конфигурация).

Подробно: [спецификация](docs/architecture/ARCHITECTURE.md) · [журнал архитектурных решений (ADR)](docs/adr/README.md) · [чего не хватает до продакшена](docs/architecture/production-readiness-gaps.md).

## Технологии

Java 21 · Spring Boot · Spring Cloud Gateway · Spring Security (JWT) · Spring Data JPA · Liquibase · PostgreSQL · Vue 3 + TypeScript · Docker · GitHub Actions · Testcontainers · ArchUnit.

## Структура репозитория

```
libs/platform-starter/   техническая библиотека (correlation ID, логи, ошибки, JWT-настройка)
services/                gateway, identity, tracker
frontend/                Vue + TypeScript
deploy/                  docker-compose (профили infra и full)
docs/                    архитектура, ADR, заметки итераций
```

## Тесты

> Появится по мере итераций: `./mvnw verify` (интеграционные тесты на Testcontainers требуют Docker), `npm test` во `frontend/`.

## План и прогресс

Работа идёт мелкими итерациями (~неделя), у каждой видимый результат и тег `iter-NN`. Заметки итераций — в [docs/iterations](docs/iterations/).

- [ ] **M0. Скелет:** 0.1 репозиторий и CI · 0.2 запуск через compose · 0.3 миграции, Testcontainers, клиент из OpenAPI
- [ ] **M1. Вход и организации**
- [ ] **M2. Проекты и права**
- [ ] **M3. Задачи и workflow**
- [ ] **M4. Комментарии и спринты**
- [ ] **M5. Фильтры, полировка, документация**

Полный план: [ARCHITECTURE.md, раздел 9](docs/architecture/ARCHITECTURE.md).

## Лицензия

MIT