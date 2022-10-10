Tests in html
```bash
bin/phpunit tests/Unit/ --coverage-html coverage
```

Lint
```bash
vendor/bin/php-cs-fixer fix src/
```

PhpStan
```bash
vendor/bin/phpstan analyze
```

Play fixtures
```bash
bin/console haut:fixtures:load -n
```


