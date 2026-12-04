Connect is Beerus's open banking aggregator, like Mono or Plaid. Your app uses it to link a customer's bank and read their accounts, balances and transactions.

## How it works

1. Your server creates a link token.
2. Your page opens Connect with the link token. The customer picks their bank, signs in and approves. Your page gets a public token.
3. Your server exchanges the public token for an access token.
4. Your server reads the customer's data with the access token.

`beerus info` prints Connect's two addresses:

| Line             | What it is                                                     | Default                        |
| ---------------- | -------------------------------------------------------------- | ------------------------------ |
| `Partner API`    | The API your server calls. `PARTNER_API_URL` on this page      | `http://connect.localhost:7443` |
| `Connect widget` | What your page opens. `WIDGET_URL` on this page                | `http://connect.localhost:7444` |

## Register your app

```bash
beerus partner add myapp --redirect-uri http://localhost:3000/callback --webhook-url http://localhost:3000/webhooks
```

| Flag             | What it is                                                              |
| ---------------- | ----------------------------------------------------------------------- |
| `--redirect-uri` | Where Connect sends the browser back to. Required. Repeat it to add more |
| `--webhook-url`  | Where Connect sends [webhooks](#webhooks). Optional                     |
| `--name`         | Your app's name on the consent screen. The ID when empty                |
| `--legal-name`   | Your legal name on the consent screen                                   |
| `--purpose`      | Why you want the data, on the consent screen                            |

The ID is lower-case letters, digits and dashes, up to 40 characters. It prints the client ID, the secret, the Partner API address and the webhook public key. **The secret is shown once.** It's also saved in `.beerus/partners/myapp/secret`.

Every call to the Partner API sends `Beerus-Client-ID` and `Beerus-Secret`. Every `POST` also sends an `Idempotency-Key` of 1 to 255 characters.

## Create a link token

From your server:

```bash
curl -X POST PARTNER_API_URL/v1/link/token/create \
  -H "Beerus-Client-ID: myapp" \
  -H "Beerus-Secret: PARTNER_SECRET" \
  -H "Idempotency-Key: link_001" \
  -H "Content-Type: application/json" \
  -d '{"user_id": "user_1", "redirect_uri": "http://localhost:3000/callback"}'
```

| Field            | What it is                                                                      |
| ---------------- | ------------------------------------------------------------------------------- |
| `user_id`        | Your ID for the customer, up to 128 characters. Required                        |
| `redirect_uri`   | One of your registered redirect URIs, exactly. Required                         |
| `institution_id` | A bank ID such as `bank-a`, to skip the bank list. `GET /v1/institutions` lists them. Optional |
| `state`          | Up to 512 characters, sent back to your redirect URI. Optional                  |

```json
{"expiration":"2026-12-04T13:11:57+01:00","link_token":"lt_b66gvmxtvj8njy6wqvp1sppnfj0t8xz7"}
```

A link token works once, for 30 minutes.

## Open Connect

In your page:

```html
<script src="WIDGET_URL/connect.js"></script>
<script>
  BeerusConnect.open("LINK_TOKEN", {
    onSuccess: (publicToken, metadata) => {
      // send publicToken to your server
    },
    onExit: (error) => {},
  });
</script>
```

Connect opens over your page, and the bank's sign-in opens in a pop-up.

- `onSuccess` gets the public token and `{ institution: { institution_id, name }, accounts: [{ account_id, name, mask }] }`.
- `onExit` gets `null` when the customer closes Connect, or `{ code, message }` when the link fails. The code is `access_denied`, `institution_down`, `link_session_expired` or `server_error`.

Without the script, send the browser to `WIDGET_URL/link?token=LINK_TOKEN`. When the customer is done, Connect sends it back to your redirect URI:

```
http://localhost:3000/callback?link_session_id=lks_pvdx94j38y058m6m&public_token=public-nzvy4s56fbm50frrayftygysxg
```

`state` is added if you sent one. If the link fails, `error` is there instead of `public_token`.

## Exchange the public token

From your server:

```bash
curl -X POST PARTNER_API_URL/v1/public_token/exchange \
  -H "Beerus-Client-ID: myapp" \
  -H "Beerus-Secret: PARTNER_SECRET" \
  -H "Idempotency-Key: exchange_001" \
  -H "Content-Type: application/json" \
  -d '{"public_token": "PUBLIC_TOKEN"}'
```

```json
{"access_token":"ACCESS_TOKEN","connection_id":"con_zghnn0drbsqyn5y6"}
```

- **The access token is shown once.** Save it with the connection ID.
- A public token works once, for 10 minutes.

## Read accounts, balances and transactions

Send the access token as well:

```bash
curl PARTNER_API_URL/v1/accounts \
  -H "Beerus-Client-ID: myapp" \
  -H "Beerus-Secret: PARTNER_SECRET" \
  -H "Beerus-Access-Token: ACCESS_TOKEN"
```

```json
{
  "data": [
    {
      "id": "acc_7m5covtm3zyqx3rom7qm",
      "connection_id": "con_zghnn0drbsqyn5y6",
      "institution": { "id": "bank-a", "name": "Bank A" },
      "name": "Ada Obi",
      "account_number": "0000000012",
      "type": "savings",
      "currency": "NGN",
      "balances": {
        "current": { "amount_minor": 602737800, "currency": "NGN" },
        "available": { "amount_minor": 602737800, "currency": "NGN" },
        "as_at": "2026-12-04T12:42:31+01:00"
      }
    }
  ]
}
```

Money is in kobo.

| Call                                                 | What it does                                                   |
| ---------------------------------------------------- | -------------------------------------------------------------- |
| `GET /v1/connection`                                 | The connection: its bank, status and last sync                 |
| `GET /v1/accounts`                                   | The accounts the customer shared, with balances                |
| `GET /v1/accounts/ACCOUNT_ID`                        | One account                                                    |
| `GET /v1/accounts/ACCOUNT_ID/balance?as_of=YYYY-MM-DD` | The ledger balance at the end of a past day                  |
| `GET /v1/accounts/ACCOUNT_ID/transactions/sync`      | Transactions added, changed or removed since your last call    |
| `POST /v1/accounts/ACCOUNT_ID/refresh`               | Fetch from the bank now. Once a minute per account by default  |
| `POST /v1/connection/reauth`                         | A new link token, when the status is `reauth_required`         |
| `POST /v1/connections/remove`                        | End the connection and withdraw consent at the bank            |

`as_of` is required. It runs from the day before the first date Connect holds to yesterday:

```json
{"account_id":"acc_7m5covtm3zyqx3rom7qm","as_of":"2026-12-03","effective_start_date":null,"ledger_balance":{"amount_minor":0,"currency":"NGN"}}
```

Call `transactions/sync` with no cursor first. Then send its `next_cursor` back as `cursor`, and keep going while `has_more` is true. `limit` is 1 to 500, default 100.

```json
{
  "added": [
    {
      "id": "txn_4xw23cqsxvgdkx5xvfl2",
      "account_id": "acc_7m5covtm3zyqx3rom7qm",
      "sequence": 1,
      "amount_minor": 5000000,
      "currency": "NGN",
      "status": "posted",
      "pending_transaction_id": null,
      "booked_at": "2026-12-04T12:39:34+01:00",
      "value_date": "2026-12-04",
      "description_raw": "CASH DEPOSIT",
      "description": "CASH DEPOSIT",
      "counterparty": null,
      "references": { "session_id": null, "bank_reference": "0050000000002" },
      "channel": "branch",
      "balance_after_minor": 5000000
    }
  ],
  "modified": [],
  "removed": [],
  "next_cursor": "cur_eyJ3Ijoid2xkXzNoNmc4Y3p5NXFrMzh3anciLCJhIjoiYWNjXzdtNWNvdnRtM3p5cXgzcm9tN3FtIiwicyI6N30",
  "has_more": true,
  "world_id": "wld_3h6g8czy5qk38wjw"
}
```

A `cursor_reset` error means Beerus was reset. Start again with no cursor.

Connect checks each bank about once a minute. Errors are in [Error codes](Error-codes). Every field is in the [Connect API reference](https://github.com/evolutionlabs-core/beerus/blob/main/api/partner/README.md).

## Webhooks

Connect POSTs these to your `--webhook-url`. They only tell you something changed. Read the data through the API.

| Event                       | When                                              |
| --------------------------- | ------------------------------------------------- |
| `account.added`             | The customer shared an account                    |
| `historical_sync.completed` | An account's history is loaded                    |
| `sync.available`            | New transactions are ready for `transactions/sync` |
| `connection.status_changed` | A connection's status changed, such as to `revoked` |
| `account.removed`           | An account is no longer shared                    |
| `refresh.completed`         | A refresh you asked for finished                  |

```json
{
  "type": "sync.available",
  "timestamp": "2026-12-04T12:42:31+01:00",
  "data": {
    "account_id": "acc_7m5covtm3zyqx3rom7qm",
    "connection_id": "con_zghnn0drbsqyn5y6",
    "world_id": "wld_3h6g8czy5qk38wjw"
  }
}
```

- They're signed the same way as bank webhooks. See [Webhooks](Webhooks#check-the-signature). The public key is in `beerus info` and `GET /v1/webhook_keys`.
- Answer with any `2xx` within 15 seconds. Anything else is retried with backoff for about 3 days, then marked failed.
- An app with no webhook URL gets none. Its webhooks are listed as `no_endpoint`.

See them and send one again:

```bash
beerus webhooks
beerus webhooks replay DELIVERY_ID
```

The first lists every app's webhooks, newest first, with status and attempts. Page with `--limit` and `--cursor`.

## Manage connections

| Command                            | What it does                                                         |
| ---------------------------------- | -------------------------------------------------------------------- |
| `beerus connections`               | Every connection of every app: bank, customer, accounts and status   |
| `beerus revoke CONNECTION_ID`      | Withdraws the consent at the bank, as if the customer did            |
| `beerus sync`                      | Syncs every connection with its bank now                             |
| `beerus partner list`              | Your apps, their redirect URIs and webhook URL                       |
| `beerus partner rotate-key myapp`  | A new secret. The old one stops working. Access tokens keep working  |
| `beerus partner remove myapp`      | Removes the app. Its connections are revoked and its data deleted    |

The customer can also withdraw access in online banking, under **Connected apps**. Your app gets `connection.status_changed` with status `revoked`, and reads fail with `connection_revoked`.

`beerus registry` lists and adds clients that call a bank's open banking API directly, without Connect. See [CLI commands](CLI-commands).

## What the customer signs in with

The customer signs in to their bank's online banking with the username and password given when they were created:

```bash
beerus customer create --bank bank-a --name "Ada Obi" --phone 08031234567 --dob 1990-05-14 --username ada --password ada123
```

A customer with no username can't link. Five wrong passwords lock the username for 15 minutes. See [Customers and accounts](Customers-and-accounts).

The bank then shows a consent screen: your app's name, that it can read account details, balances and transactions but can't move money, how far back the history goes (up to 90 days) and when access ends (12 months by default). The customer ticks the accounts to share and approves. Connect then asks which of those accounts your app sees.
