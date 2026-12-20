# Apple Service (`omnia.apple_service`)

Omnia provides shared Apple integrations through `AppleServiceBase` and `AppleAuthControllerBase`, covering **Apple
Wallet** (`.pkpass` signing and HTTP/2 APNs push updates) and **Sign in with Apple**.

## Prerequisite

1. Enable the Apple integration in **Omnia > Omnia Settings** (`/admin/omnia/settings`) and enter your **Apple Team
   ID**.
2. If using Apple Wallet, store your Pass Type ID `.p12` (for signing passes) and `.pem` (for APNs push updates)
   certificates securely outside the web root.

> [!CAUTION]
> Never commit Apple Pass Type ID certificates (`.p12` / `.pem`) or their passwords to version control.

## Step 1: Subclass `AppleServiceBase`

Extend `AppleServiceBase` in your module and inherit the service definition from `omnia.apple_service`:

```yaml
# my_module.services.yml
services:
  my_module.apple_service:
    class: Drupal\my_module\Service\MyAppleService
    parent: omnia.apple_service
```

## Apple Wallet

### Building and Serving a `.pkpass` File

Assemble your `pass.json` payload array and image map in your subclass, then call `createPass()` to get the signed
binary `.pkpass` data:

```php
namespace Drupal\my_module\Service;

use Drupal\omnia\Service\AppleServiceBase;

class MyAppleService extends AppleServiceBase {

  public function generateUserPass(string $serial, string $cardNumber): ?string {
    $passData = [
      'formatVersion' => 1,
      'passTypeIdentifier' => 'my.pass.type.identifier',
      'serialNumber' => $serial,
      'teamIdentifier' => 'MYTEAMID',
      'organizationName' => 'My Organisation',
      'description' => 'My Pass',
      'generic' => [
        'primaryFields' => [
          ['key' => 'name', 'label' => 'Card Number', 'value' => $cardNumber],
        ],
      ],
    ];

    $images = [
      'icon.png' => '/path/to/icon.png',
      'logo.png' => '/path/to/logo.png',
    ];

    return $this->createPass($passData, $images, $p12Contents, $p12Password);
  }

}
```

From a Drupal controller, return the binary data with the Apple Wallet MIME type:

```php
return new Response($pkpassData, 200, [
  'Content-Type' => 'application/vnd.apple.pkpass',
  'Content-Disposition' => 'attachment; filename="pass.pkpass"',
]);
```

### Pushing Live Pass Updates via APNs

Whenever a user's pass changes, call `sendUpdateNotification()` with each registered device's push token. Omnia writes
the PEM certificate to a temporary file, sends the HTTP/2 push to Apple's APNs endpoint, logs any error response, and
always cleans up the temporary certificate file afterward.

## Sign in with Apple

Omnia handles Apple's `form_post` callback, stateless HMAC state verification, 24-hour cached Apple JWKS public-key
verification (with automatic refresh on key rotation), and first-login name extraction via `AppleAuthControllerBase`.

### 1. Build a Stateless Signed `state` & Authorisation URL

Because Apple submits its callback via a cross-site `POST` (`response_mode=form_post`), browsers do not send
`SameSite=Lax` session cookies on the callback request. Instead of storing state in the session,
`AppleAuthControllerBase`verifies a base64url-encoded, HMAC-SHA256-signed JSON payload containing a `ts` timestamp
(valid for **15 minutes**):

```php
use Drupal\Core\Site\Settings;

$json = json_encode([
  'ts' => time(),
  'intent' => 'login', // Any custom context you need in the callback
]);
$signature = hash_hmac('sha256', $json, Settings::getHashSalt());
$state = rtrim(strtr(base64_encode("$json.$signature"), '+/', '-_'), '=');
```

Expose a helper on your `AppleServiceBase` subclass calling `parent::getAuthURL()`:

```php
public function getLoginUrl(string $state): string {
  return parent::getAuthURL(
    clientID: $this->mySettings->getAppleClientId(),
    redirectURI: Url::fromRoute('my_module.apple_auth_callback', [], ['absolute' => TRUE])->toString(),
    state: $state,
  );
}
```

### 2. Create the Callback Controller & `POST` Route

Extend `AppleAuthControllerBase` and implement your Service ID (`getClientID()`) and success/failure handlers:

```php
namespace Drupal\my_module\Controller;

use Drupal\Core\StringTranslation\TranslatableMarkup;
use Drupal\Core\Url;
use Drupal\omnia\Controller\AppleAuthControllerBase;
use Symfony\Component\HttpFoundation\RedirectResponse;
use Symfony\Component\HttpFoundation\Request;

class MyAppleAuthController extends AppleAuthControllerBase {

  protected function getClientID(): string {
    return $this->mySettings->getAppleClientId();
  }

  protected function getRedirectURI(Request $request): string {
    return Url::fromRoute('my_module.apple_auth_callback', [], ['absolute' => TRUE])->toString();
  }

  protected function onAppleAuthSuccess(
    TranslatableMarkup|string $email,
    array $payload,
    ?array $stateData,
    Request $request,
  ): RedirectResponse {
    // $email is lowercase and verified.
    // On a user's first sign-in, $payload['given_name'] and $payload['family_name'] are populated if provided by Apple.
    return $this->redirect('my_module.dashboard');
  }

  protected function onAppleAuthFailure(
    TranslatableMarkup|string $errorMessage,
    ?array $stateData,
    Request $request,
  ): RedirectResponse {
    $this->messenger()->addError($errorMessage);
    return $this->redirect('my_module.login');
  }

}
```

Register the callback route in `my_module.routing.yml` (note `methods: [ POST ]` for Apple's `form_post` response mode):

```yaml
my_module.apple_auth_callback:
  path: '/my-module/auth/apple/callback'
  defaults:
    _controller: '\Drupal\my_module\Controller\MyAppleAuthController::callback'
  requirements:
    _access: 'TRUE'
  methods: [ POST ]
```

<!-- api-ref
Drupal\omnia\Service\AppleServiceBase | .pkpass signing, HTTP/2 APNs update notifications, and Sign in with Apple OAuth URLs
Drupal\omnia\Controller\AppleAuthControllerBase | Base controller for Sign in with Apple callback & JWKS verification
-->
