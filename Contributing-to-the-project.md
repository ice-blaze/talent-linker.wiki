## Running project locally
You need to have composer and vagrant installed. ([More details](https://laravel.com/docs/5.3/homestead#per-project-installation))
```
composer require laravel/homestead --dev
git clone https://github.com/ice-blaze/talent-linker.git
cd ./talent-linker
composer update
linux: php vendor/bin/homestead make
windows: vendor\\bin\\homestead make
vagrant up && vagrant ssh
```

 + If you have the `ext-curl` error do `sudo apt-get install php7.0-curl` with your php version
 + If you have the `ext-dom` error do `sudo apt-get install php-xml`
 + If you have the `ext-dom` error do `sudo apt-get install php7.0-dom` with your php version
 + If you have the `ext-mbstring` error do `sudo apt-get install php7.0-mbstring` with your php version

## Check code style before commits
There is an `pre-commit.sample` file. If you copy it in `cp pre-commit.sample ./.git/hooks/pre-commit` (Don't forget to make it executable: `chmod +x ./.git/hooks/pre-commit`) before each commit, PHP-CS-Fixer will be run and check for your code style. By default it only display you the change you have to do. But if you want it to make the changes directly, you have to change your `pre-commit` file at line 4 `DRY_RUN=false`


## Pull Requests
To enable us to quickly review and accept your pull requests, always create one pull request per issue and link the issue in the pull request. Never merge multiple requests in one unless they have the same root cause. Keep code changes as small as possible. Avoid pure formatting changes to code that has not been modified otherwise. Pull requests should contain tests whenever possible.
