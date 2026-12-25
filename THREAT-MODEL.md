# Threat model: CHIP for FluentCart
<!-- threat-model-format: 1 -->

## System
CHIP for FluentCart is a WordPress plugin that registers CHIP as a payment method for the FluentCart e-commerce plugin. It runs inside a merchant's WordPress site and accepts checkout input from store customers, payment notifications from CHIP, and configuration from site administrators through FluentCart's settings screens. The plugin's public return handler is reached through WordPress `init`; the CHIP webhook is delivered by FluentCart's payment IPN endpoint. Release and SVN publishing run through GitHub Actions. Tests, local build scripts, and repository documentation do not ship in the WordPress.org zip.

## Principals
- P1 Store customer (unauthenticated): controls checkout form fields, the browser return request, and any value sent to the public site URLs. Trusted for: choosing a payment method and completing their own order.
- P2 CHIP payment gateway: signs webhook payloads with its RSA private key. Controls webhook bodies and headers after signature verification; trusted for payment status and purchase identifiers for the configured brand.
- P3 WordPress site administrator (merchant staff): controls gateway settings and FluentCart configuration through the admin UI. Trusted for: entering CHIP credentials, enabling the gateway, and managing orders through FluentCart.
- P4 Repository contributor / tag pusher: can push branches, tags, or workflow changes according to repository permissions; trusted only for reviewed changes that pass CI.
- P5 Other users on the same WordPress site (assumed): subscribers, shop managers, or other plugins; not trusted with gateway credentials or other customers' order data.

## Assets
- A1 CHIP secret key and brand configuration: disclosure allows an attacker to create or refund CHIP payments against the merchant's account.
- A2 Order and transaction payment state: changing it improperly can mark an unpaid order paid or cause duplicate fulfilment.
- A3 Customer and order data: personal details, addresses, notes, and order contents sent to CHIP or rendered in the admin UI.
- A4 Release integrity: the GitHub tag and WordPress.org SVN package must contain reviewed code from the default branch.

## Wanted
- W1 Unauthenticated request marks an order/transaction paid, changes another order's state, or bypasses the webhook signature or redirect passphrase check. Where: S1, S2. (assumed)
- W2 Merchant credentials, API authorization headers, or other secrets are exposed through debug logs, rendered admin output, errors, or API responses. Where: S2, S3. (assumed)
- W3 Store-customer input reaches a database query, shell/API request, HTML/script output, or redirect without the required validation, escaping, authorization, or origin check. Where: S1, S2, S3. (assumed)
- W4 Release workflow publishes a tag or artifact without verifying it belongs to the default branch or approved release flow. Where: S4. (assumed)
- W5 Race or retry handling between the browser return path and CHIP webhook double-fulfils or loses a payment update. Where: S1, S2. (assumed)

## Not wanted
- N1 None stated by the repository owners for this first draft.

## Validation
- V1 A finding names the lower-trust principal, the request or input they control, the exact file and symbol on the path, the missing or bypassed control, and the concrete order, credential, or release outcome.
- V2 Source review is read-only. State assumptions where a FluentCart core class, WordPress capability, proxy, or deployment setting is outside this repository; do not treat an unverified deployed setting as a fact.
- V3 A payment-state or signature finding must point to the code that performs the state change or verification and the input that reaches it; a theoretical weakness with no reachable path is a lead, not a confirmed finding.

## Surfaces
### S1 Checkout, return, and order lifecycle
- paths: `chip-for-fluent-cart.php`, `includes/class-chip.php`, `includes/class-chipsettingsbase.php`, `public/js/chip-checkout.js`
- reached by: P1, P2, P3
- input: checkout fields and payment-instance data from FluentCart, browser query parameters on the return URL (`transaction_uuid`, redirect passphrase), and stored order metadata.
- invariants:
  - I1 The return handler requires the stored random redirect passphrase and a transaction UUID before looking up or redirecting an order. Enforced: `includes/class-chip.php` `handleInitRedirect`.
  - I2 Payment creation requires an active gateway and non-empty CHIP credentials before calling the API. Enforced: `includes/class-chip.php` `processPayment`.
  - I3 Order status updates from the return path and webhook use a database lock on the order. Enforced: `includes/class-chip.php` `acquireLock`, `releaseLock`, `handleInitRedirect`, `processWebhook`.
  - I4 `getOrderInfo()` resolves the order from the caller's current FluentCart cart and returns only `total`, `currency`, and `status`; it never trusts a caller-supplied order UUID or returns the full order model. Enforced: `includes/class-chip.php` `getOrderInfo`.
- sinks: CHIP purchase creation/status lookup, order transaction status and meta writes, FluentCart status sync, browser redirects.

### S2 Webhook, signature, and refund
- paths: `includes/class-chip.php`, `includes/class-chipfluentcartapi.php`
- reached by: P2, P1 (arbitrary HTTP traffic to the public IPN endpoint), P3 (refunds)
- input: raw JSON webhook body, `brand_id`, `X-Signature` header, event fields (`id`, `reference`, `status`, `event_type`, `transaction_data`), refund arguments from FluentCart.
- invariants:
  - I1 The webhook requires a body brand_id that matches the configured brand and a valid RSA-SHA256 signature verified with the configured brand's cached CHIP public key before processing. Enforced: `includes/class-chip.php` `handleIPN`, `verifySignature`, `getPublicKey`.
  - I2 Only `purchase.paid` or `purchase.settled` events with status `paid` and a matching order/transaction may mark a transaction succeeded; already paid orders return without reapplying state. Enforced: `includes/class-chip.php` `processWebhook`.
  - I3 The API client sends the secret key only as a Bearer Authorization header and redacts that header before debug logging. Enforced: `includes/class-chipfluentcartapi.php` `call`, `request`.
  - I4 The webhook reads at most 64 KB from `php://input` and rejects larger declared or actual bodies with HTTP 413 before JSON decoding or signature checks. Enforced: `includes/class-chip.php` `handleIPN`, `MAX_WEBHOOK_BODY`.
- sinks: signature verification, webhook order status and transaction metadata writes, FluentCart status sync, refund API call, debug log output.

### S3 Settings, admin assets, and logging
- paths: `includes/class-chipsettingsbase.php`, `includes/class-chiplogger.php`, `assets/admin.js`, `chip-for-fluent-cart.php`
- reached by: P3, P1 (localized data and public checkout script), P5
- input: FluentCart gateway settings, admin screen identifier, localized script data, and log messages.
- invariants:
  - I1 The admin script is enqueued only on FluentCart admin screens and the localized data contains only the plugin logo URL. Enforced: `chip-for-fluent-cart.php` `admin_enqueue_scripts`.
  - I2 Debug log messages are written through a single logger wrapper and include the redacted request context. Enforced: `includes/class-chiplogger.php` `log`, `includes/class-chipfluentcartapi.php` `request`.
- sinks: admin script output, settings reads, log persistence through FluentCart, option reads/writes for passphrase and public key.

### S4 Release and publishing pipeline
- paths: `.github/workflows/*`
- reached by: P4 (tag/branch pusher and workflow inputs)
- input: pushed tags, repository contents, release metadata, workflow dispatch inputs, and repository secrets available to Actions.
- invariants:
  - I1 A tag-triggered WordPress.org upload packages the checked-out commit, accepts only the `fluentcart-upload-vX.Y.Z` tag pattern, and verifies the tagged commit is an ancestor of `main` before committing to SVN. Enforced: `.github/workflows/fluentcart.upload.yml`.
  - I2 The stable-release workflow is manual (`workflow_dispatch`), runs only from `refs/heads/main`, and the release-zip workflow checks that the release tag's commit is an ancestor of `main` before building and uploading the asset. Enforced: `.github/workflows/fluentcart.yml`, `.github/workflows/release-zip.yml`.
- caveat: these guards execute the workflow file from the tagged or dispatched ref, so a commit that edits the workflow can remove them. The effective external gate is GitHub environment protection (required reviewers/deployment branch rules) on `wordpress-org` and tag protection, configured in repository settings outside this file. (assumed until configured)
- sinks: WordPress.org SVN commits and tags, GitHub release asset uploads.

## Global invariants
- G1 Gateway credentials and signature material are never logged in cleartext by plugin code. Enforced: `includes/class-chipfluentcartapi.php` `request`, `includes/class-chiplogger.php` `log`.
- G2 Order payment state changes from the gateway are limited to verified CHIP webhooks or a passphrase-protected return path. Enforced: `includes/class-chip.php` `handleIPN`, `handleInitRedirect`, `processWebhook`.
