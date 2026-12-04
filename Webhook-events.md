The reference for the webhooks a bank sends a [business](Businesses): every event's fields and the headers. To receive and check them, see [Webhooks](Webhooks).

**Since 0.4.0**

## Request

Each webhook is a `POST` of a JSON body to the business's `--webhook-url`, with these headers:

| Header | Value |
|---|---|
| `Content-Type` | `application/json` |
| `User-Agent` | `Beerus-Business-Webhooks/1` |
| `webhook-id` | The webhook's ID, the same on every retry. `transfer.credited:SESSION_ID` for a credit, `EVENT:BUSINESS_ID:REFERENCE` for a send |
| `webhook-timestamp` | When this attempt was signed, in Unix seconds. New on each retry |
| `webhook-signature` | `v1a,` and a base64 Ed25519 signature of `webhook-id.webhook-timestamp.body` |

```
webhook-id: transfer.credited:000002261204124202288882816363
webhook-timestamp: 1796384523
webhook-signature: v1a,E3pTSAqvWfUH0bPMKc0uilQN0cO4zaOjDjm7XfGd2lTyNj/fYqfekn9VUuz2ijwcRi0jkpED2uyhth+IQ1H2BQ==
```

The order of the fields and the spacing in the body aren't fixed, so check the signature against the raw bytes, not re-encoded JSON. The bank waits 10 seconds for an answer.

## transfer.credited

A NIP transfer from another bank was credited to the pool or a virtual account. Money moved into the pool from the same bank sends no webhook.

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

| Field | Type | What it is |
|---|---|---|
| `event` | string | `transfer.credited` |
| `session_id` | string | The 30-digit NIP session ID |
| `account_number` | string | The number the money was sent to: a virtual account or the pool |
| `customer_ref` | string | The virtual account's `customer_ref`. Absent when the money went to the pool |
| `amount_minor` | integer | The amount credited, in kobo |
| `narration` | string | The payer's narration |
| `from.name` | string | The payer's name |
| `from.account_number` | string | The payer's account number |
| `from.bank_code` | string | The payer's bank's NIP code |
| `from.bank_name` | string | The payer's bank's name |
| `credited_at` | string | When the money was credited, RFC 3339 in Lagos time |

`GET /credits/SESSION_ID` returns the same fields. See [Business API](Business-API#get-creditssession_id).

## transfer.succeeded

A NIP send from the pool reached the other bank, whether NIBSS answered at once or later. Same-bank sends send no webhook.

```json
{
  "event": "transfer.succeeded",
  "reference": "send_001",
  "session_id": "000001261204124225167874326467",
  "response_code": "00",
  "finished_at": "2026-12-04T12:42:25.976+01:00"
}
```

| Field | Type | What it is |
|---|---|---|
| `event` | string | `transfer.succeeded` |
| `reference` | string | The `Idempotency-Key` the send was made with |
| `session_id` | string | The 30-digit NIP session ID |
| `response_code` | string | `00` |
| `finished_at` | string | When the bank saw the send finish, RFC 3339 in Lagos time |

## transfer.failed

A NIP send from the pool failed after the debit, and the debit was reversed. This happens when NIBSS answers with a failure, at once or later, or refuses the send. Sends refused before any debit send no webhook.

The fields are the same as `transfer.succeeded`, with `event` set to `transfer.failed`. `response_code` is the NIP code the send failed with, or `96` when NIBSS refused it. The codes are on [Error codes](Error-codes).
