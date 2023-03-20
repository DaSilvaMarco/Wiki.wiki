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

debug twig (access to all filters)
```bash
php bin/console debug:twig
```

debug autowiring (to see all services)
```bash
php bin/console debug:autowiring
```

clear symfony cache
```bash
php bin/console cache:pool:clear cache.app
```

To see bundle keys config
```bash
php bin/console debug:config NAMEOFBUNDLE
```

To see bundle config examples
```bash
php bin/console config:dump NAMEOFBUNDLE
```

php bin/console config:dump twig

PHP/SYMFONY

remake the database
```bash
bin/console doctrine:database:drop --force
bin/console doctrine:database:create
bin/console doctrine:migrations:migrate
bin/console hautelook:fixtures:load -n
```

how to use a somethingUtils
```php
AssociationField::new('tags')->formatValue(fn ($value, Room $entity) => CollectionUtils::toString($entity->getTags())
```

```php

class CollectionUtils
{
    /**
     * @param Collection<array-key, mixed> $collection
     */
    public static function toString(Collection $collection, string $separator = ', '): string
    {
        $tagNames = $collection->map(fn (Tag $tag): string => $tag->__toString());

        return implode($separator, $tagNames->toArray());
    }
}
```

how to bypass the extends interface : create a private var and put it in the __construct
```php

    private UrlGeneratorInterface $urlGenerator;

    public function __construct(UrlGeneratorInterface $urlGenerator)
    {
        $this->urlGenerator = $urlGenerator;
    }

```

Php trait
```php
trait TaggableEntityTrait
{
    /** @var Collection<array-key, Tag> */
    #[ORM\ManyToMany(targetEntity: Tag::class)]
    private Collection $tags;

    /**
     * @return Collection<int, Tag>
     */
    public function getTags(): Collection
    {
        return $this->tags;
    }

    public function addTag(Tag $tag): self
    {
        if (!$this->tags->contains($tag)) {
            $this->tags->add($tag);
        }

        return $this;
    }

    public function removeTag(Tag $tag): self
    {
        $this->tags->removeElement($tag);

        return $this;
    }
}
```

use the trait to import methods
```php
class Entity
{
    use IdentifiableEntityTrait;
    use TaggableEntityTrait;
```



