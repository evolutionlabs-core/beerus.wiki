What's new in Beerus 0.4.0. Connect your own fintech to a sponsor bank, and test what happens when a transfer's answer goes missing or a bank's settlement waits.

## Businesses

A fintech can now bank through a sponsor bank, as a business. See [Businesses](Businesses).

- `beerus business add` gives a business a pool account and an API key. `list`, `rekey` and `remove` manage it.
- The business API checks the balance, lists banks, looks up names, quotes and sends NIP transfers from the pool, and reads the pool's statement. See [Business API](Business-API).
- Every send needs an `Idempotency-Key`, which is also its reference. `GET /transfers/REFERENCE` gives its status.
- Virtual accounts give each of your customers their own account number. Money sent to it lands in the pool, tagged with the customer's `customer_ref`.
- A bank with businesses can't be closed until they're removed.

## Webhooks

A bank now tells a business when money moves. See [Webhooks](Webhooks) and [Webhook events](Webhook-events).

- `transfer.credited` when money arrives in the pool or a virtual account. `transfer.succeeded` and `transfer.failed` when a pending send finishes.
- Each webhook is signed with Ed25519. `beerus business webhooks` prints the key to check it with.
- Failed webhooks are retried with backoff for about 3 days. `beerus business webhooks replay` sends one again.
- `GET /credits/SESSION_ID` confirms a credit before you give the money to your customer.

## New faults

See [Faults](Faults).

- `beerus fault drop-response` lets the next transfer go through and drops its answer, so your app has to find out what happened.
- `beerus fault settlement-delay` holds a bank's settlement. Its customers are still credited, and its transfers settle after the hold.

## Account tiers

Every account has a KYC tier. See [Customers and accounts](Customers-and-accounts).

- `beerus account open --tier 1|2|3` sets it, and `beerus account tier` changes it. Tier 1 is the default.
- A tier sets the daily limit for sends and withdrawals, and the most an account can hold.
- A deposit or transfer that would go past the cap is refused. A NIP credit past it fails with code `61`.

## Changes

- Closing a bank that isn't ready yet is refused with "BANK is not ready, so its books cannot be checked. Try again soon.". Before, it could close without checking the bank for businesses.
- Business sends refused before any money moved come back as `failed` with code `96`.

## Docs

The docs moved to this wiki. The README now covers what Beerus is, how to install it and how to start.
