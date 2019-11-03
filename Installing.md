The back-end for operating is a web server (Apache, PHP, MySQL, and a virtual host setup pointing to the `public` sub-folder...). You need MySQL version 5.7 or greater (or MariaDB 10.2 or greater), supporting virtual columns.

These instructions are provided for Ubuntu Server editions. They have been tested with 16.04 (Xenial) and 18.04 (Bionic). You may need to adapt them for other Linux distributions.

_NOTE that the user interface has only been developed and tested with FireFox in mind. It is likely that there will be artifacts if you use Internet Explorer. We do not envisage improving support for IE ourselves, since we only use FireFox._

# 1. Installing the required packages #

Make sure your software is up to date and you have the universe repository enabled. In a console, type:
```
sudo add-apt-repository universe
sudo apt update
sudo apt upgrade
```

## 1.1. Apache, PHP and MySQL #

Install these as follows:
    
  * In a console, type:

```
sudo apt install lamp-server^ php7.2-simplexml
```

  * Enable mod\_rewrite in Apache:

```
sudo a2enmod rewrite
```

## 1.2. phpIP #

The code goes in folder <font color='blue'>/var/www/html/phpip-v2</font>.

Install it via Git. You may need to install Git first:
```
sudo apt install git-core
```

* Clone the `phpip-v2` Git repository to a folder, say `phpip-v2`.
* Install [composer](https://getcomposer.org/), then run `composer install` in the `phpip-v2` folder.
* Create an `.env` file with your database credentials (copy and tailor the provided `.env.example` file).
* Run `php artisan key:generate; php artisan config:clear` (a command-line php is required).

# 2. Configuring #

## 2.1 Quick start and check #

The tool is now accessible by pointing your browser to:
`http://<your server>/phpip-v2/public`

You should see a login screen. You won't get past that, because no tables or users have been installed yet in MySQL.

## 2.2 Virtual host in Apache #

This is maybe the most complex configuration section.

  * In the console, type:
```
sudo nano /etc/apache2/sites-enabled/phpip.conf
```
  * Paste the following in nano's edit window:
```
<VirtualHost *:80>
    ServerName phpip.local
    DocumentRoot /var/www/html/phpip-v2/public
    ErrorLog /var/log/phpip-apache2/error.log
    CustomLog /var/log/apache2/phpip-access.log combined
</VirtualHost>
<Directory /var/www/html/phpip-v2/public>
    Options Indexes MultiViews FollowSymLinks
    DirectoryIndex index.php
    AllowOverride All
    Order allow,deny
    Allow from all
</Directory>
```

  * Save and reload Apache:
```
sudo service apache2 reload
```

You then need to create a DNS entry mapping name "phpip.local", i.e. the value of parameter **ServerName** in the above **VirtualHost** definition, to the IP address of your server. If this is obscure to you, the simplest is to add the following line in the "hosts" file of the workstations that will access phpIP:
```
<your server's IP address>    phpip.local
```

On Windows workstations, the "hosts" file is usually in:
<font color='blue'>c:\windows\system32\drivers\etc\hosts</font>

On Macs and Linux workstations, it is located in <font color='blue'>/etc/hosts</font>.

Now point your browser to http://phpip.local.

You should see the login screen again. You still won't get past that, because you have no database yet.

# 3. Database

## 3.1 Starting a new database

* Run `php artisan migrate --seed`
This creates a blank database with basic configuration. You're ready to go with the credentials phpipuser/changeme.

* For adding sample data, run further `php artisan db:seed --class=SampleSeeder`.
the provided `.env.example` file for starting (adapt it according to your needs and later database settings):

## 3.2 Migrating an existing v1 installation

### Migrate the v1 database

* Copy the `phpip` MySQL schema to a new one (say `phpipv2`).
* Upgrade the `phpipv2` schema with the script provided in `/database/migrations/sql`.
* Apply further updates to the tables by running the "xxx_update_tables.php" migration scripts - to do this, go in the `/database/migrations` folder, move all the scripts except the "xxx_update_tables.php" scripts out of the folder, and run `php artisan migrate`from the root folder. You may want to restore the `/database/migrations` folder to its original state afterwards for pulling later updates without confusing git.

### Migrate the passwords

You need to update the `password` field of your users. Logins are based on the `login` and `password` fields in the `actor` table only (they are no longer replicated in the MySQL users table). Authorizations will be implemented through the `default_role` field of the users.

The passwords are hashed with _bcrypt_ instead of _md5_, and don't use a user-provided salt. So you need to change all the md5+salt passwords of v1 to _bcrypt_ ones. 

* **Using the password reset functionality of the UI:** make sure your users have emails and configure your mail service in the `.env` file. If you have no mail service, set `MAIL_DRIVER=log`. In the login screen, use the "Reset password" function. A reset mail will be sent with a link to change the password. If you have no mail service the reset mail body is logged in `/storage/logs/<latest file>`. Copy the reset link you find there in your browser, and you're done.
* **Or changing the password hashes manually** in the `actor` table with a bcrypt hash. You can generate a bcrypt hash using the command `php -r 'echo password_hash("your password",PASSWORD_BCRYPT) . "\n";'`.

To fire a quick test, run `php artisan serve`, and point your browser to http://localhost:8000.

## 3.3 Upgrading
The software is under development, so many changes can occur. To stay up to date, dont forget to regularly pull the new commits by running:
* `git pull` and
* `composer install`

The database structure may be updated too, so you need to apply the new migration scripts in `database/migrations`. If you have installed phpIP initially with the migration scripts, just run `php artisan migrate`, which will apply the latest scripts. If you have migrated from v1, you need to manually apply the "xxx_update_tables" migration scripts as explained in the third bullet of "Migrating an existing v1 installation" (you don't need to move the already executed scripts, because the migration process logs them and will only execute each script once, in the order of the time stamps).
