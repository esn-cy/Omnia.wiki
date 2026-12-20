# Email Service (`omnia.email_service`)

Omnia replaces Drupal's procedural mail arrays with object-oriented, Twig-rendered HTML emails that automatically
inherit your organisation's branding and retry failed deliveries in the background.

## Step 1: Create the Twig Template

Create a Twig template inside your module's `templates/` directory (for example,
`templates/my-module-welcome-email.html.twig`).

Every email extending `EmailBase` automatically receives three base variables from Omnia Settings:
- `logo_location`
- `organisation_name`
- `footer`

```twig
<div>
  {% if logo_location %}
    <img src="{{ logo_location }}" alt="{{ organisation_name }}" width="140" />
  {% endif %}

  <p>Hi {{ user_name }},</p>
  <p>Welcome to {{ organisation_name }}! Activate your account below:</p>
  <p><a href="{{ activation_link }}">Activate Account</a></p>

  <footer>{{ footer|raw }}</footer>
</div>
```

## Step 2: Create an Email Class

Define a class extending `EmailBase` that holds your email's data and maps it to your template key:

```php
namespace Drupal\my_module\Mail;

use Drupal\omnia\Mail\EmailBase;

class WelcomeEmail extends EmailBase {

  public function __construct(
    protected string $userName,
    protected string $activationLink,
  ) {}

  public static function getKey(): string {
    return 'my_module_welcome_email';
  }

  public static function getModuleName(): string {
    return 'my_module';
  }

  public function getSubject(): string {
    return 'Welcome!';
  }

  public function getVariables(): array {
    // Use `?? ''` so Reflection-based hook_theme() registration works without invoking __construct()
    return array_merge(parent::getVariables(), [
      'user_name' => $this->userName ?? '',
      'activation_link' => $this->activationLink ?? '',
    ]);
  }

}
```

## Step 3: Wire `hook_theme()` and `hook_mail()`

In `my_module.module`, delegate both hooks to Omnia's static helpers so you never have to maintain theme variable lists
or MIME/HTML headers manually:

```php
use Drupal\my_module\Mail\WelcomeEmail;
use Drupal\omnia\Service\EmailService;

/**
 * Implements hook_theme().
 */
function my_module_theme($existing, $type, $theme, $path): array {
  return EmailService::processHookTheme([
    WelcomeEmail::class,
  ]);
}

/**
 * Implements hook_mail().
 */
function my_module_mail($key, &$message, $params): void {
  EmailService::processHookMail($message, $params);
}
```

## Step 4: Send the Email

Inject `omnia.email_service` and pass your email object to `send()`:

```php
$email = new WelcomeEmail('Jane Doe', 'https://example.com/activate');
$this->emailService->send('jane@example.com', $email);
```

### Automatic Retries on Failure

If the underlying mail transport fails, Omnia automatically places the rendered email into the `omnia_email_retry`
Drupal queue. During cron, `EmailRetryQueueWorker` retries delivery up to **3 times** with a **5-minute delay** between
attempts before logging a permanent failure to the `omnia` channel.

<!-- api-ref
Drupal\omnia\Service\EmailService | Email rendering, dispatch, retry queueing, and hook helpers
Drupal\omnia\Mail\EmailBase | Base email class pre-wired with Omnia sender & branding settings
Drupal\omnia\Mail\EmailInterface | Contract for custom email classes
Drupal\omnia\Plugin\QueueWorker\EmailRetryQueueWorker | Cron queue worker handling failed email retries
-->
