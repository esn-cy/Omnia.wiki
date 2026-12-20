# Configuration & Settings (`SettingsBase`)

Omnia provides `SettingsBase` for building strongly-typed, fluent configuration wrappers around Drupal's
`ConfigFactoryInterface`, plus `OmniaSettings` for reading Omnia's own global configuration.

## Step 1: Create a Typed Settings Class

Instead of scattering raw `$config->get('my_key')` strings across your module, extend
`Drupal\omnia\Config\SettingsBase`:

```php
namespace Drupal\my_module\Config;

use Drupal\omnia\Config\SettingsBase;

class MyModuleSettings extends SettingsBase {

  public static function getConfigName(): string {
    return 'my_module.settings';
  }

  public function getFeatureEnabled(): bool {
    return $this->config->get('feature_enabled') ?? FALSE;
  }

  public function setFeatureEnabled(bool $value): self {
    $this->config->set('feature_enabled', $value);
    return $this;
  }

  public function getApiKey(): ?string {
    return $this->config->get('api_key');
  }

  public function setApiKey(string $value): self {
    $this->config->set('api_key', $value);
    return $this;
  }

}
```

### Reading vs. Writing Configuration

* **Read-only** (default): Pass `$configFactory` to instantiate an immutable config wrapper.
* **Editable** (e.g. inside a `ConfigFormBase::submitForm()`): Pass `TRUE` as the second argument, chain your setters,
  and call `save()`:

```php
// Read-only anywhere in your services or controllers
$settings = new MyModuleSettings($this->configFactory);
if ($settings->getFeatureEnabled()) {
  $apiKey = $settings->getApiKey();
}

// Editable inside a settings form's submitForm()
$editableSettings = new MyModuleSettings($this->configFactory, TRUE);
$editableSettings
  ->setFeatureEnabled((bool) $form_state->getValue('feature_enabled'))
  ->setApiKey($form_state->getValue('api_key'))
  ->save();
```

## Step 2: Reading Omnia's Shared Settings

Any dependent module can read Omnia's global settings (integration switches, organisation metadata, Issuer ID, Apple
Team ID, and email defaults) using `OmniaSettings`:

```php
use Drupal\omnia\Config\OmniaSettings;

$omniaSettings = new OmniaSettings($this->configFactory);

if ($omniaSettings->getStripeSwitch()) {
  // Stripe integration is globally enabled
}

$orgName = $omniaSettings->getOrganisationName();
$issuerId = $omniaSettings->getGoogleIssuerID();
```

## Step 3: Nesting Your Admin Pages Under Omnia

Omnia registers a top-level **Omnia** administration menu item (`omnia.home` at `/admin/omnia`). To group your module's
settings page neatly alongside Omnia's own settings in the Drupal admin menu, set `parent: omnia.home` in your
`my_module.links.menu.yml`:

```yaml
my_module.settings:
  title: 'My Module Settings'
  description: 'Configure settings for My Module.'
  route_name: my_module.settings
  parent: omnia.home
```

<!-- api-ref
Drupal\omnia\Config\SettingsBase | Abstract base class for typed Drupal configuration wrappers
Drupal\omnia\Config\OmniaSettings | Typed wrapper for Omnia's global settings (omnia.settings)
Drupal\omnia\Form\SettingsForm | Omnia's admin settings form at /admin/omnia/settings
-->
