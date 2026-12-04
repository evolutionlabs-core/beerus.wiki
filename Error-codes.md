Every code Beerus can answer with: NIP response codes, transfer statuses and the `code` in API errors.

## NIP response codes

Transfers and name enquiries carry a two-digit NIP response code. It's the same in the CLI, the [Business API](Business-API) and [webhooks](Webhooks).

| Code | Meaning            | When Beerus returns it                                                                                                                                   |
| ---- | ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `00` | Success            | The account was credited, or name enquiry found the account                                                                                              |
| `07` | Invalid account    | The account number isn't 10 digits or fails the bank's check, the account is closed, or a transfer names an account that doesn't exist. Name enquiry also gives `07` for a frozen account |
| `25` | No record          | Name enquiry finds no account with that number. A status check gives `25` when the receiving bank never credited the session                            |
| `51` | Insufficient funds | The sender's balance and overdraft don't cover the amount and its charges                                                                               |
| `57` | Restricted         | The sending account is closed, frozen or post-no-debit, or the receiving account is frozen                                                               |
| `61` | Over limit         | The sending account reached its daily limit, the receiving account would go past its tier's balance cap, or the send would take the sending bank past its NIBSS net debit cap |
| `91` | Unavailable        | NIBSS or the receiving bank can't be reached, or a bank is closed or not active                                                                          |
| `96` | System error       | Anything else: a bad request, an unknown bank code, an amount too large to add charges to, a reused idempotency key, NIBSS refusing the send, or a credit that would overflow the receiving account |

## Transfer statuses

| Status     | Meaning                                                                    | Where you see it                                                          |
| ---------- | -------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `success`  | The money arrived. Code `00`                                               | Everywhere                                                                |
| `pending`  | No final answer yet. The sending bank keeps checking with NIBSS            | Everywhere                                                                |
| `failed`   | It didn't go through, and any debit was reversed. Carries the NIP code     | `GET /business/v1/transfers/REFERENCE` and the `transfer.failed` webhook |
| `reversed` | NIBSS answered with a failure code, and the debit and charges were reversed | The answer to `POST /business/v1/transfers`. `beerus transfer` prints it as failed |

See [Transfers](Transfers) for how a pending transfer finishes.

### NIBSS sessions

A NIBSS session's `status` is `pending` or its final NIP code. Its `outcome` says what happened at the receiving bank:

| Outcome    | Meaning                                                                    |
| ---------- | -------------------------------------------------------------------------- |
| `credited` | The account was credited. Status `00`                                      |
| `failed`   | It wasn't. Status is the failure code                                      |
| `unknown`  | The receiving bank gave no answer. Status stays `pending` until a status check settles it |

`beerus fault timeout --outcome` takes the same three words. See [Faults](Faults).

## API errors

Every API error has one shape. Branch on `code`, never on `message`.

```json
{"error": {"code": "unauthenticated", "message": "Send your business key as Authorization: Bearer BUSINESS_KEY.", "request_id": "req_jc6e66ye8g0etjfm"}}
```

The CLI talks to a control API with the same shape, but prints only the message: `beerus: <message>`.

### Business API

**Since 0.4.0**

When a quote or send is refused, the body also has the NIP `response_code` and the `session_id`.

| Status | Code                     | When                                                                                                    |
| ------ | ------------------------ | ------------------------------------------------------------------------------------------------------- |
| 400    | `invalid_request`        | The body isn't valid JSON, the `Idempotency-Key` or `customer_ref` is missing or bad, `account_number` isn't 10 digits, or `amount_minor` isn't above zero |
| 400    | `invalid_cursor`         | The `cursor` isn't one from the last page                                                               |
| 401    | `unauthenticated`        | The key is missing or wrong                                                                             |
| 404    | `not_found`              | No such endpoint, transfer reference, virtual account or credit                                         |
| 409    | `bank_closed`            | Your bank is closed                                                                                     |
| 409    | `bank_not_active`        | Your bank isn't active, so it can't send                                                                |
| 422    | `invalid_request`        | The narration is too long or has control characters, the from and to accounts are the same, the virtual account name is empty, or `limit` is out of range |
| 422    | `invalid_account`        | The account number isn't valid at that bank, or doesn't exist                                           |
| 422    | `no_record`              | The bank has no account with that number                                                                |
| 422    | `unknown_bank`           | No bank has that `bank_code`                                                                            |
| 422    | `bank_closed`            | The receiving bank is closed                                                                            |
| 422    | `insufficient_funds`     | The pool can't cover the amount and its charges                                                         |
| 422    | `account_restricted`     | The pool account can't be debited                                                                       |
| 422    | `balance_cap`            | The account would hold more than its tier allows                                                        |
| 422    | `amount_too_large`       | The amount is too large to add the charges to                                                           |
| 422    | `invalid_amount`         | The transfer would take a balance past the largest amount an account can hold                           |
| 422    | `idempotency_key_reused` | The `Idempotency-Key` was used for a different transfer                                                 |
| 422    | `customer_ref_taken`     | That `customer_ref` already belongs to another name                                                     |
| 422    | `nubans_used`            | The bank has no account numbers left                                                                    |
| 4xx    | NIBSS's code             | NIBSS refused the send. Nothing was debited, and `response_code` is `96`                                |
| 500    | `internal_error`         | Something went wrong in the bank                                                                        |
| 502    | `bad_gateway`            | NIBSS refused the name enquiry                                                                          |
| 503    | `unavailable`            | Your bank is down, not ready, or can't reach NIBSS                                                      |
| 503    | `bank_unavailable`       | The receiving bank can't be reached, or your bank's books aren't open yet                               |
| 503    | `nibss_unavailable`      | NIBSS can't be reached, or couldn't be asked about a transfer's status                                  |

With a `drop-response` [fault](Faults), a `POST /business/v1/transfers` that went through gets no answer. The connection is cut after 30 seconds.

### Bank and control API

The CLI's calls to a bank. Deposits, withdrawals and transfers can return:

| Status | Code            | When                                                                                  |
| ------ | --------------- | ------------------------------------------------------------------------------------- |
| 422    | `balance_cap`   | The account would hold more than its tier allows                                      |
| 422    | `daily_limit`   | The sending account reached its daily limit                                           |
| 504    | `no_answer`     | A transfer went through but the bank's answer was lost. Rerun it with the same `Idempotency-Key`. See [Faults](Faults#drop-the-answer) |

A refused transfer also has the NIP `response_code` `61`.

### Connect partner API

See [Connect](Connect).

| Status | Code                     | When                                                                                                   |
| ------ | ------------------------ | ------------------------------------------------------------------------------------------------------ |
| 400    | `invalid_request`        | The body isn't valid JSON, a write has no `Idempotency-Key`, `Beerus-Access-Token` is missing, `redirect_uri` isn't registered, `state` is over 512 characters, or `limit` or `as_of` is bad |
| 400    | `invalid_cursor`         | The cursor can't be read, or belongs to another account                                                |
| 401    | `unauthenticated`        | The client ID or secret is missing or wrong                                                            |
| 401    | `invalid_access_token`   | The `access_token` is unknown, another partner's, or for a removed connection                         |
| 404    | `not_found`              | No such endpoint, link session, account or connection                                                  |
| 404    | `invalid_public_token`   | The `public_token` is unknown, used or expired                                                         |
| 409    | `conflict`               | You repeated an exchange that issued an `access_token`. The token is never sent twice                  |
| 409    | `cursor_reset`           | Beerus was reset or replaced after an unclean shutdown. Sync again with no cursor                      |
| 409    | `connection_revoked`     | The connection was revoked                                                                             |
| 409    | `reauth_required`        | The customer must consent again                                                                        |
| 409    | `link_session_expired`   | The link session behind the `public_token` isn't authorised                                            |
| 413    | `invalid_request`        | The body is over 1 MiB                                                                                 |
| 422    | `invalid_request`        | `user_id` is missing or over 128 characters, or `institution_id` isn't a bank in this setup            |
| 422    | `idempotency_key_reused` | The `Idempotency-Key` was used with a different request                                                |
| 422    | `as_of_out_of_range`     | `as_of` is outside the dates Connect holds                                                             |
| 429    | `rate_limited`           | Too many requests, or a refresh asked for too soon. See `Retry-After`                                  |
| 500    | `internal_error`         | Something went wrong in Connect                                                                        |
| 502    | `bank_error`             | The bank didn't accept the revocation when you removed a connection                                    |
| 503    | `institution_down`       | The bank can't be reached                                                                              |
| 503    | `not_ready`              | Connect is still registering with NIBSS. Try again in a minute                                         |
