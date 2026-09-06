# Frontend Developer
React, Next.js, TypeScript. В своих проектах закрываю и бэкенд: PostgreSQL, API, деплой и инфраструктуру.

## Tech Stack

**Frontend:** React, Next.js, TypeScript, JavaScript, Zustand, Redux, MobX, React Query, Ant Design, Shadcn, TailwindCSS, ShadCN, React Hook Form, Zod, CSS Modules

**Backend & Database:** Prisma, PostgreSQL, PostgREST, NextAuth, Node.js, pgvector

**Other:** Recharts, Framer Motion, React Three Fiber, Three.js, MapLibre GL, Overpass API, Resend, Docker, Caddy, Git, CI/CD, Vercel, Yandex Cloud, Vitest, Playwright, Telegram Bot API, Telegram Mini App SDK

---

## Projects

### Workaem · [Веб-приложение](https://www.workaem.com)

Агрегатор IT-вакансий: 16 000+ актуальных предложений из СНГ и со всего мира, из них тысячи собираются напрямую с карьерных страниц 300+ компаний, а не перепечатываются с других агрегаторов. Дубликаты и один и тот же оффер в разных городах склеиваются, а мертвые вакансии, которые висят годами ради сбора базы, помечаются детектором живости.

Поверх каталога пятнадцать ИИ-инструментов: разбор вакансии простым языком, оценка соответствия резюме по критериям, проверка на автоотказ, прожарка и рерайт резюме, ATS-проверка, сопроводительное письмо, тренировка собеседования с ИИ-интервьюером. Поиск понимает обычный язык: фраза «удаленка на Go, senior, от 300 000 ₽» раскладывается в фильтры ленты.

Отдельный раздел «Что спрашивают»: 13 550 реальных вопросов с собеседований, отсортированных по частоте, с авторскими разборами и тренажером ответа.

Инфраструктура своя, без облачных бэкенд-сервисов: self-hosted PostgreSQL с PostgREST, GoTrue и Storage на собственной ВМ, деплой через GitHub Actions на self-hosted раннере, Caddy с автоматическим TLS. Каталог статический за счет ISR, персонализация целиком на клиенте, чтобы кэш страниц не ломался. Есть расширение для Chrome, работающее на чужих сайтах вакансий.

**Tech:** Next.js 16 (App Router, Turbopack), React 19, TypeScript, Ant Design 5, Zustand, PostgreSQL 17, PostgREST, GoTrue, pgvector, YandexGPT, Docker, Caddy, GitHub Actions, Yandex Cloud, Vitest, Playwright, Chrome Extension API

---

### fitMetrics · [Веб-приложение](https://fit-metrics-xi.vercel.app) · [Telegram Mini App](https://t.me/fitmetrics_app_bot/fitmetrics) · [Исходники](https://github.com/Gevorg22/fit-metrics)

Платформа для отслеживания тренировок с персональным кабинетом, авторизацией и аналитикой прогресса. Позволяет фиксировать тренировки, отслеживать динамику и визуализировать результаты в виде интерактивных графиков.

Доступна как веб-версия, так и Telegram Mini App, с двойной авторизацией (Telegram или почта с OTP-кодом).

Встроенный AI-советник на базе Groq помогает подбирать вес и повторения, а AI-сканер еды по фото определяет КБЖУ блюда.

**Tech:** Next.js 16, TypeScript, Prisma, PostgreSQL (Neon), NextAuth.js, Zustand, Recharts, Ant Design, Groq AI, Telegram Bot API, Telegram Mini App SDK

---

### Путь джуна · [Веб-игра](https://game.workaem.com) · [Telegram Mini App](https://t.me/workaem_game_bot/game) · [Исходники](https://github.com/Gevorg22/workaem-junior-way)

Аркадный платформер в стиле классических Марио, только про карьеру в IT: от стажера до оффера, через легаси, созвоны и прод. Все как положено жанру - бежишь вправо, топчешь врагов сверху, разбиваешь ящики головой, растешь от съеденного бонуса. Только вместо грибов офферы, вместо черепах легаси, а в конце вместо замка финальный собес.

Написан без движка и без фреймворка: собственная физика на canvas с растаптыванием врагов, coyote time и прыжком по длительности нажатия. Ни одного файла ассетов, вся графика рисуется кодом, весь звук синтезируется. Уровни генерируются из авторских сегментов по детерминированному сиду, а шесть проверок встроены в конвейер сборки: непроходимая карта не соберется.

**Tech:** TypeScript, Vite, Canvas 2D, Telegram Mini App SDK, Cloudflare Workers, Docker, Caddy

---

### Geo Quiz · [Веб-приложение](https://gevorg22.github.io/geography-quiz/) · [Исходники](https://github.com/Gevorg22/geography-quiz)
Интерактивная географическая викторина. На экране вращается 3D-глобус, приложение называет страну (или столицу), а игрок должен найти и кликнуть ее на карте.

Есть фильтры по региону и сложности, подсказка с вращением глобуса, статистика, рекорды, история игр и анализ слабых мест. Полностью адаптировано для мобильных устройств с фиксацией UI при pinch-zoom, звуками и тактильной отдачей.

**Tech:** React 19, TypeScript, Vite, D3.js, TopoJSON, Framer Motion, Vitest

---

## Contacts

- Email: gevorg227@gmail.com
- Telegram: https://t.me/Gevorg1989
