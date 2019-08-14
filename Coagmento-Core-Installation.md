### OSX and Linux ###
#### Setting up the Environment ####
Coagmento is built on top of the PHP framework [Laravel](http://laravel.com/). Before setting up Coagmento, make sure your environment meets the server requirements of Laravel. You do not need to use their Homestead virtual machine (nor have we tried it). Just make sure you have PHP of at least version 5.5.9 and a relational database server (we recommend MySQL). Additionally, the Apache local web server can be used in place of the Laravel development server. 

For Ubuntu 14.04, DigitalOcean has a [great article](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu-14-04) on installing Apache, PHP, and MySQL.

For OSX, we recommend installing [MAMP](https://www.mamp.info/en/).

#### Install Composer ####
Composer, the PHP package manager, is used to automatically fetch dependencies. The full documentation is located on [Composer's website](https://getcomposer.org/). Copied from their instructions, you can simply run the following in the terminal:
```
curl -sS https://getcomposer.org/installer | php
```

This will create the composer.phar script in the current directory. The composer.phar file is the main composer script. We recommend that it is moved to /usr/local/bin so it can be run from any directory and renamed to just 'composer' for simplicity. The rest of the instructions will assume you've done this. This can be done by running:
```
sudo mv composer.phar /usr/local/bin/composer
```

Verify that composer is installed by running `composer` in the terminal.

#### Setting up Coagmento ####
Now that your environment is ready, get a copy of the Coagmento repository. You can download a zip file or if you have `git` installed you can run the following:

```
git clone git@github.com:InfoSeeking/Coagmento.git

or try

git clone https://github.com/InfoSeeking/Coagmento.git

```

This will create the Coagmento directory with the source code. Now, we need to install the dependencies with composer as follows:

```
cd Coagmento/core
composer install
```

After this runs, all of the project dependencies should be installed. Depending on your PHP installation, the graphics extension [gd](http://php.net/manual/en/book.image.php) may not be enabled, producing an error. The gd library can be easily enabled by modifying the php.ini configuration file. After it's enabled `composer install` should run without producing errors.

Now we need to tell Laravel about your development environment. In the Coagmento/core directory, there is a [.env.example](https://github.com/InfoSeeking/Coagmento/blob/master/core/.env.example) file. Rename this file to .env (without the .example) as follows.

```
mv .env.example .env
```

The .env file ignored by git for security reasons, so it needs to be manually created on installation. Change the DB values in the .env file to match your database setup. The [Laravel environment documentation](http://laravel.com/docs/5.1#environment-configuration) has more information on configuring to match your environment.

To finalize the environment setup, you should set APP\_KEY in .env to a random 32 character string. Laravel provides a shortcut to doing this. While in the Coagmento/core directory in the terminal, run the following.
```
php artisan key:generate
```
This will automatically set the APP\_KEY in your .env file.

Lastly, we need to import the database schema for Coagmento. While in Coagmento/core, run the following.

```
php artisan migrate
```
This should create all of the necessary database tables for Coagmento.

To start creating studies with Coagmento, set up a temporary user with administrator access. run
```
php artisan initialize
```
**The login credentials are "admin@admin.com" and "admin" for email and password respectively (omit the quotes).**
For security reasons, you will want to **remove this after you create your own user** with admin access in the interface. 

Now you should be ready to go. Run
```
php artisan serve
```
To run the Laravel test server. This should say something like `Laravel development server started on http://localhost:8000/`. Go to `http://localhost:8000` in your web browser to see the Coagmento landing page.

#### Setting up Task Scheduling (optional)
The Laravel task scheduler is used for periodically fetching web page thumbnails from the thumbnail server. Refer to the [Laravel documentation](https://laravel.com/docs/5.2/scheduling) on setting up the periodic scheduler.

### Windows ###

Check the [requirements of Laravel](http://laravel.com/docs/5.1) and ensure that these are satisfied. One potential way to install PHP and MySQL is to install [XAMPP](https://www.apachefriends.org/index.html). This will install the Apache web server, PHP, and MariaDB (MySQL compatible database). Afterwards, edit your system PATH variable to add the folders containing php.exe and the mysql.exe. php.exe should be located in `C:\xampp\php` and mysql.exe should be in `C:\xampp\mysql\bin` assuming you installed xampp to `C:\xampp`.

Now, in PowerShell you should be able to run `php` and `mysql`.

Install Composer via the [Windows installer](https://getcomposer.org/download/).

Now that your environment is set up, follow the instructions for [Setting up Coagmento](#setting-up-coagmento).

### Debugging ###

The debugging log for PHP/Laravel can be found in the `core/storage/logs/laravel.log` file.  If the file gets too long, you can look at the most recent dump with a terminal command such as `tail -n 100 laravel.log`.