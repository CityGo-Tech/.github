# Repository Policy

## Основной принцип

Продуктовый код CityGo размещается в приватном `citygo-platform` monorepo.
Новый репозиторий создаётся только при независимом жизненном цикле, отдельной
команде/модели доступа или техническом ограничении monorepo.

## Размещение

| Область | Размещение сейчас |
|---|---|
| Web, mobile, API, admin, worker | `citygo-platform/apps/*` |
| AI-агенты и LLM-провайдеры | `citygo-platform/packages/agents`, `packages/llm` |
| Данные и контракты | `citygo-platform/packages/db`, `packages/contracts` |
| Дизайн-система | `citygo-platform/packages/design-tokens`, `packages/ui-*` |
| Архитектура и runbooks | `citygo-platform/docs/*` |
| Публичные community-файлы | `.github` |
| Infrastructure / public docs | отдельные репозитории только при запуске |

Существующие split-репозитории считаются legacy до отдельного решения о
миграции; новая продуктовая логика в них не начинается автоматически.

## Минимальные требования

- `main` изменяется через Pull Request;
- обязательны CI и review владельца области;
- force push и удаление защищённой ветки запрещены;
- private по умолчанию, public — только по осознанному решению;
- включены Dependabot и secret scanning, если доступны тарифом;
- README содержит назначение, запуск, проверки и владельцев;
- секреты и реальные пользовательские данные запрещены.
