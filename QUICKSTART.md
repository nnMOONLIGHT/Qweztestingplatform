# Quick Start Guide

## 🚀 Быстрый старт за 5 минут

### Шаг 1: Клонирование репозитория

```bash
git clone https://github.com/nnMOONLIGHT/Qweztestingplatform.git
cd Qweztestingplatform
```

### Шаг 2: Установка зависимостей

#### Backend
```bash
cd backend
npm install
```

#### Frontend
```bash
cd ../frontend
npm install
```

### Шаг 3: Настройка переменных окружения

#### Backend (.env)
```bash
cd ../backend
# Скопируй .env.example в .env
cp .env.example .env

# Отредактируй .env с твоими реальными данными:
# - DATABASE_URL: твоя PostgreSQL строка подключения
# - JWT_SECRET: секретный ключ для JWT
# - PORT: порт (по умолчанию 5000)
```

#### Frontend (.env.local)
```bash
cd ../frontend
# По умолчанию используется http://localhost:5000/api
# Отредактируй если нужно другое значение
```

### Шаг 4: Инициализация БД

```bash
cd backend
# Создай БД PostgreSQL
# psql -U postgres
# CREATE DATABASE ai_quiz_master;

# Инициализируй схему и seed данные
npm run migrate
```

### Шаг 5: Запуск приложения

#### Способ 1: В отдельных терминалах

Backend:
```bash
cd backend
npm run dev
# Сервер будет доступен на http://localhost:5000
```

Frontend (в новом терминале):
```bash
cd frontend
npm run dev
# Приложение будет доступен на http://localhost:3000
```

#### Способ 2: Одновременно (из корня проекта)

```bash
npm run dev
# Требует установленного concurrently
```

### Шаг 6: Тестирование

1. Открой http://localhost:3000
2. Нажми "Начать тест"
3. Выбери первый тест и пройди его
4. Получи результат!

Для админ-панели:
- Перейди на http://localhost:3000/auth/login
- Email: admin@quizmaster.ai
- Пароль: admin123

## 📱 Основные URL

| URL | Описание |
|-----|---------|
| http://localhost:3000 | Главная страница |
| http://localhost:3000/quiz | Выбор тестов |
| http://localhost:3000/auth/login | Вход администратора |
| http://localhost:3000/auth/register | Регистрация администратора |
| http://localhost:3000/admin/dashboard | Админ-панель |
| http://localhost:5000/api/health | Статус API |

## 🛠 Команды для разработки

### Backend
```bash
npm run dev      # Запуск в режиме разработки
npm start        # Production старт
npm run migrate  # Инициализация БД
```

### Frontend
```bash
npm run dev      # Запуск в режиме разработки
npm run build    # Сборка для production
npm run start    # Запуск production сборки
npm run lint     # Проверка кода
```

## 🚨 Решение проблем

### Ошибка подключения к БД
- Убедись, что PostgreSQL запущен
- Проверь DATABASE_URL в .env
- Убедись, что БД ai_quiz_master создана

### Ошибка "Cannot find module"
```bash
# Переустанови зависимости
rm -rf node_modules package-lock.json
npm install
```

### Frontend не видит Backend
- Проверь, что Backend запущен на http://localhost:5000
- Проверь NEXT_PUBLIC_API_URL в frontend/.env.local

## 📚 Дополнительные ресурсы

- [API Documentation](./docs/API.md)
- [Database Schema](./docs/DATABASE.md)
- [Architecture](./docs/ARCHITECTURE.md)

