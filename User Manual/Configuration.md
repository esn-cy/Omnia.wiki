# Configuration

Omnia acts as the centralized configuration hub (`omnia.settings`) for organisation metadata, outgoing email defaults,
and third-party integrations used by dependent modules.

## 🔑 Accessing the Settings

To view and modify Omnia settings, your user account must have the `manage omnia settings` permission.

1. Log in to your Drupal administration dashboard.
2. Navigate to **Omnia > Omnia Settings** (or go directly to `/admin/omnia/settings`).

## ⚙️ Settings Overview

### Enable / Disable Integrations

Globally toggle integrations on or off:

* **Enable Stripe Integration**
* **Enable Google Integration**
* **Enable Apple Integration**

Enabling an integration expands its configuration section and marks its required fields accordingly.

### Organisation Settings

Configure your core ESN organisation details (fetched from the ESN Accounts API):

* **National Organisation Name**: Select your National Organisation.
* **Enable Section Mode**: Check this if you are configuring Omnia for a specific local section rather than the whole
  national organisation.
* **Section Name**: Appears when Section Mode is enabled; select your Section from the dropdown.

On save, Omnia automatically stores the selected organisation's ID, name, and remote logo URL for use across modules
(such as email templates).

### Email Settings

Configure defaults used by `omnia.email_service` and `EmailBase`:

* **Sender Email Address**: The `From` email address for outgoing emails.
* **Sender Email Name**: The display name shown alongside the sender address.
* **Email Footer**: HTML content injected as the `footer` variable in email Twig templates.

### Stripe Settings

Configure the credentials used by `omnia.stripe_service` and the built-in webhook endpoint:

* **Stripe Secret Key**: Your Stripe live or test secret key (`sk_...`).
* **Stripe Webhook Secret**: The signing secret (`whsec_...`) for verifying incoming Stripe webhooks.

The settings form also displays:

* **Webhook URL**: The absolute URL to register in your Stripe Dashboard (`/omnia/stripe/webhook`).
* **Required Events**: Automatically lists the Stripe event types that installed modules are currently subscribed to.

### Google Settings

Authenticate `omnia.google_service` with a Google Cloud Service Account:

* **Upload Google Service Account JSON**: Upload the `.json` key file from Google Cloud Console. Omnia validates and
  extracts the credentials (`client_email`, `private_key`, `project_id`, `client_id`) into configuration and discards
  the uploaded file.
* **Issuer ID**: Your Issuer ID from the Google Pay & Wallet Console.

Once configured, the form displays the currently connected Service Account email.

### Apple Wallet Settings

Configure `omnia.apple_service`:

* **Apple Team ID**: Your 10-character Apple Developer Team ID.
