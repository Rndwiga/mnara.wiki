Begin by installing the package through Composer. The best way to do this is through your terminal via Composer itself:

```
composer require caffeinated/shinobi
```

Once this operation is complete, simply add the service provider to your project's `config/app.php` file and run the provided migrations against your database.

Service Provider
----------------
```php
Caffeinated\Shinobi\ShinobiServiceProvider::class,
```

Facade
------
```php
'Shinobi' => Caffeinated\Shinobi\Facades\Shinobi::class,
```

Then open the Kernel.php file in app\Http\Kernel.php and add this to user it as middleware : 

routeMiddleware
--------------------
```php
 'roleshinobi' => \Caffeinated\Shinobi\Middleware\UserHasRole::class,
 'permissionshinobi' => \Caffeinated\Shinobi\Middleware\UserHasPermission::class,
```
Migrations
----------
You'll need to run the provided migrations against your database. Publish the migration files using the `vendor:publish` Artisan command and run `migrate`:

```
php artisan vendor:publish --provider="Caffeinated\Shinobi\ShinobiServiceProvider"
php artisan migrate
```