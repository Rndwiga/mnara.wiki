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

To use the Middleware, just add `roleMnara` or `permissionMnara` to the route you need them to protect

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

a. Default user seeder
```
php artisan db:seed --class="Tyondo\Mnara\Database\seeds\DefaultUser"
```
b. Default permissions and roles seeder
```
php artisan db:seed --class="Tyondo\Mnara\Database\seeds\MnaraTableSeeder"
```
If your user table already has data, run the second **(option 2)** only.

Configuration Files
----------
Mnara is a highly configurable package that relies on configuration files for extension. It has two files:

- base configuration file for the package settings
- configuration file that handles package navigation

Publish both the configuration files using the `vendor:publish` Artisan command:

```
php artisan vendor:publish --tag=config
php artisan vendor:publish --tag=config-menu
```
User Model
----------
Mnara ships a user model that can be used for authentication, role and permission management.

To use it, in the file `app/auth.php` change the User Providers list from:

````
    'providers' => [
        'users' => [
            'driver' => 'eloquent',
            'model' => App\User::class,
        ],
     ]
````
to
````
    'providers' => [
        'users' => [
            'driver' => 'eloquent',
            'model' => Tyondo\Mnara\Models\User::class,
        ],
     ]
````

However if you prefer to use your user model, you need to import the `MnaraTrait`
````
use Tyondo\Mnara\Traits\MnaraTrait;
````
and
````
use MnaraTrait;
````
so that the file looks like
````
use Illuminate\Notifications\Notifiable;
use Illuminate\Foundation\Auth\User as Authenticatable;

use Tyondo\Mnara\Traits\MnaraTrait;

class User extends Authenticatable
{
    use Notifiable;
    use MnaraTrait;
 }
````