# Breaking changes: 5 -> main

Compared: `5` (784279c) -> `main` (59468c0), generated 2026-12-07.

## Summary

The `main` branch targets Silverstripe 6 (`silverstripe/recipe-cms ^6.0`, `silverstripe/framework ^6.3.10`) and no longer requires `sunnysideup/ecommerce`. It also changes a few runtime behaviours of the PayPal payment.

## Breaking changes

### PHP

- `PayPalExpressCheckoutPayment::processPayment()`: when the API credentials (`API_UserName`, `API_Password`, `API_Signature`) are missing, it now throws a `RuntimeException` instead of calling `user_error(..., E_USER_ERROR)`. Code or error handlers that relied on the old PHP error must now catch the exception.
- `PayPalExpressCheckoutPayment` config `debug` now defaults to `false` (was `true`). Debug info is no longer stored in the `Debug` field unless you set `debug: true` in your own YAML config.
- Debug output changed: the `Username` line is removed from the debug message, and `PWD`, `SIGNATURE` and `USER` are masked in the logged standard posting fields. Anything that parsed these logs will see different content.
- The CMS "Advanced" debug fields now HTML-escape their values.
- `Sunnysideup\Ecommerce\...` classes (`EcommercePayment`, `Order`, etc.) are still extended, but `sunnysideup/ecommerce` is no longer required (see Composer). The classes will not exist unless you install a Silverstripe 6 compatible ecommerce version yourself. (unconfirmed)

### Composer

- Removed requirement `sunnysideup/ecommerce` (`5.x-dev`). It is now only in `suggest`. Add it to your project's `composer.json` manually (e.g. `composer require sunnysideup/ecommerce:dev-main`).
- `silverstripe/recipe-cms` changed from `^4 || ^5` to `^6.0`. Silverstripe 4 and 5 are no longer supported.
- Added requirement `silverstripe/framework ^6.3.10`. This also raises the PHP minimum to what Silverstripe 6 needs.
