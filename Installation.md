The best way to install the package is through the terminal via Composer itself:

```
composer require tyondo/mnara
```

Once this operation is complete, simply add the service provider to your project's `config/app.php` file.

Service Provider
----------------
```php
Tyondo\Mnara\MnaraServiceProvider::class,
```

Facade
------
A facade class is provided, though not required or used in the project. You can run the project without it
```php
'Mnara' => Tyondo\Mnara\MnaraFacade::class,
```
The package ships with it two(2) route Middleware. You don't need to take action with them since they are auto-loaded.

To use the Middleware, just add `roleMnara` or `permissionMnara` to the route

routeMiddleware
--------------------
```php
 'role_mnara' => \Tyondo\Mnara\Middleware\UserHasRole::class,
 'permission_mnara' => \Tyondo\Mnara\Middleware\UserHasPermission::class,
```
Migrations
----------
You'll need to run the provided migrations against your database. Publish the migration files using the `vendor:publish` Artisan command and run `migrate`:

```
php artisan vendor:publish --provider="Tyondo\Mnara\MnaraServiceProvider" --tag=migrations
php artisan migrate
```
Seeders
----------
The package comes with two database seeders. 

1. Default database seeder
```
php artisan db:seed --class="Tyondo\Mnara\Database\seeds\DefaultUser"
```
2. Default permissions and roles seeder
```
php artisan db:seed --class="Tyondo\Mnara\Database\seeds\MnaraTableSeeder"
```
If your user table already has data, run the second **(option 2)** only.

Configurations
----------
Mnara is a highly configurable package that relies on configuration files for extension. It has two files:

- base configuration file for the package settings
- configuration file that handles package navigation

Publish the configuration files using the `vendor:publish` Artisan command:

```
php artisan vendor:publish --tag=config
php artisan vendor:publish --tag=config-menu
```
