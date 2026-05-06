## Требования

- PHP 8.1 или выше
- Composer
- SQLite (или MySQL)

## Установка и запуск

composer install
cp .env.example .env
Проверить env
DB_CONNECTION=sqlite

# DB_CONNECTION=mysql
# DB_HOST=127.0.0.1
# DB_PORT=3306
# DB_DATABASE=название бд
# DB_USERNAME=root
# DB_PASSWORD=пароль

php artisan key:generate
php artisan migrate
php artisan serve

## Свагер схема
http://localhost:8000/swagger-ui/