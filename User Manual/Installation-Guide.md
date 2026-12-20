# Installation Guide

Omnia is designed as a modular dependency and is installed like any standard Drupal module, primarily via Composer to
handle its external PHP dependencies.

## 📋 Requirements

Before installing Omnia, ensure your environment meets the following requirements:

* **PHP**: Version `8.3` or higher
* **Drupal**: Version `10.3+` or `11`
* **PHP Extensions**: `ext-fileinfo`, `ext-intl`
* **Drupal Modules**: `drupal:file`, `drupal:simple_oauth`, `esn:esn_accounts_api`

Omnia relies on several external libraries which are automatically installed via Composer:

* [`drupal/simple_oauth`](https://www.drupal.org/project/simple_oauth)
* [`esn/esn_accounts_api`](https://git.esn.org/composer/drupal-modules/esn-accounts-api)
* [`firebase/php-jwt`](https://github.com/firebase/php-jwt)
* [`google/apiclient`](https://github.com/googleapis/google-api-php-client) & [`google/apiclient-services`](https://github.com/googleapis/google-api-php-client-services)
* [`pkpass/pkpass`](https://github.com/tschoffelen/php-pkpass)
* [`stripe/stripe-php`](https://github.com/stripe/stripe-php)
* [`symfony/intl`](https://github.com/symfony/intl)

## 🛠 Installation Steps

### 1. Require via Composer

Run the following command in the root of your Drupal project:

```bash
composer require esn-cy/omnia
```

### 2. Enable the Module

Enable the module using Drush:

```bash
drush en omnia
```

Alternatively, go to **Extend** (`/admin/modules`) in your Drupal backend, search for **Omnia**, check the box, and
click **Install**.

## 🚀 Next Steps

After installing the module, head over to the [Configuration](Configuration) guide to set up your organisation details,
email settings, and third-party integrations.
