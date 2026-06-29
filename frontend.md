# Frontend-разработчик (TypeScript: React / Next.js)

Telegram: @RomanSergeech

---

## О себе

Более 4 лет занимаюсь Frontend-разработкой.
3 года работаю со стеками на базе библиотеки React + TypeScript.

Разрабатывал:
  - различные Web-приложения;
  - мобильные приложения на React Native;
  - Telegram Mini Apps.

Также имею опыт:
  - fullstack-разработки;
  - интеграции AI-сервисов;
  - работы с AI-инструментами.

Работал в команде с frontend и backend разработчиками в распределённом формате (Slack, ClickUp, Notion, Miro)

---

## Опыт работы

### 2026 - Проектная занятость (самозанятость)

- Fullstack MVP AI-CRM для деловых контактов;
- Fullstack интернет-магазин электроники;

**AI-CRM для деловых контактов:**

Ключевой функционал:
- Карточка контакта со структурированными данными (цели, боли, интересы, важные даты) и чат с AI-ассистентом, который на их основе помогает и создает задачи;
- Голосовое создание контактов;
- Автообогащение карточек из VK, Telegram и веба;
- Интерактивная доска задач с drag-and-drop;

Что сделано:
- Покрыл до 80% кода unit-тестами (Vitest, React Testing Library, MSW) - минимизировал регрессионные ошибки при рефакторинге;
- Настроил CI/CD на GitHub Actions с автоматическим прогоном 60+ E2E-тестов (Playwright), покрывающих 100% критических пользовательских сценариев;
- Внедрил AI-черновики для генерации unit-тестов с обязательным ручным review и quality gate в CI - значительно сократил время подготовки тестов;
- Настроил JWT-авторизацию (httpOnly-cookie) и HTTP Security Headers в Next.js (HSTS, X-XSS-Protection, X-Frame-Options, CSP) - закрыл уязвимости XSS, clickjacking и MIME-sniffing на уровне браузера;
- Настроил OpenAI API с кастомным системным промптом - добился структурированных ответов в JSON для генерации ответов и задач;
- Реализовал AI-обогащение карточек контактов из соцсетей и веба: подключение VK (VK ID OAuth + PKCE) и Telegram (MTProto, логин по номеру/QR), автозаполнение полей из профилей, групп и сайтов (cheerio-скрапинг) с разрешением конфликтов; анализ активности контакта для генерации поводов для разговора.

Стек: Next.js, TypeScript, Zustand, React Hook Form, Zod, SCSS, Framer Motion, Vitest, React Testing Library, Playwright, MSW, NestJS, Drizzle ORM, MySQL, JWT, OpenAI API, GitHub Actions, Claude Code

**Интернет-магазин электроники (fullstack):**

- Настроил SEO через Next.js SSR: динамическая генерация метаданных и OpenGraph для каждой карточки товара, шаблоны title и robots на уровне приложения;
- Разработал самописную admin-панель с JWT-авторизацией: CRUD товаров, категорий и новостей, drag-and-drop сортировка товаров, обработка заказов;
- Подключил Яндекс.Метрику и Google Analytics для отслеживания поведения
  пользователей;
- Подключил WYSIWYG-редактор (TipTap) для оформления описаний товаров и новостей.

Стек: Next.js, TypeScript, Zustand, SCSS, Axios, Node.js, Express, MySQL, JWT,
Claude Code

---

### 2024 - 2025 - Frontend-разработчик

Компания по разработке и продвижению мобильных приложений - проектная занятость

- Создал библиотеку шаблонных компонентов и UI-китов на React - сократил срок
  разработки новой CRM с 7 до 3 дней;
- Разрабатывал онборды и пейволы на React для встраивания в мобильные
  приложения - реализовал более 50 экранов для 6 продуктов;
- Разрабатывал интерфейсы внутренних CRM-систем и панелей управления: систему
  для управления сотрудниками, доступом, проектами и интерактивной доской задач
  на WebSocket с drag-and-drop;
- Разрабатывал продающие лендинги и блоги по принципу Mobile First;
- Разработал MVP мобильного приложения для знакомств на React Native под
  арабский рынок - реализовал полную поддержку RTL-интерфейса, сдал MVP за
  4 недели с нуля;
- Писал REST API на Node.js + Express для мобильных приложений и лендингов
  (fullstack-задачи).

Общение и постановка задач проходила в: Slack, ClickUp, Notion

Стек: React, React Native, Next.js, TypeScript, HTML5, CSS3, Zustand, Redux,
SCSS, Tailwind, styled-components, Axios, Vite, Webpack, Gulp, react-i18next,
Node.js, Express, MySQL, REST API, Git

---

### 2021 - 2023

**Платформа онлайн настольных игр (Монополия, Шахматы) - fullstack пет-проект:**

- Реализовал интерфейсы игровых комнат, чата, магазина и admin-панели на React + TypeScript + SCSS;
- Разработал мультиплеерный игровой движок на Socket.io - раздельные namespaces для игровых комнат, чата, магазина и admin-панели;
- Настроил JWT-авторизацию с OAuth-интеграцией (Yandex, VK) и верификацией email через Nodemailer;
- Реализовал внутриигровую экономику (виртуальная валюта, магазин предметов, история транзакций) и социальные функции (друзья, профили комментарии, блокировки, жалобы);
- Создал admin-панель с модерацией: mute/unmute пользователей, статистика, обработка жалоб.

Стек: React, TypeScript, SCSS, Zustand, Axios, Vite, Socket.io, REST API,
Node.js, Express, MongoDB, Docker, OAuth, GitHub

**Сайт детской футбольной команды «Рубин дети»** (проектная занятость) -
разработка в команде с frontend- и backend-разработчиками.

Стек: React, JavaScript, TypeScript, Redux, Axios, Docker, GitHub, Miro

**Адаптивная и кроссбраузерная вёрстка**, натяжка на CMS WordPress; поддержка
многостраничных и ecommerce-сайтов.

Стек: HTML, CSS, SCSS, JavaScript, Gulp, WordPress, PHP, MySQL, Figma

---

## Навыки

**Frontend (основной стек):** React.js, Next.js, TypeScript, JavaScript, HTML5,
CSS3, SCSS, Tailwind, styled-components, Redux, Zustand, React Hook Form, Zod,
Framer Motion, Axios, react-i18next, React Native

**Сборка:** Vite, Webpack, Gulp

**Тестирование:** Vitest, React Testing Library, Playwright, MSW

**Backend (fullstack-опыт):** Node.js, Express, NestJS, REST API, WebSocket,
Socket.io, JWT, PHP

**Базы данных:** MySQL, MongoDB, Drizzle ORM

**Интеграции и AI:** OpenAI API (ChatGPT), OAuth, Claude Code, GitHub Copilot

**CMS:** WordPress, Payload CMS

**Платформы:** Telegram Mini Apps

**Документация:** Storybook, Swagger

**Инструменты:** Git, GitHub Actions, Docker, Figma, Slack, ClickUp, Notion, Miro

---
