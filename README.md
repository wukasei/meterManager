# 📘 Meter Manager — рефакторинг системи з TDD

> Вебзастосунок для обліку споживання енергоресурсів орендарями, серверну частину якого покрито автоматизованими тестами та відрефакторено із застосуванням TDD.

---

## 👤 Автор

- **ПІБ**: Богачук Інна
- **Група**: ФеІ-32
- **Керівник**: Гусак Олег, асистент кафедри системного проектування
- **Дата виконання**: 17.12.2026

---

## 📌 Загальна інформація

- **Тип проєкту**: Вебзастосунок (REST API + клієнтська частина)
- **Мова програмування**: JavaScript (Node.js + React)
- **Фреймворки / Бібліотеки**:
  - серверна частина: Express, Sequelize, PostgreSQL, express-validator, Auth0 (express-oauth2-jwt-bearer), Swagger
  - клієнтська частина: React, Vite, MUI, ExcelJS
  - тестування: Jest, supertest

---

## 🧠 Опис функціоналу

**Система Meter Manager:**

- 🔐 Вхід користувачів через Auth0, ролі користувачів
- 🏢 Облік локацій, орендарів, типів ресурсів, тарифів і поставок ресурсів
- 🔢 Облік лічильників і їх прив'язка до орендарів на період
- 📝 Подача показників лічильників з розрахунком споживання та вартості
- 📄 Формування актів споживання у форматі Excel
- 🌐 REST API для взаємодії клієнтської та серверної частин

**Виконано в межах курсової роботи:**

- 🧪 Серверну частину покрито тестами: 30 тестових наборів (20 модульних, 10 інтеграційних), 698 тестів
- 📈 Покриття коду рядками зросло з 0 % до 96,75 %
- 🛠️ Виправлено дефекти, виявлені тестами, та покращено структуру коду (спільний обробник валідації, утиліта `withTransaction`, видалено мертвий код)
- 📄 Виправлено генерацію Excel-актів споживання

---

## 🧱 Опис основних класів / файлів

| Клас / Файл | Призначення |
|-------------|-------------|
| `backend/server.js` | Підключення до бази даних і запуск сервера |
| `backend/app.js` | Налаштування Express-застосунку: CORS, JSON, Swagger, маршрути |
| `backend/models/` | Моделі Sequelize (локації, орендарі, лічильники, показники, тарифи, користувачі) |
| `backend/migrations/` | Міграції структури бази даних |
| `backend/src/routes/` | Маршрути REST API |
| `backend/src/middlewares/` | Перевірка токена й ролей, валідація вхідних даних |
| `backend/src/middlewares/handleValidationErrors.js` | Спільний обробник помилок валідації (статус 422) |
| `backend/src/controllers/` | Обробка запитів і формування відповідей |
| `backend/src/services/` | Бізнес-логіка |
| `backend/src/utils/withTransaction.js` | Виконання операцій в одній транзакції |
| `backend/src/utils/consumptionCalculator.js` | Розрахунок споживання |
| `backend/src/tests/unit/` | Модульні тести (20 наборів) |
| `backend/src/tests/integration/` | Інтеграційні тести маршрутів (10 наборів) |
| `frontend/src/pages/` | Сторінки: подача показників, панель керування, акти споживання |
| `frontend/src/components/` | Компоненти інтерфейсу за розділами |
| `frontend/src/api/` | Запити до REST API |
| `frontend/src/utils/excelGenerator.js` | Генерація Excel-актів споживання |

---

## 🛠️ Необхідні інструменти

| Інструмент | Версія | Для чого потрібен |
|------------|--------|-------------------|
| Node.js | 20 або новіша | Виконання серверної частини, запуск тестів і клієнтської частини |
| npm | встановлюється разом з Node.js | Встановлення залежностей і запуск команд |
| Git | будь-яка актуальна | Клонування репозиторію |
| PostgreSQL | будь-яка актуальна | СУБД для роботи застосунку (для тестів не потрібна) |
| Обліковий запис Auth0 | — | Вхід користувачів і перевірка токенів (для тестів не потрібен) |
| Docker Desktop (Docker і Docker Compose) | будь-яка актуальна | Запуск серверної частини в контейнері (необов'язково) |
| Браузер | Chrome, Firefox, Edge або інший сучасний | Робота з клієнтською частиною |
| Редактор коду, наприклад Visual Studio Code | — | Перегляд і редагування коду (необов'язково) |

Перевірити, що інструменти встановлено, можна командами:

```bash
node -v
npm -v
git --version
psql --version
docker --version
```

---

## ▶️ Як запустити проєкт

### 1. Клонування репозиторію

```bash
git clone https://github.com/wukasei/meterManager.git
cd meterManager
```

### 2. Встановлення залежностей

```bash
# Backend
cd backend
npm install

# Frontend
cd ../frontend
npm install
```

### 3. Створення бази даних

У PostgreSQL створити порожню базу даних (через `psql` або pgAdmin), наприклад:

```sql
CREATE DATABASE meter_manager;
```

### 4. Налаштування Auth0

В панелі керування Auth0:

1. Створити застосунок типу **Single Page Application**. У полях *Allowed Callback URLs*, *Allowed Logout URLs* і *Allowed Web Origins* вказати `http://localhost:5173`. З нього беруться **Domain** і **Client ID**.
2. Створити **API**. Його *Identifier* використовується як **Audience**.
3. Ролі користувача (наприклад, `admin`) мають передаватися в токені в claim-і `https://energy-api.local/roles`. Назву claim-у можна змінити змінною `AUTH0_ROLE_CLAIM_KEY`.

### 5. Створення `.env` файлів

#### Backend

У папці `backend` створити файл `.env` з такими змінними:

```
DB_USER=
DB_PASSWORD=
DB_NAME=meter_manager
DB_HOST=localhost
DB_PORT=5432
DB_SSL=false
CORS_ORIGINS=http://localhost:5173,http://localhost:5000
AUTH0_DOMAIN=
AUTH0_AUDIENCE=
PORT=5000
```

| Змінна | Значення |
|--------|----------|
| `DB_USER`, `DB_PASSWORD` | Користувач і пароль PostgreSQL |
| `DB_NAME` | Назва бази даних з кроку 3 |
| `DB_HOST`, `DB_PORT` | Адреса і порт PostgreSQL |
| `DB_SSL` | `true`, якщо база даних вимагає SSL-з'єднання (наприклад, хмарна), інакше `false` |
| `CORS_ORIGINS` | Адреси, з яких дозволено запити до API |
| `AUTH0_DOMAIN`, `AUTH0_AUDIENCE` | Domain і Audience з кроку 4 |
| `PORT` | Порт сервера |

Скопіювати цей файл під назвою `.env.development` у ту саму папку:

```bash
cd backend
cp .env .env.development
```

Міграції бази даних і Docker використовують файл `.env`, а команда `node server.js` — файл `.env.development`.

#### Frontend

У папці `frontend` створити файл `.env.development`:

```
VITE_API_URL=http://localhost:5000/api
VITE_AUTH0_DOMAIN=
VITE_AUTH0_CLIENT_ID=
VITE_AUTH0_AUDIENCE=
```

`VITE_AUTH0_DOMAIN`, `VITE_AUTH0_CLIENT_ID` і `VITE_AUTH0_AUDIENCE` — значення з кроку 4.

### 6. Створення структури бази даних

```bash
cd backend
npx sequelize-cli db:migrate
```

### 7. Запуск тестів

Для запуску тестів база даних і Auth0 не потрібні: у тестах вони замінені моками. Достатньо виконати кроки 1–2.

```bash
cd backend
npx jest              # усі тести
npx jest --coverage   # тести зі звітом покриття
```

HTML-звіт покриття зберігається в `backend/coverage/lcov-report/index.html`.

### 8. Запуск застосунку

```bash
# Backend (в окремому терміналі)
cd backend
npm start             # або npm run dev — з автоматичним перезапуском (nodemon)

# Frontend (в іншому терміналі)
cd frontend
npm run dev
```

- API: `http://localhost:5000`
- Документація API (Swagger): `http://localhost:5000/api-docs`
- Клієнтська частина: `http://localhost:5173`

### 9. Запуск серверної частини в Docker (альтернатива кроку 8 для backend)

Потрібні Docker Desktop і файл `backend/.env` з кроку 5.

```bash
cd backend
docker compose up --build
```

Контейнер `meter-backend` запускає сервер на порту, вказаному в `PORT`. Якщо PostgreSQL встановлено на тому ж комп'ютері, у `.env` треба вказати `DB_HOST=host.docker.internal`. Зупинити контейнер:

```bash
docker compose down
```

### 10. Перевірка роботи

1. Відкрити `http://localhost:5000/api-docs` — має відкритися документація Swagger.
2. Відкрити `http://localhost:5173` і увійти через Auth0 — має відкритися застосунок з боковим меню.

---

## 🔌 API приклади

Усі запити (крім Swagger) потребують заголовка з токеном Auth0:

```
Authorization: Bearer <access_token>
```

### 🔐 Перевірка токена

**GET /api/auth/verify-token**

Перевіряє токен, синхронізує користувача Auth0 з локальною базою даних і повертає його дані.

**Response (200):**

```json
{
  "message": "Token verified and user synchronized successfully.",
  "user": { "...": "..." }
}
```

---

### 🏢 Локації

**GET /api/locations**

Отримати список локацій.

**POST /api/locations** (лише адміністратор)

```json
{
  "name": "Офіс Центр",
  "address": "вул. Прикладна, 1",
  "is_active": true
}
```

**Response (201):**

```json
{
  "success": true,
  "message": "Location created successfully",
  "data": { "id": 1, "name": "Офіс Центр", "address": "вул. Прикладна, 1", "is_active": true }
}
```

**PUT /api/locations/:id** (лише адміністратор)

```json
{
  "is_active": false
}
```

Деактивація локації. Залежні лічильники деактивуються автоматично в одній транзакції.

**DELETE /api/locations/:id** (лише адміністратор)

---

### 🔢 Інші ресурси

| Ресурс | Маршрут |
|--------|---------|
| Користувачі | `/api/users` |
| Орендарі | `/api/tenants` |
| Лічильники | `/api/meters` |
| Прив'язка лічильників | `/api/meter-tenants` |
| Показники | `/api/meter-readings` |
| Типи ресурсів | `/api/resource-types` |
| Поставки ресурсів | `/api/resource-deliveries` |
| Тарифи | `/api/tariffs` |

Повний опис усіх маршрутів доступний у Swagger: `http://localhost:5000/api-docs`.

---

### ⚠️ Відповіді з помилками

| Статус | Коли повертається |
|--------|-------------------|
| 401 | Немає токена або він недійсний |
| 403 | Користувач не має потрібної ролі |
| 404 | Запис не знайдено |
| 409 | Запис уже існує |
| 422 | Дані не пройшли валідацію |

Приклад відповіді 422:

```json
{
  "success": false,
  "message": "Validation failed",
  "errors": [ { "msg": "...", "path": "name" } ]
}
```

---

## 🖱️ Інструкція для користувача

1. **Вхід** — користувач входить через Auth0.

2. **Бокове меню** містить три розділи:
   - `Подача показників` — список поданих показників і форма подання нового показника лічильника
   - `Панель керування` — довідники: локації, типи ресурсів, орендарі, поставки ресурсів, тарифи, лічильники, прив'язка лічильників, користувачі
   - `Звіти` — акти споживання

3. **Довідники**:
   - Кнопки створення, редагування та деактивації записів
   - Перед видаленням з'являється вікно підтвердження

4. **Акти споживання**:
   - Обрати тип ресурсу та місяць — з'явиться таблиця показників і зведена інформація
   - Кнопка `Згенерувати акт` відкриває вікно, де вказується період і реквізити сторін
   - Після підтвердження завантажується Excel-файл акту

---

## 📷 Приклади / скриншоти

**Бокове меню**

![Бокове меню](screenshots/sidebar.png)

**Розділ «Локації»**

![Локації](screenshots/locations.png)

**Список поданих показників**

![Показники](screenshots/meter-readings.png)

**Розділ «Лічильники»**

![Лічильники](screenshots/meters.png)

**Акти споживання**

![Акти споживання](screenshots/acts.png)

**Вікно налаштування акту**

![Налаштування акту](screenshots/act-modal.png)

**Згенерований Excel-акт**

![Excel-акт](screenshots/act-excel.png)

**Звіт покриття коду тестами**

![Покриття 1](screenshots/coverage-1.png)
![Покриття 2](screenshots/coverage-2.png)

---

## 🧪 Проблеми і рішення

| Проблема | Рішення |
|----------|---------|
| ESLint: `'describe' is not defined` у файлах тестів | Додати глобальні змінні Jest для файлів тестів у `eslint.config.mjs` |
| Сервер не бачить змінні з `.env` | Сервер читає `.env.<NODE_ENV>`, за замовчуванням `.env.development` — створити саме цей файл |
| Помилка підключення до бази даних під час запуску сервера | Перевірити `DB_*` у `.env.development` і що PostgreSQL запущено |
| CORS-помилка в браузері | Додати адресу клієнта в `CORS_ORIGINS` |
| Тести не повинні звертатися до бази даних | Моделі Sequelize і Auth0 замінено моками через `jest.mock()`, тому тести працюють без БД |

---

## 🧾 Використані джерела / література

- Fowler M. Refactoring: Improving the Design of Existing Code. 2nd ed. Addison-Wesley, 2018
- Beck K. Test-Driven Development: By Example. Addison-Wesley, 2002
- Feathers M. Working Effectively with Legacy Code. Prentice Hall, 2004
- [Jest](https://jestjs.io/docs/getting-started)
- [Supertest](https://github.com/ladjs/supertest)
- [Express](https://expressjs.com/)
- [express-validator](https://express-validator.github.io/docs/)
- [Sequelize](https://sequelize.org/docs/v6/)
- [ExcelJS](https://github.com/exceljs/exceljs)