# Set up talent-linker with Laradock (**Docker**)
Requirement: you need to install [Git](https://git-scm.com/downloads) and [Docker](https://www.docker.com/community-edition#/download) before the next commands.

```
git clone --recursive https://github.com/ice-blaze/talent-linker.git
cd talent-linker
git submodule update --init --recursive # only after a checkout
cp .env.example.laradock .env
cd laradock-talent-linker
cp env-example .env
sudo docker-compose up -d nginx postgres
sudo docker-compose exec workspace bash
composer install
php artisan key:generate
php artisan migrate:refresh --seed
php artisan serve
```
go on [localhost](http://localhost)

# Set up talent-linker Homestead (**Vagrant**)

## Vagrant (MacOS, Linux and Windows)
You need to have composer and vagrant installed. ([More details](https://laravel.com/docs/5.3/homestead#per-project-installation))

### Installation
```bash
# Install homestead
composer require laravel/homestead --dev

# Clone Talent-Linker repository
git clone https://github.com/ice-blaze/talent-linker.git
cd ./talent-linker

# copy .env.example to .env and edit configure it as you want
cp .env.example .env

# Install composer requirements
composer install

# Linux / MacOS
php vendor/bin/homestead make

# Windows
vendor\\bin\\homestead make

# add testing database (if you add another 
# database in the Homestead.yaml, `vagrant reload --provision`)
composer create-testing-database

# Start Vagrant
vagrant up && vagrant ssh

# Move to the directory of the project
cd talent-linker

# Seed database
composer seed

# Add the application key
php artisan key:generate 
```
Now you are good to go on <http://localhost:8000/>

 + If you have the `ext-curl` error do `sudo apt-get install php7.0-curl` with your php version
 + If you have the `ext-dom` error do `sudo apt-get install php7.0-dom` with your php version
 + If you have the `ext-mbstring` error do `sudo apt-get install php7.0-mbstring` with your php version

## MAMP (MacOS)

1. Install MAMP : [www.mamp.info](https://www.mamp.info/en/)
2. Clone the repository in ```/Application/MAMP/htdocs``` folder
3. Install **composer**

```
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"

php -r "if (hash_file('SHA384', 'composer-setup.php') === '669656bab3166a7aff8a7506b8cb2d1c292f042046c5a994c43155c0be6190fa0355160742ab2e1c88d40d5be660b410') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"

php composer-setup.php

php -r "unlink('composer-setup.php');"

// Make it global
mv composer.phar /usr/local/bin/composer
```

4. From **.env.example**, create **.env** file in the root project and edit the configuration. Database, users, etc... (i.e. database called "linker")
5. Create with PhpMyAdmin a new database called "linker". You can access to PhpMyAdmin via MAMP default page.
6. ```composer install```

# Check code style before commits
There is an `pre-commit.sample` file. If you copy it in `cp pre-commit.sample ./.git/hooks/pre-commit` (Don't forget to make it executable: `chmod +x ./.git/hooks/pre-commit`) before each commit, PHP-CS-Fixer will be run and check for your code style. By default it only display you the change you have to do. But if you want it to make the changes directly, you have to change your `pre-commit` file at line 4 `DRY_RUN=false`


# Pull Requests
To enable us to quickly review and accept your pull requests, always create one pull request per issue and link the issue in the pull request. Never merge multiple requests in one unless they have the same root cause. Keep code changes as small as possible. Avoid pure formatting changes to code that has not been modified otherwise. Pull requests should contain tests whenever possible.
