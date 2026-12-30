# Дипломный проект по профессии «Веб-разработчик»

## Компоненты и версии
- PHP 8.3 и выше
- Composer 2.11 и выше
- Laravel 13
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
### Стили
- [Стили клиентской стороны сайта](/public/client/css/)
- [Стили администраторской стороны сайта](/public/admin/CSS/)
### Шаблоны страниц
- [Главная страница сайта](/resources/views/client/index.blade.php)
- [Шаблон страницы зала](/resources/views/client/hall.blade.php)
- [Шаблон страницы оплаты](/resources/views/client/payment.blade.php)
- [Шаблон билета](/resources/views/client/ticket.blade.php)
- [Главная страница для администратора](/resources/views/admin/index.blade.php)
- [Страница авторизации администратора](/resources/views/admin/login.blade.php)
- [Модальное окно создания фильма](/resources/views/admin/modals/popup_add-film.blade.php)
- [Модальное окно создания зала](/resources/views/admin/modals/popup_add-hall.blade.php)
- [Модальное окно создания сеанса](/resources/views/admin/modals/popup_add-seance.blade.php)
- [Модальное окно удаления фильма](/resources/views/admin/modals/popup_remove-film.blade.php)
- [Модальное окно удаления зала](/resources/views/admin/modals/popup_remove-hall.blade.php)
- [Модальное окно удаления сеанса](/resources/views/admin/modals/popup_remove-seance.blade.php)