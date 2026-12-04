The reference for the business API: every call, what it takes, what it returns and the errors it can give. To get started, see [Businesses](Businesses).

**Since 0.4.0**

Paths are relative to `BUSINESS_API_URL`, which `beerus business add` prints, such as `http://bank-a.localhost:PORT/business/v1`.

- Send the key on every call as `Authorization: Bearer BUSINESS_KEY`.
- Bodies are JSON. A field the call doesn't know is refused.
- Money is in kobo, in fields ending `_minor`.
- Banks are named by their NIP code, such as `000002`.
- Times are RFC 3339 in Lagos time.
- Every response has a `Request-Id` header.

## Errors

Every error has this body:

```json
{"error":{"code":"unauthenticated","message":"Send your business key as Authorization: Bearer BUSINESS_KEY.","request_id":"req_mjjvc3878r7pf7ad"}}
```

`code` is for your code, `message` is for people, and `request_id` matches the `Request-Id` header.

Errors from `POST /transfers/quote` and `POST /transfers` also carry the NIP `response_code` and the `session_id`, which is empty unless a NIP session was opened. Codes like `07` are listed on [Error codes](Error-codes).

```json
{"error":{"code":"invalid_account","message":"That is not a valid account at Bank B, so nothing was debited.","request_id":"req_fz1y3gj6jxs97v4n"},"response_code":"07","session_id":""}
```

Any call can return these:

| Status | Code | When |
|---|---|---|
| 401 | `unauthenticated` | No key, or the key is wrong, replaced by `rekey`, or its business was removed |
| 404 | `not_found` | No such path, or the path doesn't take that method |
| 409 | `bank_closed` | The bank is closed |
| 503 | `unavailable` | The bank is suspended, down or not open yet. The `Retry-After` header says how many seconds to wait |
| 500 | `internal_error` | Something went wrong in Beerus |

The tables below list only the errors that belong to each call.

## GET /business

Your business and its pool account.

```bash
curl -H "Authorization: Bearer BUSINESS_KEY" BUSINESS_API_URL/business
```

```json
{
  "id": "biz_opclqtbzmssdp7ofaitm",
  "name": "My App",
  "pool_nuban": "0000000029",
  "webhook_url": "http://localhost:3000/webhooks/beerus",
  "status": "active",
  "created_at": "2026-12-04T12:41:50.574+01:00"
}
```

| Field | Type | What it is |
|---|---|---|
| `id` | string | The business ID |
| `name` | string | The name given to `beerus business add` |
| `pool_nuban` | string | The pool account's number |
| `webhook_url` | string | Where webhooks go. Absent when there is none |
| `status` | string | `active` |
| `created_at` | string | When the business was added |

## GET /accounts

The pool account and its balance.

```bash
curl -H "Authorization: Bearer BUSINESS_KEY" BUSINESS_API_URL/accounts
```

```json
{
  "data": [
    {
      "account_number": "0000000029",
      "name": "My App",
      "kind": "pool",
      "status": "active",
      "currency": "NGN",
      "balance_minor": 0
    }
  ]
}
```

`data` always holds the one pool account.

## GET /banks

Every bank you can send to, with its NIP code, sorted by name.

```bash
curl -H "Authorization: Bearer BUSINESS_KEY" BUSINESS_API_URL/banks
```

```json
{
  "data": [
    {"code": "000001", "name": "Bank A"},
    {"code": "000002", "name": "Bank B"}
  ]
}
```

## GET /name-enquiry

The name on an account at any bank. A virtual account shows `APP_NAME/CUSTOMER_NAME`.

```bash
curl -H "Authorization: Bearer BUSINESS_KEY" "BUSINESS_API_URL/name-enquiry?bank_code=000002&account_number=0000000019"
```

| Query | Type | What it is |
|---|---|---|
| `bank_code` | string | The bank's NIP code, from `GET /banks` |
| `account_number` | string | The 10-digit account number |

```json
{
  "bank_code": "000002",
  "bank_name": "Bank B",
  "account_number": "0000000019",
  "account_name": "Tunde Bello"
}
```

| Status | Code | When |
|---|---|---|
| 400 | `invalid_request` | `account_number` isn't 10 digits |
| 422 | `unknown_bank` | No bank has that `bank_code` |
| 422 | `invalid_account` | It isn't a valid account at that bank, or it's a closed virtual account |
| 422 | `no_record` | The bank has no such account |
| 422 | `bank_closed` | That bank is closed |
| 409 | `bank_not_active` | Your bank isn't active |
| 502 | `bad_gateway` | NIBSS refused the name enquiry |
| 503 | `nibss_unavailable` | NIBSS can't be reached |
| 503 | `bank_unavailable` | That bank is down |

## POST /transfers/quote

What a send from the pool would cost. Nothing moves.

```bash
curl -X POST -H "Authorization: Bearer BUSINESS_KEY" BUSINESS_API_URL/transfers/quote \
  -d '{"bank_code":"000002","account_number":"0000000019","amount_minor":100000}'
```

| Field | Type | What it is |
|---|---|---|
| `bank_code` | string | The receiving bank's NIP code |
| `account_number` | string | The 10-digit account to send to |
| `amount_minor` | integer | The amount in kobo. Above zero |
| `narration` | string | Optional. Up to 100 characters, no control characters |

```json
{
  "kind": "nip",
  "from_bank": "bank-a",
  "from": "0000000029",
  "to_bank": "bank-b",
  "to": "0000000019",
  "to_name": "Tunde Bello",
  "status": "",
  "response_code": "",
  "amount_minor": 100000,
  "fee_minor": 0,
  "vat_minor": 0,
  "stamp_duty_minor": 0,
  "total_debit_minor": 100000,
  "sender_balance_after_minor": 600000,
  "at": "2026-12-04T12:42:19.276+01:00"
}
```

| Field | Type | What it is |
|---|---|---|
| `kind` | string | `nip` to another bank, `internal` within your bank |
| `from_bank`, `to_bank` | string | The banks' IDs in Beerus, not their NIP codes |
| `from` | string | Your pool account |
| `to`, `to_name` | string | The account and the name on it |
| `status`, `response_code` | string | Empty in a quote |
| `amount_minor` | integer | The amount |
| `fee_minor`, `vat_minor`, `stamp_duty_minor` | integer | The charges. All zero for an `internal` send |
| `total_debit_minor` | integer | Amount plus charges |
| `sender_balance_after_minor` | integer | The pool's balance after the send |
| `at` | string | When the quote was made |

| Status | Code | When |
|---|---|---|
| 400 | `invalid_request` | The body isn't the shape above, or `amount_minor` isn't above zero |
| 422 | `invalid_request` | `narration` is too long or has control characters, or you're sending to the pool itself |
| 422 | `unknown_bank` | No bank has that `bank_code` |
| 422 | `invalid_account` | `account_number` isn't 10 digits or isn't a valid account at that bank. `response_code` `07` |
| 422 | `no_record` | The bank has no such account. `response_code` `25` |
| 422 | `bank_closed` | That bank is closed |
| 422 | `insufficient_funds` | The pool can't cover `total_debit_minor`. `response_code` `51` |
| 422 | `amount_too_large` | Adding the charges would pass the largest amount Beerus can hold |
| 409 | `bank_not_active` | Your bank isn't active |
| 502 | `bad_gateway` | NIBSS refused the name enquiry |
| 503 | `nibss_unavailable` | NIBSS can't be reached |
| 503 | `bank_unavailable` | That bank is down |

## POST /transfers

Send money from the pool.

```bash
curl -X POST -H "Authorization: Bearer BUSINESS_KEY" -H "Idempotency-Key: send_001" BUSINESS_API_URL/transfers \
  -d '{"bank_code":"000002","account_number":"0000000019","amount_minor":100000,"narration":"Refund 1042"}'
```

| Header | What it is |
|---|---|
| `Idempotency-Key` | Required. 1 to 64 letters, digits, `-` or `_`. It's the transfer's reference |

The body is the same as for [`POST /transfers/quote`](#post-transfersquote).

```json
{
  "kind": "nip",
  "from_bank": "bank-a",
  "from": "0000000029",
  "to_bank": "bank-b",
  "to": "0000000019",
  "to_name": "Tunde Bello",
  "session_id": "000001261204124225167874326467",
  "status": "success",
  "response_code": "00",
  "amount_minor": 100000,
  "fee_minor": 0,
  "vat_minor": 0,
  "stamp_duty_minor": 0,
  "total_debit_minor": 100000,
  "sender_balance_after_minor": 600000,
  "at": "2026-12-04T12:42:25.958+01:00"
}
```

The fields are the quote's, plus:

| Field | Type | What it is |
|---|---|---|
| `session_id` | string | The NIP session ID. Absent for an `internal` send |
| `status` | string | `success`, `pending` or `reversed` |
| `response_code` | string | `00` for success, `pending` while pending, or the NIP code that reversed it |
| `next_check_at` | string | When the bank next asks NIBSS about a pending send. Only when `pending` |

- `pending` means NIBSS gave no answer yet. It finishes with a `transfer.succeeded` or `transfer.failed` [webhook](Webhook-events).
- `reversed` means NIBSS answered with a failure and the debit was put back. A `transfer.failed` webhook follows.
- The same key with the same body returns the first answer and never sends twice.

| Status | Code | When |
|---|---|---|
| 400 | `invalid_request` | `Idempotency-Key` is missing or not 1 to 64 letters, digits, `-` or `_` |
| 422 | `idempotency_key_reused` | The key was already used with a different body |
| 422 | `account_restricted` | The pool account can't be debited. `response_code` `57` |
| 4xx | NIBSS's code | NIBSS refused the send and the debit was reversed. `response_code` `96`, and a `transfer.failed` webhook follows |

It can also return every error of [`POST /transfers/quote`](#post-transfersquote).

## GET /transfers/REFERENCE

A send's status, by its `Idempotency-Key`.

```bash
curl -H "Authorization: Bearer BUSINESS_KEY" BUSINESS_API_URL/transfers/send_001
```

```json
{
  "reference": "send_001",
  "kind": "nip",
  "session_id": "000001261204124225167874326467",
  "status": "success",
  "response_code": "00"
}
```

| Field | Type | What it is |
|---|---|---|
| `reference` | string | The `Idempotency-Key` |
| `kind` | string | `nip` or `internal` |
| `session_id` | string | The NIP session ID, once one was opened |
| `status` | string | `success`, `pending` or `failed` |
| `response_code` | string | The NIP code. Absent while `pending` |

A send refused before any debit is `failed` with the code it was refused with, such as `07`.

| Status | Code | When |
|---|---|---|
| 404 | `not_found` | No send has that reference |
| 503 | `nibss_unavailable` | NIBSS couldn't be asked about the session |

## POST /virtual-accounts

An account number for one of your customers. Money sent to it from another bank lands in your pool.

```bash
curl -X POST -H "Authorization: Bearer BUSINESS_KEY" BUSINESS_API_URL/virtual-accounts \
  -d '{"customer_ref":"cus_ada","name":"Ada Obi"}'
```

| Field | Type | What it is |
|---|---|---|
| `customer_ref` | string | Your ID for the customer. 1 to 64 letters, digits, `-` or `_` |
| `name` | string | The customer's name |

```json
{
  "customer_ref": "cus_ada",
  "account_number": "0000000036",
  "account_name": "My App/Ada Obi",
  "status": "active",
  "created_at": "2026-12-04T12:41:59.256+01:00"
}
```

| Field | Type | What it is |
|---|---|---|
| `customer_ref` | string | Your ID for the customer |
| `account_number` | string | The account number to give the customer |
| `account_name` | string | What name enquiry shows: `APP_NAME/CUSTOMER_NAME` |
| `status` | string | `active` or `closed` |
| `created_at` | string | When it was made |
| `closed_at` | string | When it was closed. Only once closed |

The same `customer_ref` and `name` return the same account, closed or not.

| Status | Code | When |
|---|---|---|
| 400 | `invalid_request` | The body isn't the shape above, or `customer_ref` isn't 1 to 64 letters, digits, `-` or `_` |
| 422 | `invalid_request` | `name` is empty |
| 422 | `customer_ref_taken` | That `customer_ref` already belongs to a different name |

## POST /virtual-accounts/CUSTOMER_REF/close

Close a virtual account. Later transfers to it are refused with `07`.

```bash
curl -X POST -H "Authorization: Bearer BUSINESS_KEY" BUSINESS_API_URL/virtual-accounts/cus_tunde/close
```

```json
{"customer_ref": "cus_tunde", "status": "closed"}
```

Closing it again gives the same answer.

| Status | Code | When |
|---|---|---|
| 404 | `not_found` | No virtual account has that `customer_ref` |

## GET /statement

The pool account's lines, oldest first.

```bash
curl -H "Authorization: Bearer BUSINESS_KEY" "BUSINESS_API_URL/statement?limit=2"
```

| Query | Type | What it is |
|---|---|---|
| `limit` | integer | Lines per page, 1 to 1000. Default 100 |
| `cursor` | string | `next_cursor` from the last page |

```json
{
  "data": [
    {
      "seq": 1,
      "amount_minor": 200000,
      "balance_after_minor": 200000,
      "posted_at": "2026-12-04T12:42:02.619+01:00",
      "value_date": "2026-12-04",
      "narration": "NIP TRF FRM Tunde Bello/Bank B/288882816363/Invoice 1042",
      "session_id": "000002261204124202288882816363",
      "account_number": "0000000036",
      "customer_ref": "cus_ada"
    },
    {
      "seq": 2,
      "amount_minor": 500000,
      "balance_after_minor": 700000,
      "posted_at": "2026-12-04T12:42:12.705+01:00",
      "value_date": "2026-12-04",
      "narration": "NIP TRF FRM Tunde Bello/Bank B/479602594144/Top up",
      "session_id": "000002261204124212479602594144",
      "account_number": "0000000029"
    }
  ],
  "next_cursor": "2"
}
```

| Field | Type | What it is |
|---|---|---|
| `seq` | integer | The line's number in the pool account |
| `amount_minor` | integer | Positive for money in, negative for money out |
| `balance_after_minor` | integer | The pool's balance after this line |
| `posted_at` | string | When it was posted |
| `value_date` | string | The value date, `YYYY-MM-DD` |
| `narration` | string | The narration |
| `session_id` | string | The NIP session ID. Only on NIP lines |
| `account_number` | string | The number a NIP credit was sent to: a virtual account or the pool. Only on NIP credits |
| `customer_ref` | string | The virtual account's `customer_ref`. Only on credits to a virtual account |
| `next_cursor` | string | Pass it as `cursor` for the next page. Absent on the last page |

| Status | Code | When |
|---|---|---|
| 422 | `invalid_request` | `limit` isn't a number from 1 to 1000 |
| 400 | `invalid_cursor` | `cursor` isn't a `next_cursor` |

## GET /credits/SESSION_ID

One NIP credit to your pool or a virtual account, in the same shape as the [`transfer.credited` webhook](Webhook-events#transfercredited). Use it to confirm a webhook before you credit your customer.

```bash
curl -H "Authorization: Bearer BUSINESS_KEY" BUSINESS_API_URL/credits/000002261204124202288882816363
```

```json
{
  "event": "transfer.credited",
  "session_id": "000002261204124202288882816363",
  "account_number": "0000000036",
  "customer_ref": "cus_ada",
  "amount_minor": 200000,
  "narration": "Invoice 1042",
  "from": {
    "name": "Tunde Bello",
    "account_number": "0000000019",
    "bank_code": "000002",
    "bank_name": "Bank B"
  },
  "credited_at": "2026-12-04T12:42:02.619+01:00"
}
```

| Status | Code | When |
|---|---|---|
| 404 | `not_found` | No credit to your accounts has that session ID, including refused ones |
