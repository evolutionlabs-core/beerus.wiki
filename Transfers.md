Send money between accounts, at the same bank or another one, and check a transfer or the name on an account.

## Send money

```bash
beerus transfer --from ADA_ACCOUNT --from-bank bank-a --to TUNDE_ACCOUNT --to-bank bank-b --amount 10000 --narration "Rent"
```

```
Sending ₦10,000.00 to Tunde Bello at Bank B.
Session 000001261204123934848592128088: success at Fri 4 Dec 2026 12:39 WAT
Charges: fee ₦10.00, VAT ₦0.75 and stamp duty ₦50.00. Total debit ₦10,060.75. Balance ₦38,438.75.
```

| Flag                | What it is                                                                       |
| ------------------- | -------------------------------------------------------------------------------- |
| `--from`            | The paying account                                                               |
| `--from-bank`       | The paying bank. Left out inside a `beerus use` shell                            |
| `--to`              | The receiving account                                                            |
| `--to-bank`         | The receiving bank. The paying bank when left out                                |
| `--amount`          | Naira, such as `10000` or `2500.50`                                              |
| `--narration`       | The text on both statements                                                      |
| `--dry-run`         | Shows the charges and the balance after, and sends nothing                       |
| `--idempotency-key` | Makes a rerun safe. The same key never sends twice. A new key is made when left out |
| `--json`            | Prints the result as JSON                                                        |

A transfer to another bank is a NIP transfer: the paying bank sends it through NIBSS, the receiving bank credits the account, and each gets a session ID. It settles between the banks later: see [Settlement](Settlement).

A transfer within one bank moves the money at once, with no charges and no NIBSS session:

```
Moved ₦1,000.00 from 0000000012 to 0000000043, Ada Obi, at Fri 4 Dec 2026 12:42 WAT. Balance ₦27,378.00.
```

## See the charges first

```bash
beerus transfer --from ADA_ACCOUNT --from-bank bank-a --to TUNDE_ACCOUNT --to-bank bank-b --amount 10000 --dry-run
```

```
Sending ₦10,000.00 to Tunde Bello at Bank B.
Charges: fee ₦10.00, VAT ₦0.75 and stamp duty ₦50.00. Total debit ₦10,060.75. Balance after ₦38,438.75.
This was a quote. Nothing was sent.
```

The sender pays every charge. Each is its own line on the sender's statement.

| Charge      | Amount                                                          |
| ----------- | --------------------------------------------------------------- |
| NIP fee     | Free up to ₦5,000, ₦10 up to ₦50,000, ₦50 above                 |
| VAT         | 7.5% of the fee                                                 |
| Stamp duty  | ₦50 on transfers of ₦10,000 and above                           |

The fees follow the CBN's April 2026 exposure draft of the Guide to Charges. A transfer within one bank has none of them.

## Limits

A customer account can send and withdraw up to its tier's daily limit: ₦50,000, ₦200,000 or ₦5,000,000. See the [tier table](Customers-and-accounts#open-an-account). Beyond that:

```
beerus: Account 0000000012 has used ₦40,000.00 of its ₦50,000.00 daily limit and ₦20,000.00 was asked for; send ₦10,000.00 or less today.
```

Charges don't count toward the daily limit.

An account also can't hold more than its tier's cap. A NIP transfer that would take the receiving account past it fails with code `61`, and the debit and charges are reversed:

```
Sending ₦5,000.00 to Tunde Bello at Bank B.
Session SESSION_ID: failed with code 61. The debit and its charges were reversed at Fri 4 Dec 2026 12:39 WAT. Balance ₦1,000,000.00.
```

A transfer within one bank that would do the same is refused, and nothing is debited:

```
beerus: The receiving account would hold more than its tier allows, so nothing was debited.
```

The limits come from section 16 of the CBN's July 2021 mobile money framework, applied to bank accounts. Beerus labels them a placeholder. A business's pool account has no daily limit and no cap: see [Businesses](Businesses).

## When it doesn't go through

| Result                    | What happened                                                                          |
| ------------------------- | -------------------------------------------------------------------------------------- |
| `success`                 | Tunde was credited                                                                     |
| `pending`                 | The answer didn't come back in time. NIBSS checks what happened later                  |
| `failed with code CODE`   | The receiving bank refused it. The debit and charges were reversed                     |
| An error, nothing debited | Refused before any money moved, such as an account that doesn't exist                 |

A pending transfer looks like this:

```
Sending ₦10,000.00 to Tunde Bello at Bank B.
Session SESSION_ID: pending. Beerus will check with NIBSS at Fri 4 Dec 2026 12:47 WAT. Run beerus nip status SESSION_ID.
Charges: fee ₦10.00, VAT ₦0.75 and stamp duty ₦50.00. Total debit ₦10,060.75. Balance ₦38,438.75.
```

NIBSS asks the receiving bank what happened after `tsq_after`, 2 minutes by default (set it in the [Setup file](Setup-file)). If Tunde was credited, the transfer succeeds. If not, Ada's debit is reversed. To make a transfer time out on purpose, see [Faults](Faults). The NIP codes are on [Error codes](Error-codes).

If your own command timed out, run it again with the same `--idempotency-key`. You get the first answer back, and the money moves once.

## Check a transfer

```bash
beerus nip status SESSION_ID
```

```
Session 000001261204123934848592128088: success at Fri 4 Dec 2026 12:39 WAT
Amount ₦10,000.00 from 0000000012 (bank code 000001) to 0000000019 (bank code 000002), started at Fri 4 Dec 2026 12:39 WAT.
```

This asks NIBSS now, instead of waiting for its next check.

## Look up a name

```bash
beerus nip name-enquiry BANK_CODE TUNDE_ACCOUNT
```

```json
{
  "account_name": "Tunde Bello",
  "account_number": "0000000019",
  "bank_code": "000002",
  "bank_name": "Bank B",
  "message": "Successful.",
  "response_code": "00"
}
```

Banks are named by their NIP code here. `beerus nip participants` lists them.

## Only setup banks exist

A transfer to a bank that isn't in this Beerus fails, and so does one to an account number the bank doesn't have. Nothing is debited:

```
beerus: Find bank "bank-z": not in the NIBSS directory.
beerus: That is not a valid account at Bank B, so nothing was debited.
```
