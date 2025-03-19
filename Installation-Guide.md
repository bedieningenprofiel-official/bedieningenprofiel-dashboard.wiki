### What you need

To install every package necessary, you need to install [PHP](https://php.net/), [Composer](https://getcomposer.org/) and [Node](https://nodejs.org) which includes npm.

***

### Setup

Next you need to run Composer and npm

`composer install`
`npm install`

After that you'll need to generate an artisan key for the project which you can do by using

`php artisan key:generate`

After the key is generated, start by copying your .env.example to a .env file

`cp .env.example .env`

Which after that you need to change your database settings. It should be fine to use whatever the example file contains:

```
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=bedieningenprofiel_laravel
DB_USERNAME=root
DB_PASSWORD=
```

Then you should be able to migrate the database.

`php artisan migrate`

Use `php artisan migrate:fresh --seed` to seed the database with fake data.