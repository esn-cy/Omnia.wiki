# Google Service (`omnia.google_service`)

Omnia provides shared Google integrations through `GoogleServiceBase` and `GoogleAuthControllerBase`, covering **Google
Wallet**, **Google Sheets**, and **Google OAuth 2.0 Sign-In**.

## Prerequisite

In **Omnia > Omnia Settings** (`/admin/omnia/settings`), enable the Google integration, upload your Google Cloud Service
Account `.json` key file, and enter your **Google Wallet Issuer ID** (if using Wallet).

## Step 1: Subclass `GoogleServiceBase`

Operations on `GoogleServiceBase` are `protected` so each module can encapsulate its own Wallet pass templates, Sheets
logic, and OAuth configuration.

Create a subclass in your module and inherit the service definition from `omnia.google_service`:

```yaml
# my_module.services.yml
services:
  my_module.google_service:
    class: Drupal\my_module\Service\MyGoogleService
    parent: omnia.google_service
```

## Google Wallet

### Issuing a Pass

Google Wallet separates a **Class** (the reusable pass template) from an **Object** (an individual user's pass). In your
subclass, create the class once, then issue objects and return the signed **Add to Google Wallet** link:

```php
namespace Drupal\my_module\Service;

use Drupal\omnia\Config\OmniaSettings;
use Drupal\omnia\Service\GoogleServiceBase;
use Google\Service\Walletobjects\GenericClass;
use Google\Service\Walletobjects\GenericObject;
use Google\Service\Walletobjects\LocalizedString;
use Google\Service\Walletobjects\TranslatedString;

class MyGoogleService extends GoogleServiceBase {

  public function issueUserPass(string $passCode, string $fullName): ?string {
    $issuerId = (new OmniaSettings($this->configFactory))->getGoogleIssuerID();
    $className = 'my_module_user_pass';

    // 1. Ensure the template class exists
    $classId = $this->getClass($className) ?? $this->createClass(new GenericClass([
      'id' => "$issuerId.$className",
    ]));

    // 2. Return an existing save link if this pass was already issued
    $objectName = "pass_$passCode";
    if ($existingLink = $this->getObject($objectName)) {
      return $existingLink;
    }

    // 3. Create the pass object and return the signed https://pay.google.com/gp/v/save/... link
    $object = new GenericObject([
      'id' => "$issuerId.$objectName",
      'classId' => $classId,
      'state' => 'ACTIVE',
      'header' => new LocalizedString([
        'defaultValue' => new TranslatedString([
          'language' => 'en',
          'value' => $fullName,
        ]),
      ]),
    ]);

    return $this->createObject($object);
  }

}
```

### Updating, Expiring, and Private Images

* **Updating a pass**: Call `$this->updateObject($updatedGenericObject)` whenever user details change, Google pushes the
  update to the user's device automatically.
* **Revoking/expiring a pass**: Call `$this->deleteObject($fullObjectId)` to mark the pass `EXPIRED` and clear its
  displayed modules.
* **Private images (e.g. user photos)**: Pass a Drupal file entity ID to `$this->uploadPrivateImage($fileId)` to upload
  it directly to Google Wallet and receive a `privateImageId` for your pass object.

## Google Sheets

`GoogleServiceBase::getClient()` automatically initialises the Service Account client with the `Sheets::SPREADSHEETS`
scope alongside Wallet. In your subclass, pass `$this->getClient()` directly to `Google\Service\Sheets`:

```php
use Google\Service\Sheets;
use Google\Service\Sheets\ValueRange;

public function appendRow(string $spreadsheetId, string $range, array $row): void {
  if (!$client = $this->getClient()) {
    return;
  }

  $sheets = new Sheets($client);
  $body = new ValueRange(['values' => [$row]]);
  $sheets->spreadsheets_values->append($spreadsheetId, $range, $body, [
    'valueInputOption' => 'USER_ENTERED',
  ]);
}
```

> [!NOTE]
> Remember to share the target Google Sheet with the Service Account's `client_email` (shown in Omnia Settings).

## Google OAuth 2.0 Sign-In

Omnia handles the OAuth callback, CSRF state verification, token exchange, and ID token validation (`email_verified`)
through `GoogleAuthControllerBase`.

### 1. Generate the Authorisation URL & Store CSRF State

Expose a method on your `GoogleServiceBase` subclass that calls `parent::getAuthURL()`:

```php
public function getLoginUrl(string $stateToken): string {
  return parent::getAuthURL(
    clientID: $this->mySettings->getGoogleClientId(),
    clientSecret: $this->mySettings->getGoogleClientSecret(),
    redirectURI: Url::fromRoute('my_module.google_auth_callback', [], ['absolute' => TRUE])->toString(),
    state: $stateToken,
  );
}
```

Before redirecting the user, generate a random token and store it in the Drupal session under `google_oauth_state`
(you can include any extra context keys you want passed back to your controller):

```php
$token = bin2hex(random_bytes(16));
$request->getSession()->set('google_oauth_state', [
  'token' => $token,
  'intent' => 'login',
]);

return new TrustedRedirectResponse($this->myGoogleService->getLoginUrl($token));
```

### 2. Create the Callback Controller & Route

Extend `GoogleAuthControllerBase` and implement your credentials and success/failure handlers:

```php
namespace Drupal\my_module\Controller;

use Drupal\Core\StringTranslation\TranslatableMarkup;
use Drupal\Core\Url;
use Drupal\omnia\Controller\GoogleAuthControllerBase;
use Symfony\Component\HttpFoundation\RedirectResponse;
use Symfony\Component\HttpFoundation\Request;

class MyGoogleAuthController extends GoogleAuthControllerBase {

  protected function getClientID(): string {
    return $this->mySettings->getGoogleClientId();
  }

  protected function getClientSecret(): string {
    return $this->mySettings->getGoogleClientSecret();
  }

  protected function getRedirectURI(Request $request): string {
    return Url::fromRoute('my_module.google_auth_callback', [], ['absolute' => TRUE])->toString();
  }

  protected function onGoogleAuthSuccess(
    TranslatableMarkup|string $email,
    array $payload,
    ?array $stateData,
    Request $request,
  ): RedirectResponse {
    // $email is lowercase and verified; $stateData contains the session array you stored
    return $this->redirect('my_module.dashboard');
  }

  protected function onGoogleAuthFailure(
    TranslatableMarkup|string $errorMessage,
    ?array $stateData,
    Request $request,
  ): RedirectResponse {
    $this->messenger()->addError($errorMessage);
    return $this->redirect('my_module.login');
  }

}
```

Register the `GET` callback route in `my_module.routing.yml`:

```yaml
my_module.google_auth_callback:
  path: '/my-module/auth/google/callback'
  defaults:
    _controller: '\Drupal\my_module\Controller\MyGoogleAuthController::callback'
  requirements:
    _access: 'TRUE'
```

<!-- api-ref
Drupal\omnia\Service\GoogleServiceBase | Google Wallet class/object management, JWT save links, private image uploads, Sheets client, and OAuth URLs
Drupal\omnia\Controller\GoogleAuthControllerBase | Base controller for Google OAuth 2.0 callback verification
-->
