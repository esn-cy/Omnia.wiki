<h1 align="center">
    <img src="https://raw.githubusercontent.com/esn-cy/Omnia/master/assets/images/logo.svg" width="175" alt="Omnia Logo"/><br>
    Welcome to the Omnia Wiki!
</h1>

Welcome to the documentation for **Omnia**, a foundational Drupal module developed for ESN Cyprus.

Omnia acts as an umbrella of shared services, providing integrations and utilities that other modules (such as
the [ESN Membership Manager](https://github.com/esn-cy/ESN-Membership-Manager)) rely on for file handling, email
dispatching, Stripe payments, digital wallets, and strongly-typed entities.

## 🚀 Quick Start for Site Administrators

If you are looking to install and configure Omnia on your Drupal site, refer to the User Manual:

* [Installation Guide](Installation-Guide): Requirements and step-by-step instructions to get Omnia running.
* [Configuration](Configuration): Setting up Organisation details, Email, Stripe, Google, and Apple integrations.

## 💻 Quick Start for Developers

If you are a developer leveraging Omnia's services in your own custom modules, refer to the Developer Guide:

* [Configuration & Settings](Configuration-Settings): Building typed config wrappers with `SettingsBase` and reading `OmniaSettings`.
* [File Service](File-Service): Managing files, custom stream wrappers, and private downloads using `omnia.file_service`.
* [Email Service](Email-Service): Sending object-oriented Twig HTML emails with automatic retry via `omnia.email_service`.
* [Stripe Service](Stripe-Service): Payment links, PaymentIntents, Products/Prices, Terminal, refunds, and webhook events via `omnia.stripe_service`.
* [Google Service](Google-Service): Google Wallet passes, Google Sheets, and Google OAuth 2.0 Sign-In via `omnia.google_service`.
* [Apple Service](Apple-Service): Apple Wallet `.pkpass` files, APNs push updates, and Sign in with Apple via `omnia.apple_service`.
* [Enum-Backed Entities](Enum-Backed-Entities): Building strongly-typed Drupal content entities backed by PHP enums.

## 🆘 Support

If you encounter any issues or have feature requests:

* Open an issue on our [GitHub Issue Tracker](https://github.com/esn-cy/omnia/issues).

---
Made in Cyprus with ❤️.
