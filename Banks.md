Create banks, see their state, pause them, and close or delete them.

## Create a bank

```bash
beerus bank create --name "Bank A"
beerus bank create --name "Bank B" --type digital
```

| Flag                | What it is                                                                     |
| ------------------- | ------------------------------------------------------------------------------ |
| `--name`            | The bank's name                                                                |
| `--id`              | The bank's ID. Made from the name when left out: `Bank A` becomes `bank-a`     |
| `--type`            | `commercial` (the default), `digital` or `microfinance`                        |
| `--settles-through` | For a microfinance bank, the commercial or digital bank it settles through     |

You'll see each step, then:

```
Bank A is ready (2.3s) at http://bank-a.localhost:7445
```

That address is the bank's online banking site. Beerus gives each bank a NIP code and a NUBAN code. Commercial and digital banks get `000001`, `000002` and so on. Microfinance banks get `090` codes.

An ID is 2 to 31 lowercase letters, digits or hyphens, starting with a letter.

### A microfinance bank

```bash
beerus bank create --name "Lapo MFB" --type microfinance --settles-through bank-a
```

It settles through Bank A's CBN account.

## See your banks

```bash
beerus get banks
```

```
ID      NAME    PHASE   READY  GEN  MESSAGE
bank-a  Bank A  active  yes    1
bank-b  Bank B  active  yes    1
```

| Command                         | What it shows                                                           |
| ------------------------------- | ----------------------------------------------------------------------- |
| `beerus get banks`              | Every bank, its phase and whether it's ready                            |
| `beerus bank list`              | The same as JSON, with each bank's ports, database and setup steps. `--state active` shows only one state |
| `beerus describe bank bank-a`   | One bank: its NIP code, NUBAN code, database and ports                  |
| `beerus nip participants`       | The banks NIBSS knows, with their NIP codes                             |
| `beerus info`                   | Every address Beerus is running                                         |

## Pick a bank to work in

```bash
beerus use bank-a
```

```
Using Bank A. Type exit to leave.
```

This opens a shell where every command uses Bank A, so you can leave out `--bank`. The prompt shows the bank. Run `beerus use bank-b` inside it to switch, and `exit` to leave.

## Suspend a bank

```bash
beerus bank suspend bank-b
beerus bank resume bank-b
```

Each prints the bank as JSON. A suspended bank stays in NIBSS's directory, but NIBSS refuses transfers to and from it with code `91` until you resume it. Nothing is debited:

```
beerus: Bank B is not available right now, so nothing was debited.
```

Its customers' money stays where it is. A closed bank can't be suspended or resumed.

To make a bank fail for a short time instead, use [Faults](Faults).

## Close a bank

```bash
beerus bank close bank-b --money transfer --to bank-a --yes
```

Closing leaves NIBSS, settles what the bank owes, and decides what happens to its customers' money:

| `--money`  | What happens                                                         |
| ---------- | -------------------------------------------------------------------- |
| `transfer` | Every balance moves to a new account at the `--to` bank              |
| `payout`   | The insured part of each balance is paid out in cash                 |
| `leave`    | The money stays on frozen accounts                                   |

| Flag                 | What it does                                                             |
| -------------------- | ------------------------------------------------------------------------ |
| `--to`               | The bank that receives transferred money                                 |
| `--customer ID=CHOICE` | A different choice for one customer, such as `cus_1=payout`. Repeatable |
| `--settle-now`       | Runs an extra settlement session instead of waiting for the next cutoff  |
| `--wait`             | How long to wait for the bank to finish. `0` doesn't wait. 5 minutes by default |
| `--yes`              | Skips typing the bank's ID to confirm                                    |

If the bank holds money and you don't choose, nothing moves:

```
beerus: bank-c needs a money decision. Add --money transfer, payout or leave
```

Moving the money is a NIP transfer, so the bank waits for the next settlement cutoff before it finishes closing. `beerus get banks` shows what it's waiting for. Add `--settle-now`, or run `beerus nip settle-now`, to finish sooner. A bank with businesses can't be closed: remove them first with `beerus business remove` (see [Businesses](Businesses)).

Insurance covers up to ₦5,000,000 per customer at a commercial or digital bank and ₦2,000,000 at a microfinance bank.

## Delete a bank

```bash
beerus bank purge bank-b --yes
```

Closes the bank if it isn't closed yet, then deletes its database with every customer, account and statement. It takes the same flags as `close`. **It can't be undone.**

## In a setup file

Banks can also be listed in a [Setup file](Setup-file) and created with `beerus apply`.
