## Требования:
- Docker Desktop
- Git

### 1. Клонировать репозиторий 
git clone
### 2. Установить Laravel 
docker run --rm -v ${PWD}/laravel-app:/app composer create-project laravel/laravel .

ДЛЯ DEV ОКРУЖЕНИЯ
### 3. Задать переменные окружения через .env
### 4. Запустить контейнеры
docker-compose up -d
### 5. Запустить миграции 
docker-compose exec app php artisan migrate
### 6. Открыть сайт 
http://localhost:8080

ДЛЯ PROD ОКРУЖЕНИЯ
### 3. Настроить переменные окружения в .env.prod
### 4. Запустить PROD окружение 
docker-compose -f docker-compose.yml -f docker-compose.prod.yml --env-file .env.prod up -d
### 5. Запустить миграции
docker-compose exec app php artisan migrate
### 6. Открыть сайт
http://localhost