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

## ▶️ Як запустити проєкт "з нуля"

### 1. Встановлення інструментів

- Node.js v20 або новіший + npm
- PostgreSQL
- Git

### 2. Клонування репозиторію

```bash
git clone https://github.com/wukasei/meterManager.git
cd meterManager
```

### 3. Встановлення залежностей

```bash
# Backend
cd backend
npm install

# Frontend
cd ../frontend
npm install
```

### 4. Створення `.env` файлів

#### Для backend (`backend/.env.development`, за зразком `.env.example`):

```
DB_USER=
DB_PASSWORD=
DB_NAME=
DB_HOST=
DB_PORT=5432
DB_SSL=true
CORS_ORIGINS=http://localhost:5173,http://localhost:5000
AUTH0_DOMAIN=
AUTH0_AUDIENCE=
PORT=5000
```

#### Для frontend (`frontend/.env`):

```
VITE_API_BASE_URL=http://localhost:5000/api
VITE_AUTH0_DOMAIN=
VITE_AUTH0_CLIENT_ID=
VITE_AUTH0_AUDIENCE=
VITE_PORT=5173
```

### 5. Створення структури бази даних

```bash
cd backend
npx sequelize-cli db:migrate
```

### 6. Запуск тестів

Для запуску тестів база даних і Auth0 не потрібні: у тестах вони замінені моками.

```bash
cd backend
npx jest              # усі тести
npx jest --coverage   # тести зі звітом покриття
```

HTML-звіт покриття зберігається в `backend/coverage/lcov-report/index.html`.

### 7. Запуск застосунку

```bash
# Backend
cd backend
node server.js

# Frontend
cd ../frontend
npm run dev
```

- API: `http://localhost:5000`
- Документація API (Swagger): `http://localhost:5000/api-docs`
- Клієнтська частина: `http://localhost:5173`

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