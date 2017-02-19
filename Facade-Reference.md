The Caffeinated Shinobi package comes with a handy Facade to make checking for roles and permissions easy within your code.

- [`Shinobi::can($permissions)`](#shinobicanpermissions)
- [`Shinobi::canAtLeast($permissions)`](#shinobicanatleastpermissions)
- [`Shinobi::isRole($role)`](#shinobiisrolerole)

## Shinobi::can($permissions)
Checks if the current user can perform the provided permissions.

### Parameters
- `$permissions` (array or string) Permission(s) to check for. *Required*.

### Returns
`Boolean`

### Example
```php
if (Shinobi::can('create.blog.post')) {
    // Do whatever
}
```

```php
if (Shinobi::can(['access.admin', 'create.blog.post'])) {
    // Do whatever
}
```

## Shinobi::canAtLeast($permissions)
Checks if the current user can at least perform *one* of the provided permissions.

### Parameters
- `$permissions` (array) Permissions to check for. *Required*.

### Returns
`Boolean`

### Example
```php
if (Shinobi::canAtLeast(['edit.blog.post', 'create.blog.post'])) {
    // Can at least do one of the tasks
}
```

## Shinobi::isRole($role)
Checks if the current user has the given role.

### Parameters
- `$role` (string) Role (slug) to check for. *Required*.

### Returns
`Boolean`

### Example
```php
if (Shinobi::isRole('admin')) {
    // Do whatever
}
```