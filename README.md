# URAL STEEL — концепт-сайт

Демонстрационный сайт для портфолио студии ADA. Опубликован страницей основного
домена: https://ada-ai.ru/works/nordline — отдельного домена и контейнера нет.

Стек: Next.js 15, TypeScript, Tailwind 4.

## Правки

Меняйте код в этом репозитории. Сайт ADA собирает витрины из репозиториев
организации скриптом `scripts/build-works.mjs`; список витрин и их репозиториев —
`scripts/works.json` в репозитории `ada-ai-landing`.

После изменений здесь достаточно выполнить в `ada-ai-landing`:

```bash
bash scripts/publish.sh
```

Скрипт заново скачает исходники витрин из GitHub, соберёт статику под
`/works/nordline` и выложит сайт на домен.

## Локальный запуск

```bash
npm install\nnpm run dev
```
