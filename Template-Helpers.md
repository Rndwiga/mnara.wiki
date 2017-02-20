Mnara comes bundled with custom template methods to easily check for permissions and roles from within your view files for Blade.

can($permissions)
-----------------

### Blade
```html
@can('create.blog.post')
    Do whatever
@else
    Do something else
@endcan
```

canatleast($permissions)
------------------------

### Blade
```html
@canatleast(['edit.blog.post', 'create.blog.post'])
    Do whatever
@else
    Do something else
@endcanatleast
```

role($role)
-----------
### Blade
```html
@role('admin')
    Do whatever
@else
    Do something else
@endrole
```
