# Laravel on Linux

How to install everything you need to develop with [Laravel](https://laravel.com/) on Ubuntu or another Debian-based system.

You will install PHP 8.2 or later, Composer, Node.js with npm, Apache and MySQL.

## 1. Apache, MySQL and PHP

```bash
sudo apt install apache2
sudo apt install mysql-server
sudo apt install php-pear php-fpm php-dev php-zip php-curl php-xmlrpc php-gd php-mysql php-mbstring php-xml libapache2-mod-php
sudo service apache2 restart
```

Check that they work:

- open <http://localhost/>: you should see Apache's welcome page;
- run `php -v`: you should see the PHP version.

## 2. Composer

```bash
curl -sS https://getcomposer.org/installer | php
sudo mv composer.phar /usr/local/bin/composer
composer --version
```

## 3. Node.js and npm

```bash
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt install -y nodejs
node -v
npm -v
```

## 4. The Laravel installer

```bash
composer global require laravel/installer
```

Find out where Composer puts its executables:

```bash
composer global config bin-dir --absolute
```

On Ubuntu 24.04 it is `~/.config/composer/vendor/bin`. Add that folder to your `PATH` in `~/.bashrc` or `~/.zshrc`:

```bash
export PATH="$PATH:$HOME/.config/composer/vendor/bin"
```

Then reload the file:

```bash
source ~/.bashrc    # or: source ~/.zshrc
```

## 5. Create a project

```bash
laravel new project-name
```

Or with Composer alone:

```bash
composer create-project --prefer-dist laravel/laravel project-name
```

## 6. Start the development server

```bash
cd project-name
php artisan serve
```

The application is now at <http://localhost:8000>.

## Starting from an existing project

From the project folder:

```bash
composer install
cp .env.example .env
php artisan key:generate
```

Write the database user and password in `.env`, then create the tables:

```bash
php artisan migrate
```
