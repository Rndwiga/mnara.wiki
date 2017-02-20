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
If you have an existing user model, you can use the bundled MnaraTrait

This trait file provides all the necessary functions to tie your users in with roles and permissions.

Example User Model
------------------

```php
<?php

namespace App;

use Illuminate\Notifications\Notifiable;
use Illuminate\Foundation\Auth\User as Authenticatable;

use Tyondo\Mnara\Traits\MnaraTrait;

class User extends Authenticatable
{
    use Notifiable;
    use MnaraTrait;
    /**
     * The database table used by the model.
     *
     * @var string
     */
    protected $table = 'users';
    /**
     * The attributes that are mass assignable.
     *
     * @var array
     */
    protected $fillable = [
        'name', 'email', 'password',
    ];

    /**
     * The attributes that should be hidden for arrays.
     *
     * @var array
     */
    protected $hidden = [
        'password', 'remember_token',
    ];


}

```