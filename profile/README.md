<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/asancart/brand/main/logo/png/asancart-mark-dark-256.png">
    <img src="https://raw.githubusercontent.com/asancart/brand/main/logo/png/asancart-mark-256.png" alt="Asancart" width="120">
  </picture>
</p>

<h1 align="center">Asancart · آسان‌کارت</h1>

<p align="center"><b>Your assistant for automated peer-to-peer card payments.</b></p>

<p align="center" dir="rtl">دستیار شما برای پرداخت خودکار کارت به کارت</p>

<p align="center">
  <img alt="Status: in development" src="https://img.shields.io/badge/status-in%20development-c84c0a?style=flat-square">
  <a href="https://github.com/asancart/android"><img alt="Android app: Apache-2.0" src="https://img.shields.io/badge/android%20app-Apache--2.0-6b2d84?style=flat-square&logo=android&logoColor=white"></a>
  <a href="https://github.com/asancart/php-sdk"><img alt="PHP SDK: MIT" src="https://img.shields.io/badge/php%20sdk-MIT-6b2d84?style=flat-square&logo=php&logoColor=white"></a>
  <img alt="No Google Play Services" src="https://img.shields.io/badge/google%20services-none-167246?style=flat-square">
</p>

<p align="center">
  <a href="#how-it-works">How it works</a> ·
  <a href="#open-source">Open source</a> ·
  <a href="#for-developers">For developers</a> ·
  <a href="#contributing">Contributing</a>
</p>

---

Asancart lets small online stores in Iran take **card-to-card (Shetab) payments** the way they would through a payment gateway: the order is marked paid on its own, with no screenshots to check by hand.

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>🧾 No payer account</h3>
      The payer transfers from any bank card, in any banking app. Nothing to install, nothing to sign up for.
    </td>
    <td width="33%" valign="top">
      <h3>🔒 SMS stays on the phone</h3>
      The deposit SMS is parsed on the shop owner's phone. Its text, the balance and the credentials never leave it.
    </td>
    <td width="33%" valign="top">
      <h3>🔌 Built for shops</h3>
      A Shop API, signed Callbacks and a PHP SDK, with a WooCommerce plugin on the way.
    </td>
  </tr>
</table>

## How it works

```mermaid
flowchart LR
    A["🛒 Order<br/>1,500,000 rials"] --> B["Unique Amount<br/>1,503,721 rials"]
    B --> C["💳 Payer transfers<br/>card to card"]
    C --> D["📱 Bank SMS on the<br/>shop owner's phone"]
    D --> E["Android app parses it<br/>on the device"]
    E --> F["Asancart matches<br/>the deposit"]
    F --> G["✅ Order paid"]
```

1. Each order gets a **Unique Amount**: the price plus a small rial suffix that only this order uses.
2. The payer transfers exactly that amount to the shop's card.
3. The bank sends its usual deposit SMS to the shop owner's phone.
4. The **Asancart Android app** reads it, parses it on the phone and reports only the deposit (amount, card, time).
5. Asancart matches the deposit to the order, marks it paid and tells the shop.

## Open source

| | Repository | What it is | Licence |
|:-:|---|---|---|
| 📱 | **[android](https://github.com/asancart/android)** | The SMS listener. Parses bank deposit SMS on the phone and reports them to Asancart, or to any backend that implements the Device API. No Google Play Services, no Firebase | Apache-2.0 |
| 🐘 | **[php-sdk](https://github.com/asancart/php-sdk)** · *new* | PHP client for the Shop API: create, get and cancel Sessions, verify signed Callbacks. No runtime dependencies, PHP 7.4 to 8.5. The core of the coming WooCommerce plugin | MIT |
| 🎨 | **[brand](https://github.com/asancart/brand)** | Logo, app and web icons, colour palette | CC BY-ND 4.0 |

## For developers

The **[PHP SDK](https://github.com/asancart/php-sdk)** is the quickest way to put Asancart in a PHP shop:

```php
use Asancart\NewSession;
use Asancart\ShopApiClient;

$asancart = new ShopApiClient(getenv('ASANCART_IPG_TOKEN')); // ac_test_… for Sandbox

$session = $asancart->createSession(
    NewSession::of(1500000)            // Base Amount in rials
        ->withOrderId($orderId)        // one per payment attempt
);

header('Location: ' . $session->getPaymentUrl(), true, 303);
```

Then read the status with `getSession()` after every Callback, before marking the order paid. The package is not on Packagist yet; see the [install notes](https://github.com/asancart/php-sdk#install).

## Contributing

Issues and pull requests are welcome in **[android](https://github.com/asancart/android)** and **[php-sdk](https://github.com/asancart/php-sdk)**. New bank SMS formats for the Android app are especially useful.

---

<p align="center"><sub><b>Status:</b> in development, not open for sign-up yet. The Asancart name and logo are covered by <a href="https://github.com/asancart/brand">asancart/brand</a>, not by the code licences.</sub></p>
