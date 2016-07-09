## Roles

- admin
- editor
- translator
- NULL|none|user

## Role management

Roles of admins, editors and translators are managed in console. So only server admins can add website admins.

For example, set user 23 as admin:

```shell
php artisan user:role 23 admin
```