Panther methods :

regarde si un sélécteur est existant ou non.
```
$this->assertSelectorIsEnabled('#planning')
```

regarde si un selecteur contient un text
```
$this->assertSelectorTextContains('#planning > div > table > tbody > tr:nth-child(7) > td.bg-primary.text-white', 'Samus B1');
```


LoginTrait to connect
```
<?php

declare(strict_types=1);

namespace App\Tests\Functional;

use App\Entity\User;
use App\Repository\UserRepository;
use Symfony\Component\BrowserKit\Cookie;
use Symfony\Component\HttpFoundation\Session\Session;
use Symfony\Component\HttpFoundation\Session\Storage\MockFileSessionStorageFactory;
use Symfony\Component\Panther\Client as PantherClient;
use Symfony\Component\Security\Core\Authentication\Token\UsernamePasswordToken;

trait LoginTrait
{
    /**
     * @return $this
     */
    public function logInUser(
        string $email,
        PantherClient $client
    ): self {
        /** @var UserRepository $userRepository */
        $userRepository = $this->getContainer()->get(UserRepository::class);
        /** @var User $user */
        $user = $userRepository->findOneBy(['email' => $email]);

        // Make a single request to avoid 'Invalid cookie domain' error when attempting to
        // set a cookie to the uninitialised web driver. The path does not matter for this
        $client->request('GET', '/');

        /** @var MockFileSessionStorageFactory $mockFileFactory */
        $mockFileFactory = $this->getContainer()->get('session.storage.factory.mock_file');

        $sessionStorage = $mockFileFactory->createStorage(null);

        $session = new Session($sessionStorage);
        $token = new UsernamePasswordToken($user, 'main', $user->getRoles());
        $session->set('_security_'.'main', serialize($token));
        $session->save();

        $cookie = new Cookie($session->getName(), $session->getId());
        $client->getCookieJar()->set($cookie);

        return $this;
    }
}
```
SecurityTest
```
<?php

declare(strict_types=1);

namespace App\Tests\Functional;

use Facebook\WebDriver\WebDriverBy;
use Hautelook\AliceBundle\PhpUnit\RefreshDatabaseTrait;
use Symfony\Component\Panther\Client as PantherClient;
use Symfony\Component\Panther\PantherTestCase;

class SecurityTest extends PantherTestCase
{
    use LoginTrait;
    use RefreshDatabaseTrait;

    public function testAccessNavigation(): void
    {
        $client = static::createPantherClient([], [], ['capabilities' => ['acceptInsecureCerts' => true]]);

        $this->logInUser('madasilva@omnilog.fr', $client);

        $crawler = $client->request('GET', '/planning');

        $this->assertSelectorTextContains('.navbar-brand', 'Flex Office');
    }

//    public static function adminLogin(PantherClient $client): void
//    {
//        $crawler = $client->request('GET', '/login');
//
//        $crawler->findElement(WebDriverBy::id('inputEmail'))->sendKeys('tcholley@omnilog.fr');
//        $crawler->findElement(WebDriverBy::id('inputPassword'))->sendKeys('x68dz70U2P8PyZlpGboaYnCyYtSvaqxS');
//
//        $crawler->findElement(WebDriverBy::name('connexion'))->click();
//    }
}
```

PlanningTest
```
<?php

declare(strict_types=1);

namespace App\Tests\Functional;

use Facebook\WebDriver\WebDriverBy;
use Hautelook\AliceBundle\PhpUnit\RefreshDatabaseTrait;
use Symfony\Component\Panther\PantherTestCase;

class PlanningTest extends PantherTestCase
{
    use LoginTrait;
    use RefreshDatabaseTrait;

    public function testPlanningAsRequest(): void
    {
        $client = static::createPantherClient([], [], ['capabilities' => ['acceptInsecureCerts' => true]]);

        $this->logInUser('madasilva@omnilog.fr', $client);

        $crawler = $client->request('GET', '/planning');

        $this->assertSelectorIsEnabled('#planning');
        $this->assertSelectorTextContains('#planning > div > table > tbody > tr:nth-child(7) > td.bg-primary.text-white', 'Samus B1');
        $this->assertSelectorTextContains('#planning > div > table > tbody > tr:nth-child(1) > th', 'Marco Da Silva');

        $crawler->findElement(WebDriverBy::xpath('//*[@id="planning"]/div/table/tbody/tr[1]/td[1]'))->click();
        // $this->assertSelectorTextContains('#exampleModalLabel', 'Réservation');
        // $client->waitForElementToContain('#exampleModalLabel', 'Réservation');
        // $client->waitForVisibility('#user_request_form_room', 3);
    }
}
```
