The following methods will become available from your User model.

- [`isRole($roleSlug)`](#isroleroleslug)
- [`can($permission)`](#canpermission)
- [`assignRole($roleId)`](#assignroleroleid)
- [`revokeRole($roleId)`](#revokeroleroleid)
- [`revokeAllRoles()`](#revokeallroles)
- [`syncRoles([$roleIds])`](#syncrolesroleids)

isRole($roleSlug)
-------------
Checks if the user is under the given role.

```php
Auth::user()->isRole('administrator');
```

You may also use magic methods:

```php
Auth::user()->isAdministrator();
```

can($permission)
----------------
Checks if the user has the given permission(s). You may pass either a string or an array of permissions to check for. In the case of an array, ALL permissions must be accountable for in order for this to return `true`.

```php
Auth::user()->can('access.admin');
```

or

```php
Auth::user()->can(['access.admin', 'view.users']);
```

assignRole($roleId)
-------------------
Assign the given role to the user.

```php
Auth::user()->assignRole(1);
```

revokeRole($roleId)
-------------------
Revokes the given role from the user.

```php
Auth::user()->revokeRole(1);
```

revokeAllRoles()
----------------
Revokes all roles from the user.

```php
Auth::user()->revokeAllRoles();
```

syncRoles([$roleIds])
---------------------
Syncs the given roles with the user. This will revoke any roles not supplied.

```php
Auth::user()->syncRoles([1, 2, 3]);
```