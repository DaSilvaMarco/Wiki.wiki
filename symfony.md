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

Play fixtures in specific env
```bash
bin/console haut:fix:load -n --env=test
```

Play tests
```bash
bin/phpunit tests/Functionnal/PlanningTest.php
```

debug routes in symfony
```bash
php bin/console debug:route
```

#PHP/Symfony

remake the database
```bash
bin/console doctrine:database:drop --force
bin/console doctrine:database:create
bin/console doctrine:migrations:migrate
bin/console hautelook:fixtures:load -n
```


