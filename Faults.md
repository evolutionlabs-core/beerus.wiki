Make a bank go down, a transfer time out, an answer go missing or settlement wait, to test how your app handles it. Each fault applies to one bank.

## See and clear faults

```bash
beerus fault list
beerus fault clear --bank bank-b
```

```
ID                        BANK    WHAT
flt_0ea844f261434a843985  bank-b  the next transfer times out (outcome credited)
```

`clear` ends every fault on that bank. A `beerus use` shell shows the bank's faults when it opens.

## Take a bank down

```bash
beerus fault down --bank bank-b --for 10m
```

```
Fault flt_cb27b86757c80ba814e5 on bank-b: down until Fri 4 Dec 2026 12:57 WAT.
```

Leave out `--for` and the bank stays down until you clear it. While it's down, transfers to it are refused before any debit, and name enquiry answers `91`:

```
beerus: Bank B is not available right now, so nothing was debited.
```

## Time out a transfer

```bash
beerus fault timeout --bank bank-b --outcome credited
```

The next transfer to Bank B gets no answer, so the sender sees it as pending:

```
Session 000001261204124711088678379804: pending. Beerus will check with NIBSS at Fri 4 Dec 2026 12:49 WAT. Run beerus nip status 000001261204124711088678379804.
```

`--outcome` says what really happened at Bank B:

| `--outcome` | What happened                                                                     |
| ----------- | --------------------------------------------------------------------------------- |
| `credited`  | Tunde was credited. NIBSS's check finds it, and the transfer succeeds             |
| `failed`    | Tunde wasn't credited. The check fails with code `25` and Ada's debit is reversed |
| `unknown`   | The same as `failed` at Bank B                                                    |

`--count N` times out the next N calls NIBSS makes to Bank B. Its checks count too, so with a count above 1 a check can time out and the transfer stays pending until the next one.

NIBSS checks after `tsq_after`, 2 minutes by default. `beerus nip status SESSION_ID` checks now:

```
Session 000001261204124711088678379804: was pending; now success at Fri 4 Dec 2026 12:47 WAT
```

### Find out sooner

To make NIBSS check sooner, lower `tsq_after` in your setup file:

```bash
beerus export -o setup.yaml
```

Set `tsq_after: 20s` under `spec.nip`, then:

```bash
beerus apply -f setup.yaml
```

See [Setup file](Setup-file).

## Drop the answer

**Since 0.4.0**

```bash
beerus fault drop-response --bank bank-a
```

The next transfer sent from Bank A goes through, but the answer never reaches the caller. It applies to transfers made with `beerus transfer` and to `POST /transfers` on the [Business API](Business-API). Only a successful answer is dropped. `beerus transfer` gives up after 10 seconds. A business API call gets no answer and its connection is cut after 30 seconds.

```bash
beerus transfer --from ADA_ACCOUNT --from-bank bank-a --to TUNDE_ACCOUNT --to-bank bank-b --amount 400
```

```
beerus: Bank A got the request but sent no answer, so it may have gone through. Retry with the same idempotency key to get the result. The key is idk_xa4qqe7n9bxt0z40.
```

The money moved anyway. The key in the message is the one to send again, even if you didn't give one: `beerus transfer` makes a key when you leave `--idempotency-key` out, and prints it when the answer is lost. Send the same transfer again with that key to get the real answer. Nothing moves twice:

```bash
beerus transfer --from ADA_ACCOUNT --from-bank bank-a --to TUNDE_ACCOUNT --to-bank bank-b --amount 400 --idempotency-key idk_xa4qqe7n9bxt0z40
```

```
Sending ₦400.00 to Tunde Bello at Bank B.
Session 000001261204171618501806137804: success at Fri 4 Dec 2026 17:16 WAT
No charges. Total debit ₦400.00. Balance ₦49,600.00.
```

Ada was debited ₦400 once, not twice.

The control API answers `504 no_answer`. Rerun the request with the same `Idempotency-Key` header and it answers `200` with `Idempotent-Replayed: true`:

```json
{"error":{"code":"no_answer","message":"Bank A got the request but sent no answer, so it may have gone through. Retry with the same idempotency key to get the result.","request_id":"req_xxtqxc5qwbfg3c6e"}}
```

A bank that can't be reached at all answers `503 unavailable` instead.

## Hold settlement

**Since 0.4.0**

```bash
beerus fault settlement-delay --bank bank-b --for 2h
```

```
Fault flt_8cd6c5324f9c799eab7a on bank-b: settlement held until Fri 4 Dec 2026 14:47 WAT.
```

Bank B's customers are still credited, but every transfer to or from Bank B stays out of settlement until the hold ends. Then it settles at the next cutoff. `beerus nip settle-now` skips it, and `beerus nip settlement` lists it under `delayed`:

```json
{
  "delayed": [
    { "bank_id": "bank-b", "transfers": 5, "until_at": "2026-12-04T14:47:41.479+01:00" }
  ],
  "problems": [],
  "sessions": 5
}
```

The hold lives in NIBSS's memory, so restarting Beerus ends it. A bank that's closing can't be held. See [Settlement](Settlement).

## Faults and closing a bank

A bank with a fault can't have its money moved when it, or the bank receiving its money, closes. Clear the fault first. See [Banks](Banks#close-a-bank).

## Try them in an app

[Beerus Fintech](https://github.com/evolutionlabs-core/beerus-fintech) shows how an app handles each fault.
