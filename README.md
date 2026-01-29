# To-Do List API
REST API для управления списком задач (To-Do List) на Laravel с использованием ApiPlatform.

## Особенности

- Полный CRUD для задач
- Валидация входных данных
- SQLite база данных
- RESTful API с правильными HTTP методами
- Автоматическая документация Swagger UI
- Поддержка JSON и JSON-LD форматов

## Требования

- PHP 8.2+
- Composer
- SQLite

## Установка
1. Клонирование репозитория
```bash
git clone <repository-url>
cd artem-riabtsev-to-do-list-api
```
2. Установка зависимостей
```bash
composer install
```
3. Настройка окружения
```bash
cp .env.example .env
```
4. Настройка базы данных
```bash
# Создание файла базы данных SQLite
touch database/database.sqlite
```
5. Запуск миграций
```bash
php artisan migrate
```
6. Запуск сервера
```bash
php artisan serve
```
Сервер будет доступен по адресу: http://localhost:8000

## API Эндпоинты

Примеры запросов:

Создание задачи
```bash
curl -X POST http://localhost:8000/api/tasks \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{"title": "Купить продукты", "description": "Молоко, хлеб, яйца", "status": "pending"}'
```
Получение всех задач
```bash
curl -X GET http://localhost:8000/api/tasks/1 \
  -H "Accept: application/json"
```
Обновление задачи
```bash
curl -X PUT http://localhost:8000/api/tasks/1 \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{"title": "Купить продукты", "description": "Молоко, хлеб, яйца, масло", "status": "completed"}'
```
Удаление задачи
```bash
curl -X DELETE http://localhost:8000/api/tasks/1 \
  -H "Accept: application/json"
```

## Документация API
Автоматически сгенерированная документация доступна через Swagger UI:

text
http://localhost:8000/api

## Лицензия
MIT