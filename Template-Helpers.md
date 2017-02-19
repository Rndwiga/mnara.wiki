Shinobi comes bundled with custom template methods to easily check for permissions and roles from within your view files for *both* Blade and Twig.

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

### Twig
```html
{% can('create.blog.post') %}
    Do whatever
{% else %}
    Do something else
{% endcan %}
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

### Twig
```html
{% canatleast(['edit.blog.post', 'create.blog.post']) %}
    Do whatever
{% else %}
    Do something else
{% endcanatleast %}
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

### Twig
```html
{% role('admin') %}
    Do whatever
{% else %}
    Do something else
{% endrole %}
```