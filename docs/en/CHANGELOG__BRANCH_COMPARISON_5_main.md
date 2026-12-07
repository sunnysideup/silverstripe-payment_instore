# Breaking changes: 5 -> main

Compared: `5` (8c16cec) -> `main` (d313f95), generated 2026-12-07.

## Summary

The `main` branch needs Silverstripe 6 and `sunnysideup/ecommerce` `dev-main`. It also sets an explicit database table name for `InStorePayment`.

## Breaking changes

### Database

- `Sunnysideup\PaymentInstore\InStorePayment` now has `private static $table_name = 'InStorePayment'`.
  - On branch `5` no table name was set, so Silverstripe used the namespaced default (most likely `Sunnysideup_PaymentInstore_InStorePayment`) (unconfirmed).
  - After switching, `dev/build` may create a new `InStorePayment` table. Existing data in the old table is not migrated automatically.
  - Fix: rename or copy the old table's data into `InStorePayment`, or set `table_name` back to the old value through config or a subclass.

### Composer

- `silverstripe/recipe-cms` changed from `^4.0 || ^5.0` to `^6.0`. Silverstripe CMS 4 and 5 are no longer supported. Upgrade the site to Silverstripe 6 first.
- `silverstripe/framework` is now required at `^6.3.10`. This also raises the minimum PHP version to what Silverstripe 6 requires.
- `sunnysideup/ecommerce` changed from `5.x-dev` to `dev-main`. Use a compatible `dev-main` (Silverstripe 6) version of ecommerce. Check any other modules that depend on the ecommerce `5.x-dev` branch.
