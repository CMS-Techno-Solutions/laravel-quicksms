# Changelog

## v0.1.4 (2026-12-23)

- The code now lives at https://github.com/CMS-Techno-Solutions/laravel-quicksms. The package name, `cmstechnosolutions/laravel-sms-gateway`, is the same, so nothing changes for apps that use it.
- Links only: no code changes.

## v0.1.3 (2026-12-23)

- README only: says that costs and balances are in credits (one credit is Rs 0.01), and lists the `invalid_recipients` error.
- No code changes.

## v0.1.2 (2026-12-17)

- The gateway is now QuickSMS, at https://quicksms.lk, and that is the default address.
- **Upgrade from v0.1.0 or v0.1.1.** Their default, the old address, now only redirects, and the package does not
  follow redirects, so sending fails. If you cannot upgrade, set `SMS_GATEWAY_URL=https://quicksms.lk`.

## v0.1.1 (2026-12-08)

- Package details for Packagist: authors, support links and keywords.
- A security policy and this changelog.

## v0.1.0 (2026-12-08)

First release.

- Send one message or up to 100 at once, look a message up, read the balance.
- Signed requests (`X-Request-Signature`) for keys that require them.
- Safe retries: every send carries a reference, so it never goes out or is charged twice.
- Delivery reports checked by signature, with a ready-made route and event.
- A Laravel notification channel.
- `SmsGateway::fake()` for tests.
- Laravel 12 and 13, PHP 8.2 to 8.4.
