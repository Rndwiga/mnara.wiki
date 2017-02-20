The best way to install the package is through the terminal via Composer itself:

```
composer require tyondo/mnara
```
Note:: for nightly releases run
```
composer require gufy/cpanel-whm:dev-master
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
'Mnara' => Tyondo\Mnara\Facades\MnaraFacade::class,
```
The package ships with it two(2) route Middleware. You don't need to take action with them since they are auto-loaded.

To use the Middleware, just add `roleMnara` or `permissionMnara` to the route you need them to protect

routeMiddleware
--------------------
```php
 'role_mnara' => \Tyondo\Mnara\Middleware\UserHasRole::class,
 'permission_mnara' => \Tyondo\Mnara\Middleware\UserHasPermission::class,
```
Authorization
--------------------
If you using Mnara on a fresh laravel installation, you need to run the authentication scaffolding. If not skip this step
```php
php artisan make:auth
```
Configuration Files
----------
Mnara is a highly configurable package that relies on configuration files for extension. It has two files:

- base configuration file for the package settings
- configuration file that handles package navigation

Publish both the configuration files using the `vendor:publish` Artisan command:

```
php artisan vendor:publish --tag=config --tag=config-menu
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

a. Default user seeder
```
php artisan db:seed --class="Tyondo\Mnara\Database\seeds\DefaultUser"
```
b. Default permissions and roles seeder
```
php artisan db:seed --class="Tyondo\Mnara\Database\seeds\MnaraTableSeeder"
```
If your user table already has data, run the second **(option 2)** only. The seeder assumes that the first user with id of 1 is the administrator. Hence, it gives that user the root privileges (all-access)

## Error Resolution
If upon running  `php artisan migrate` you ran to the error below:
````
SQLSTATE[42000]: Syntax error or access violation: 1071 Specified key was too long; max key length is 767 bytes (SQL: alter table `users
  ` add unique `users_email_unique`(`email`))
````
add the following lines to your `app\Providers\AppServiceProvider.php` file

````
use Illuminate\Support\Facades\Schema;
in the boot function() add Schema::defaultStringLength(191);
````
Using your favourite mysql tool, navigate to the connected database and drop the created table. Thereafter re-run the migration
#####Example AppServiceProvider file


```php
<?php

namespace App\Providers;

use Illuminate\Support\ServiceProvider;
use Illuminate\Support\Facades\Schema;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Bootstrap any application services.
     *
     * @return void
     */
    public function boot()
    {
        Schema::defaultStringLength(191);
    }

    /**
     * Register any application services.
     *
     * @return void
     */
    public function register()
    {
        //
    }
}


```