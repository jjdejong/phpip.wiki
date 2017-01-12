A Laravel port has begun here. It includes login functionality and the matter list page. To use it, you need to apply the database update script in /doc/scripts to an existing phpip schema (the original or a copy - the changes are minor).

Create an .env field with your database credentials (tailor the provided .env.example file).

Logins are based on the email and password fields in the actor table. The passwords are hashed with bcrypt instead of md5, and don't use salt. So you need to change all the md5+salt passwords to bcrypt. You can use the password reset functionality.
