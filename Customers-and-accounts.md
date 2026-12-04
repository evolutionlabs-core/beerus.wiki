Create customers at a bank, open accounts for them, put cash in and take it out, and read statements.

Every command takes `--bank`. Leave it out inside a `beerus use` shell: see [Banks](Banks).

## Create a customer

```bash
beerus customer create --bank bank-a --name "Ada Obi" --phone 08031234567 --dob 1990-05-14 --username ada --password ada123
```

```
Created customer cus_twfpcoisp6zo5ay2bp3v, Ada Obi, at bank-a. BVN 22900000054.
Ada Obi can sign in to online banking as ada.
```

| Flag               | What it is                                                   |
| ------------------ | ------------------------------------------------------------ |
| `--name`           | Full name                                                    |
| `--phone`          | Phone number, such as `08031234567`. Saved as `2348031234567` |
| `--dob`            | Date of birth, as `YYYY-MM-DD`                               |
| `--username`       | Online banking username. Optional                            |
| `--password`       | Online banking password. Optional                            |
| `--password-stdin` | Read the password from standard input instead                |

NIBSS gives every customer a BVN. With a username and password, the customer can sign in to the bank's online banking site and link the bank through [Connect](Connect).

## Open an account

```bash
beerus account open --bank bank-a --customer ADA_ID --type savings
```

```
Opened tier 1 savings account 0000000012 for Ada Obi (cus_twfpcoisp6zo5ay2bp3v) at bank-a. Balance ₦0.00.
```

`--type` is `savings` or `current`. `--tier` is `1`, `2` or `3`, and is `1` when left out. The account number is a 10-digit NUBAN. A customer can have more than one account.

A tier sets how much the account can send and withdraw in a day, and the most it can hold:

| Tier | Sends and withdraws per day | Most it can hold |
| ---- | --------------------------- | ---------------- |
| 1    | ₦50,000                     | ₦300,000         |
| 2    | ₦200,000                    | ₦500,000         |
| 3    | ₦5,000,000                  | No cap           |

The limits come from section 16 of the CBN's July 2021 mobile money framework, applied to bank accounts. Beerus labels them a placeholder.

## Change an account's tier

```bash
beerus account tier ADA_ACCOUNT --bank bank-a --tier 2
```

```
Account 0000000012 at bank-a is now tier 2. Balance ₦0.00.
```

You can't move an account down while its balance is above the new cap:

```
beerus: Account 0000000012 holds ₦500,000.00 and tier 1 allows ₦300,000.00; withdraw ₦200,000.00 first or choose a higher tier.
```

## Put cash in and take it out

```bash
beerus deposit ADA_ACCOUNT --bank bank-a --amount 50000
beerus withdraw ADA_ACCOUNT --bank bank-a --amount 1500.50
```

```
Deposited ₦50,000.00 into account 0000000012 at bank-a. Balance ₦50,000.00.
Withdrew ₦1,500.50 from account 0000000012 at bank-a. Balance ₦48,499.50.
```

`--amount` is in naira, with at most two decimals: `50000`, `50,000` or `1500.50`.

You can't withdraw more than the balance. `--idempotency-key KEY` makes a rerun safe: the same key never moves money twice.

A deposit that would take the balance past the tier's cap is refused:

```
beerus: Account 0000000012 holds ₦250,000.00 and its tier allows ₦300,000.00; deposit ₦50,000.00 or less, or move it to a higher tier.
beerus: Account 0000000012 holds ₦300,000.00, the most its tier allows; move it to a higher tier first.
```

A withdrawal past the daily limit is refused too:

```
beerus: Account 0000000012 has used ₦150,000.00 of its ₦200,000.00 daily limit and ₦100,000.00 was asked for; withdraw ₦50,000.00 or less today.
```

## See customers and accounts

```bash
beerus customers --bank bank-a
beerus accounts --bank bank-a
beerus accounts --bank bank-a --customer ADA_ID
```

```
NUBAN       OWNER    CUSTOMER                  TYPE     TIER  STATUS  BALANCE
0000000012  Ada Obi  cus_twfpcoisp6zo5ay2bp3v  savings  1     active  ₦48,499.50
1 account on this page.
```

`--customer` shows one customer's accounts, which is also how you check a balance.

## Read a statement

```bash
beerus statement ADA_ACCOUNT --bank bank-a
```

```
DATE        TIME                      AMOUNT       BALANCE     NARRATION                                        SESSION
2026-12-04  Fri 4 Dec 2026 12:39 WAT  ₦50,000.00   ₦50,000.00  CASH DEPOSIT
2026-12-04  Fri 4 Dec 2026 12:39 WAT  −₦1,500.50   ₦48,499.50  CASH WITHDRAWAL
2026-12-04  Fri 4 Dec 2026 12:39 WAT  −₦10,000.00  ₦38,499.50  NIP TRF TO Tunde Bello/Bank B/848592128088/Rent  000001261204123934848592128088
2026-12-04  Fri 4 Dec 2026 12:39 WAT  −₦10.00      ₦38,489.50  NIP CHARGE 848592128088                          000001261204123934848592128088
2026-12-04  Fri 4 Dec 2026 12:39 WAT  −₦0.75       ₦38,488.75  VAT ON NIP CHARGE 848592128088                   000001261204123934848592128088
2026-12-04  Fri 4 Dec 2026 12:39 WAT  −₦50.00      ₦38,438.75  STAMP DUTY 848592128088                          000001261204123934848592128088
6 entries on this page.
```

`BALANCE` is the balance after each line. `--from` and `--to` take dates as `YYYY-MM-DD`.

## Lists are paged

`customers`, `accounts` and `statement` show one page at a time. `--limit` sets the page size, from 1 to 1000. Pass the `next_cursor` from the last page as `--cursor` for the next one. `--json` prints the raw response, including `next_cursor`.

## Close an account or a customer

```bash
beerus account close ADA_ACCOUNT --bank bank-a
beerus customer close ADA_ID --bank bank-a
```

An account must be empty before it closes. A customer must have no open accounts.

```
beerus: Account balance is not zero: account 0000000043 holds ₦1,000.00; move it out by transfer or cash first.
```

## Next

Send money to another account: [Transfers](Transfers).
