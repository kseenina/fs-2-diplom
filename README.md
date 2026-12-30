# Дипломный проект по профессии «Веб-разработчик»

## Компоненты и версии
- PHP 8.5 и выше
- Composer 2.11 и выше
- Larvel 13
- SQLite

## Правила запуска проекта
1. Клонировать репозиторий
2. Выполнить composer install
3. Создать .env из .env.example через команду copy .env.example .env
4. Сгенерировать ключ приложения через php artisan key:generate
5. Убедиться, что существует файл database/database.sqlite
6. Выполнить php artisan migrate
7. Запустить сервер при помощи php artisan serve

## Структура проекта