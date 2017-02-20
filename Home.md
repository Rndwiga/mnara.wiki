Introduction
============
Mnara brings a simple **user management** package with light-weight role-based (ACL) to Laravel.

The package heavily borrows from the following projects:

1. [**Shinobi**](https://github.com/caffeinated/shinobi)
1. [**Watchtower**](https://github.com/SmarchSoftware/watchtower)

The package follows the FIG standards [**PSR-1**](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-1-basic-coding-standard.md), [**PSR-2**](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-2-coding-style-guide.md), and [**PSR-4**](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-4-autoloader.md) to ensure a high level of interoperability between shared PHP code. At the moment the package is **not unit tested**, but is planned to be covered later down the road.

[![Author](http://img.shields.io/badge/author-Raphael_Ndwiga-blue.svg?style=flat-square)](https://caffeinated.ninja)
[![Source](http://img.shields.io/badge/source-tyondo/mnara-blue.svg?style=flat-square)](https://github.com/caffeinated/shinobi)
[![License](http://img.shields.io/badge/license-MIT-brightgreen.svg?style=flat-square)](https://tldrlegal.com/license/mit-license)

Features
--------
Mnara brings support for the following ACL (Access Control List):

- Every user can have zero or more roles.
- Every role can have zero or more permissions.

Permissions are then inherited to the user through the user's assigned roles. 

Other features include:

- It supports adding, editing and deleting of existing users
- Adding, editing and deletion of roles
- Assigning and removing of permission to users
- Adding, editing and deletion of permissions
- Assigning and removing of permissions to roles

