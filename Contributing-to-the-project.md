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


## Pull Requests
To enable us to quickly review and accept your pull requests, always create one pull request per issue and link the issue in the pull request. Never merge multiple requests in one unless they have the same root cause. Keep code changes as small as possible. Avoid pure formatting changes to code that has not been modified otherwise. Pull requests should contain tests whenever possible.
