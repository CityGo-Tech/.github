<h1 align="center">CityGo.Tech</h1>

<p align="center">
  <strong>Персональный цифровой маршрут переезда и адаптации в новом городе.</strong>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/CityGo-Tech/.github/main/assets/hero-v4.png" alt="CityGo.Tech" />
</p>

CityGo объединяет анкету, персональный план, карту квестов и специализированных
AI-помощников. Пользователь проходит путь от подготовки к переезду до жилья,
работы, документов и адаптации без разрозненных таблиц и чатов.

## Разработка

Основная разработка ведётся в приватном монорепозитории
[`citygo-platform`](https://github.com/CityGo-Tech/citygo-platform):

- `apps/web` — пользовательский web-интерфейс;
- `apps/mobile` — мобильное приложение;
- `apps/api` — API и бизнес-логика;
- `packages/*` — доменная модель, данные, агенты и дизайн-система;
- `docs/*` — архитектура, ADR, безопасность и runbooks.

Отдельные репозитории выделяются только при появлении независимого жизненного
цикла, команды или модели доступа. Текущая политика описана в
[`REPO-POLICY.md`](https://github.com/CityGo-Tech/.github/blob/main/REPO-POLICY.md).

## Принципы

- приватность и минимизация персональных данных по умолчанию;
- изменения через Pull Request и автоматические проверки;
- версионируемые контракты между web, mobile, API и AI-агентами;
- проверяемые источники и передача человеку для чувствительных рекомендаций;
- один продуктовый monorepo до появления доказанной необходимости разделения.

## Технологии

TypeScript, Next.js, React Native / Expo, Fastify, PostgreSQL, pnpm,
Turborepo, GitHub Actions и сменные LLM-провайдеры через единый слой адаптеров.

## Участие и поддержка

- [Правила участия](https://github.com/CityGo-Tech/.github/blob/main/CONTRIBUTING.md)
- [Политика безопасности](https://github.com/CityGo-Tech/.github/blob/main/SECURITY.md)
- [Поддержка](https://github.com/CityGo-Tech/.github/blob/main/SUPPORT.md)
- [Управление проектом](https://github.com/CityGo-Tech/.github/blob/main/GOVERNANCE.md)

Сайт: [citygo.tech](https://citygo.tech) · Команда:
[github.com/CityGo-Tech/people](https://github.com/CityGo-Tech/people)
