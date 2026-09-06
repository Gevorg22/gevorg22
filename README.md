# Frontend Developer


## Tech Stack

**Frontend:** React, Next.js, TypeScript, JavaScript, Zustand, Redux, MobX, React Query, Ant Design, TailwindCSS, ShadCN, React Hook Form, CSS Modules  

**Backend & Database:** Prisma, PostgreSQL, NextAuth, Node.js

**Other:** Recharts, Framer Motion, React Three Fiber, Three.js, MapLibre GL, Overpass API, Resend, Git, CI/CD, Vercel, Telegram Bot API, Telegram Mini App SDK

---

## Projects

### fitMetrics · [Веб-приложение](https://fit-metrics-xi.vercel.app) · [Telegram Mini App](https://t.me/fitmetrics_app_bot/fitmetrics)

Платформа для отслеживания тренировок с персональным кабинетом, авторизацией и аналитикой прогресса. Позволяет фиксировать тренировки, отслеживать динамику и визуализировать результаты в виде интерактивных графиков.

Доступна как веб-версия, так и Telegram Mini App, с двойной авторизацией (Telegram или почта с OTP-кодом).

Встроенный AI-советник на базе Groq помогает подбирать вес и повторения, а AI-сканер еды по фото определяет КБЖУ блюда.

**Tech:** Next.js 16, TypeScript, Prisma, PostgreSQL (Neon), NextAuth.js, Zustand, Recharts, Ant Design, Groq AI, Telegram Bot API, Telegram Mini App SDK

---

### Путь джуна · [Веб-игра](https://game.workaem.com) · [Telegram Mini App](https://t.me/workaem_game_bot/game)
Платформер в стиле классических Марио, только про карьеру в IT: растаптываешь легаси, обходишь созвоны, не проваливаешься в прод. Двенадцать уровней соответствуют грейдам от стажёра до оффера, с каждым растёт темп игры, а в конце ждёт финальный собес.

Написан без движка и без фреймворка: собственная физика на canvas с растаптыванием врагов, coyote time и прыжком по длительности нажатия. Ни одного файла ассетов, вся графика рисуется кодом, весь звук синтезируется. Уровни генерируются из авторских сегментов по детерминированному сиду, а шесть проверок встроены в конвейер сборки: непроходимая карта не соберётся.

Сборка 52 КБ, из них 19 КБ gzip на JS - критично для Mini App, который открывают прямо из чата.

**Tech:** TypeScript, Vite, Canvas 2D, Telegram Mini App SDK, Cloudflare Workers, Docker, Caddy

---

### Гео Квиз · [Geo Quiz](https://gevorg22.github.io/geography-quiz/)
Интерактивная географическая викторина. На экране вращается 3D-глобус, приложение называет страну (или столицу), а игрок должен найти и кликнуть её на карте.

Есть фильтры по региону и сложности, подсказка с вращением глобуса, статистика, рекорды, история игр и анализ слабых мест. Полностью адаптировано для мобильных устройств с фиксацией UI при pinch-zoom, звуками и тактильной отдачей.

**Features:**
- globe-based country visualization
- interactive world map
- responsive mobile-first UI

**Tech:** React 19, TypeScript, Vite, D3.js, TopoJSON, Framer Motion, Vitest

---

## Contacts

- Email: gevorg227@gmail.com
- Telegram: https://t.me/Gevorg1989
