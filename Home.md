A port of phpIP from Zend Framework 1 to Laravel has begun here. It includes login functionality and a completely functional matter list page. It's lighting fast!

To use it, you need to apply the database update script in `/doc/scripts` to an existing `phpip` schema (the original or a copy - the changes are minor).

Create an `.env` file with your database credentials (tailor the provided `.env.example` file).

Logins are based on the `email` and `password` fields in the `actor` table. Authorizations will be implemented through the `default_role` field of the users - set this field to "DBA" to get full permissions in the future.

The passwords are hashed with _bcrypt_ instead of _md5_, and don't use salt. So you need to change all the md5+salt passwords to _bcrypt_ ones. You can use the password reset functionality.
