# Stripe Service (`omnia.stripe_service`)

Omnia centralizes Stripe authentication, resource tagging, and webhook verification so multiple ESN modules can share a
single Stripe account and a single webhook endpoint without colliding.

## Prerequisite

Enable the Stripe integration in **Omnia > Omnia Settings** (`/admin/omnia/settings`) and enter both your **Stripe
Secret Key** and **Stripe Webhook Secret**.

## Step 1: Create Payments Tagged to Your Module

Inject `omnia.stripe_service` directly into your service or controller. Whenever you create a Stripe resource through
Omnia, pass your **module machine name**, Omnia automatically attaches `metadata['omnia_module'] = 'my_module'` so
webhooks can be routed back to your module.

```php
// Example: Creating a hosted Payment Link
$paymentLink = $this->stripeService->createPaymentLink(
  prices: [
    ['price' => 'price_1NXXXXXX', 'quantity' => 1],
  ],
  module: 'my_module',
  metadata: ['order_id' => '42'],
);

// Redirect the user to $paymentLink->url
```

The same pattern applies to **PaymentIntents**, **Products**, **Prices**, **Refunds**, and **Stripe Terminal**
(connection tokens and locations).

## Step 2: Subscribe to Stripe Webhook Events

Omnia exposes a single verified webhook endpoint at `POST /omnia/stripe/webhook`. When Stripe posts an event, Omnia
verifies the signature and dispatches a `StripeWebhookEvent` keyed by the matching `StripeWebhookEventType` enum value.

Create an event subscriber in your module:

```php
namespace Drupal\my_module\EventSubscriber;

use Drupal\omnia\Event\StripeWebhookEvent;
use Drupal\omnia\Event\StripeWebhookEventType;
use Symfony\Component\EventDispatcher\EventSubscriberInterface;

class MyStripeSubscriber implements EventSubscriberInterface {

  public static function getSubscribedEvents(): array {
    return [
      StripeWebhookEventType::CheckoutSessionCompleted->value => 'onCheckoutCompleted',
    ];
  }

  public function onCheckoutCompleted(StripeWebhookEvent $event): void {
    // 1. Ignore events created by other modules
    if (!$event->isForModule('my_module')) {
      return;
    }

    // 2. Read your custom metadata and the Stripe payload object
    $orderId = $event->getMetadata('order_id');
    $session = $event->getObject();

    try {
      // Fulfill the order...
      $event->markHandled('my_module');
    }
    catch (\Throwable $e) {
      // Returning a 5xx status tells Stripe to retry the webhook
      $event->setFailure($e->getMessage(), 500);
    }
  }

}
```

Register your subscriber in `my_module.services.yml`:

```yaml
services:
  my_module.stripe_subscriber:
    class: Drupal\my_module\EventSubscriber\MyStripeSubscriber
    tags:
      - { name: event_subscriber }
```

## Step 3: Enable Events in the Stripe Dashboard

After clearing Drupal caches, visit **Omnia > Omnia Settings** (`/admin/omnia/settings`). Omnia inspects all active
event subscribers and automatically displays:

1. The exact **Webhook URL** to configure in Stripe.
2. The exact list of **Stripe events** your installed modules require.

<!-- api-ref
Drupal\omnia\Service\StripeService | Stripe API wrapper for Payment Links, PaymentIntents, Products, Prices, Refunds, and Terminal
Drupal\omnia\Controller\StripeWebhookController | Built-in /omnia/stripe/webhook controller
Drupal\omnia\Event\StripeWebhookEvent | Event object passed to webhook subscribers
Drupal\omnia\Event\StripeWebhookEventType | Enum of supported Stripe webhook event types
-->
