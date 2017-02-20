The Caffeinated Shinobi package comes with a handy Facade to make checking for roles and permissions easy within your code.

- [`Mnara::can($permissions)`](#mnaracanpermissions)
- [`Mnara::canAtLeast($permissions)`](#mnaracanatleastpermissions)
- [`Mnara::isRole($role)`](#mnaraisrolerole)

## Mnara::can($permissions)
Checks if the current user can perform the provided permissions.

### Parameters
- `$permissions` (array or string) Permission(s) to check for. *Required*.

### Returns
`Boolean`

### Example
```php
if (Mnara::can('create.blog.post')) {
    // Do whatever
}
```

```php
if (Mnara::can(['access.admin', 'create.blog.post'])) {
    // Do whatever
}
```

## Mnara::canAtLeast($permissions)
Checks if the current user can at least perform *one* of the provided permissions.

### Parameters
- `$permissions` (array) Permissions to check for. *Required*.

### Returns
`Boolean`

### Example
```php
if (Mnara::canAtLeast(['edit.blog.post', 'create.blog.post'])) {
    // Can at least do one of the tasks
}
```

## Mnara::isRole($role)
Checks if the current user has the given role.

### Parameters
- `$role` (string) Role (slug) to check for. *Required*.

### Returns
`Boolean`

### Example
```php
if (Mnara::isRole('admin')) {
    // Do whatever
}
```