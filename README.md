# Gram Trainer — тренажёр операторов такси

Запуск: `bun index.tsx` (Railway собирает по Dockerfile автоматически).

Переменные окружения:
- DATABASE_URL — Postgres (на Railway: ${{Postgres.DATABASE_URL}})
- ADMIN_LOGIN / ADMIN_PASSWORD — вход главного админа

Исходники для доработки — в папке source/ (сборка: `cd source && bun build.ts`, результат в source/dist/index.tsx → скопировать в корень как index.tsx).
