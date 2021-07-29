**TODO this is obsoleted by the move to API Platform and needs to be rewritten**

In the backend, there are 3 basic types of tests:

- Unit tests without database
- Integration tests with database
- HTTP request tests / API tests

## Unit tests without database

You can use the base class `\eCamp\LibTest\PHPUnit\AbstractTestCase`.

Example:
```php
<?php

namespace eCamp\CoreTest\Entity;

use eCamp\Core\Entity\User;
use eCamp\LibTest\PHPUnit\AbstractTestCase;

class UserTest extends AbstractTestCase {

    public function testUserNonRegistered() {
        $user = new User();
        $user->setUsername('username');
        $user->setMailAddress('test@eCamp3.ch');

        $this->assertEquals(User::STATE_NONREGISTERED, $user->getState());
        $this->assertEquals(User::ROLE_GUEST, $user->getRole());
        $this->assertEquals('username', $user->getUsername());
        $this->assertEquals('test@eCamp3.ch', $user->getUntrustedMailAddress());
    }
}
```


## Integration tests with database

If you need to test something involving the database, and you cannot mock it, you can use `\eCamp\LibTest\PHPUnit\AbstractDatabaseTestCase` as base class. The tests use an in-memory SQLite database, so they don't affect your running instance of the backend.

You can access the `\Laminas\Mvc\Application` via the static class `\eCampApp`. This way you can load services and repositories.

Example:
```php
<?php

namespace eCamp\CoreTest\Service;

use eCamp\Core\Entity\User;
use eCamp\Core\Service\UserService;
use eCamp\LibTest\PHPUnit\AbstractDatabaseTestCase;

class UserServiceTest extends AbstractDatabaseTestCase {

    public function testCreateUser() {
        /** @var UserService $userService */
        $userService = \eCampApp::GetService(UserService::class);

        $user = $userService->create((object)[
            'username' => 'username',
            'mailAddress' => 'test@eCamp3.ch'
        ]);

        $this->assertEquals(User::STATE_NONREGISTERED, $user->getState());
    }
}
```

## HTTP request tests / API tests

For writing blackbox tests for whole request lifecycles, you can use the base class `\eCamp\LibTest\PHPUnit\AbstractApiControllerTestCase`.

You can trigger an http request using `$this->dispatch($url)`. The request and response can be accessed, manipulated and asserted on via `$this->getRequest()` and `$this->getResponse()`, respectively.

Example:
```php
<?php

namespace eCamp\ApiTest;

use eCamp\LibTest\PHPUnit\AbstractApiControllerTestCase;

class CategoryApiTest extends AbstractApiControllerTestCase
{

    public function testCategoryFetch() {

        $this->dispatch("/api/categories")
        $req  = $this->getRequest();
        $resp = $this->getResponse();

        $baseUrl = $req->getBaseUrl();
        $basePath = $req->getBasePath();

        $this->assertNotRedirect();
    }
}

```