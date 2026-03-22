# AI Quiz Master Platform

Full-Stack платформа для создания интерактивных тестов с аналитикой и определением типа ИИ-инструмента на основе ответов.

## 🚀 Функции

### Для пользователей:
- Пошаговое прохождение тестов
- Прогресс-бар
- Определение "Какой ты ИИ-инструмент"
- Красивые результаты с описанием
- Поделись результатом в соцсетях

### Для администраторов:
- Авторизация на платформе
- Дашборд со статистикой
- Круговые диаграммы результатов
- График активности
- Конструктор тестов (в разработке)

## 📋 Тесты по умолчанию

**"ИИ: чумовой инструмент — Влияние на творческую профессию"**

Тест содержит 7 вопросов об ИИ и его влиянии на творческие профессии.

Возможные результаты:
- 🌐 Google Gemini
- 🧠 Qwen Chat
- 🎨 Midjourney
- ⚙️ ChatGPT
- 🤔 Claude

## 🛠 Технический стек

**Backend:**
- Node.js + Express
- PostgreSQL
- Redis
- JWT аутентификация

**Frontend:**
- React + Next.js
- Tailwind CSS
- Recharts для графиков

## 📦 Установка

### Требования
- Node.js 16+
- PostgreSQL
- Git

### Backend

```bash
cd backend
npm install
cp .env.example .env
# Отредактируй .env с правильными данными БД
npm run migrate  # Инициализация БД
npm run dev      # Запуск сервера
```

### Frontend

```bash
cd frontend
npm install
npm run dev       # Запуск на http://localhost:3000
```

## 🔑 Тестовые учетные данные

**Админ:**
- Email: admin@quizmaster.ai
- Password: admin123

## 📡 API Endpoints

### Quiz
- `GET /api/quizzes` - Получить все тесты
- `GET /api/quizzes/:id` - Получить тест с вопросами
- `POST /api/quizzes/submit` - Отправить ответы

### Auth
- `POST /api/auth/register` - Регистрация
- `POST /api/auth/login` - Вход

### Statistics
- `GET /api/statistics` - Получить все статистики (админ)
- `GET /api/statistics/:quiz_id` - Получить статистику теста (админ)

## 🌐 Развертывание

### Frontend - Vercel
```bash
cd frontend
vercel deploy
```

### Backend - Heroku/Railway
```bash
cd backend
# Следуй инструкциям хостера
```

## 📝 Лицензия

MIT

## 👨‍💻 Автор

AI Quiz Master Team

---

**Статус: В разработке** ✨
