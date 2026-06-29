# Fullstack-разработчик (TypeScript: React / Next.js / Node.js / Nest.js)

Telegram: @RomanSergeech

---

## О себе

Fullstack-разработчик MVP, AI-продуктов / LLM-интеграции.

Более 4 лет занимаюсь веб-разработкой.
Разрабатывал Web-приложения, мобильные приложения на React Native и Telegram Mini Apps.

Frontend: React + Next.js (основной стек).
Backend: Node.js - NestJS и Express.
Проектирование REST API и схем БД (PostgreSQL, MySQL, MongoDB, Drizzle ORM), real-time на WebSocket, авторизация (JWT, OAuth), интеграции AI и соцсетей, CI/CD и деплой.

Работал в команде с frontend и backend разработчиками в распределённом формате (Slack, ClickUp, Notion, Miro)

---

## Опыт работы

### 2026 - Проектная занятость (самозанятость)

- Fullstack MVP AI-CRM для деловых контактов;
- Fullstack интернет-магазин электроники.

**AI-CRM для деловых контактов (Next.js + NestJS):**

Ключевой функционал:
- Карточка контакта со структурированными данными (цели, боли, интересы, важные даты) и чат с AI-ассистентом, который на их основе помогает и создает задачи;
- Голосовое создание контактов;
- Автообогащение карточек из VK, Telegram и веба;
- Интерактивная доска задач с drag-and-drop;

Frontend:
- Спроектировал и реализовал интерфейс на Next.js + TypeScript: карточки контактов с AI-чатом, доску задач с drag-and-drop, голосовое создание контакта и автоформирование задач из чата с AI-ассистентом;
- Покрыл до 80% кода unit-тестами (Vitest, React Testing Library, MSW), настроил CI/CD на GitHub Actions с прогоном 60+ E2E-тестов (Playwright) перед деплоем;
- Настроил HTTP Security Headers в Next.js (HSTS, X-XSS-Protection, X-Frame-Options, CSP) - закрыл уязвимости XSS, clickjacking и MIME-sniffing на уровне браузера.

Backend:
- Спроектировал REST API на NestJS + TypeScript и схему БД на Drizzle ORM (MySQL);
- Реализовал JWT-авторизацию;
- Шифрование чувствительных полей в БД, валидацию входных данных и проверку типов загружаемых файлов;
- Настроил OpenAI API с кастомным системным промптом - добился структурированных ответов в JSON для генерации ответов и задач;
- Реализовал AI-обогащение карточек из соцсетей и веба: VK (VK ID OAuth + PKCE) и Telegram (MTProto, логин по номеру/QR), автозаполнение полей из профилей, групп и сайтов (cheerio-скрапинг) с разрешением конфликтов; анализ активности контакта для генерации поводов для разговора;
- Внедрил AI-черновики для генерации unit-тестов с обязательным ручным review и quality gate в CI - сократил время подготовки тестов.

Стек: Next.js, TypeScript, React, Zustand, React Hook Form, Zod, SCSS, Framer Motion, Vitest, React Testing Library, Playwright, MSW, NestJS, Drizzle ORM, MySQL, JWT, OpenAI API, GitHub Actions, Nginx, PM2, Claude Code

**Интернет-магазин электроники:**

Ключевой функционал: самописная admin-панель для управления контентом магазина и каталог, карточки товаров, корзина и оформление заказа, новостной раздел.

Frontend:
- Реализовал SSR и SEO-оптимизацию на Next.js: динамические метаданные и OpenGraph;
- Интегрировал WYSIWYG-редактор (TipTap), Яндекс.Метрику и Google Analytics.

Backend:
- Разработал REST API на Express + MySQL с JWT-авторизацией и валидацией;
- Реализовал admin-панель: CRUD товаров, категорий и новостей, сортировку и управление видимостью, обработку заказов.

Стек: Next.js, TypeScript, React, Zustand, SCSS, Axios, TipTap, Node.js, Express, MySQL, JWT, Multer, express-validator, Claude Code

---

### 2024 - 2025 - Frontend-разработчик

Компания по разработке и продвижению мобильных приложений - проектная занятость

- Создал библиотеку шаблонных компонентов и UI-китов на React - сократил срок разработки новой CRM с 7 до 3 дней;
- Разрабатывал онборды и пейволы на React для встраивания в мобильные приложения - реализовал более 50 экранов для 6 продуктов;
- Разрабатывал интерфейсы внутренних CRM-систем и панелей управления: систему для управления сотрудниками, доступом, проектами и интерактивной доской задач на WebSocket с drag-and-drop;
- Разрабатывал продающие лендинги и блоги по принципу Mobile First;
- Разработал MVP мобильного приложения для знакомств на React Native под арабский рынок - реализовал полную поддержку RTL-интерфейса, сдал MVP за 4 недели с нуля;
- Писал REST API на Node.js + Express для мобильных приложений и лендингов.

Общение и постановка задач проходила в: Slack, ClickUp, Notion

Стек: React, React Native, Next.js, TypeScript, HTML5, CSS3, Zustand, Redux, SCSS, Tailwind, styled-components, Axios, Vite, Webpack, Gulp, react-i18next, Node.js, Express, MySQL, REST API, Git

---

### 2021 - 2023

**Платформа онлайн настольных игр (Монополия, Шахматы) - fullstack пет-проект:**

- Разработал мультиплеерный игровой движок на Socket.io - раздельные namespaces для игровых комнат, чата, магазина и admin-панели;
- Спроектировал REST API и серверную логику на Node.js + Express, хранение данных в MongoDB, деплой в Docker;
- Настроил JWT-авторизацию с OAuth-интеграцией (Yandex, VK) и верификацией email через Nodemailer;
- Реализовал внутриигровую экономику (виртуальная валюта, магазин предметов, история транзакций) и социальные функции (друзья, профили, комментарии, блокировки, жалобы);
- Реализовал интерфейсы игровых комнат, чата, магазина и admin-панели на React + TypeScript + SCSS;
- Создал admin-панель с модерацией: mute/unmute пользователей, статистика, обработка жалоб.

Стек: React, TypeScript, SCSS, Zustand, Axios, Vite, Socket.io, REST API, Node.js, Express, MongoDB, Docker, OAuth

**Сайт детской футбольной команды «Рубин дети»** (проектная занятость) - разработка в команде с frontend- и backend-разработчиками.

Стек: React, JavaScript, TypeScript, Redux, Axios, Docker, GitHub, Miro

**Адаптивная и кроссбраузерная вёрстка**, натяжка на CMS WordPress; поддержка многостраничных и ecommerce-сайтов.

Стек: HTML, CSS, SCSS, JavaScript, Gulp, WordPress, PHP, MySQL, Figma

---

## Навыки

**Языки:** TypeScript, JavaScript, PHP

**Frontend:** React.js, Next.js, HTML5, CSS3, SCSS, Tailwind, styled-components, Redux, Zustand, React Hook Form, Zod, Framer Motion, Axios, react-i18next, React Native

**Backend:** Node.js, NestJS, Express, REST API, WebSocket, Socket.io, JWT, OAuth

**Базы данных и ORM:** MySQL, MongoDB, Drizzle ORM

**Тестирование:** Vitest, React Testing Library, Playwright, MSW

**DevOps и инфраструктура:** Docker, GitHub Actions (CI/CD), Nginx, PM2

**Интеграции и AI:** OpenAI API (ChatGPT), VK API (OAuth + PKCE), Telegram (MTProto), cheerio, Claude Code, GitHub Copilot

**Сборка:** Vite, Webpack, Gulp

**CMS:** WordPress, Payload CMS

**Платформы:** Telegram Mini Apps

**Документация:** Storybook, Swagger

**Инструменты:** Git, Figma, Slack, ClickUp, Notion, Miro

---
