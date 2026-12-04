Save your banks and partner apps in a YAML file, change it, and apply it. Use it to share a setup or start the same one on another machine.

## Save the running setup

```bash
beerus export -o setup.yaml
```

```yaml
apiVersion: beerus.dev/v1
kind: Setup
metadata:
  name: beerus
spec:
  nip:
    sessions: 4
    tsq_after: 2m
  banks:
    - id: bank-a
      name: Bank A
      type: commercial
    - id: bank-b
      name: Bank B
      type: digital
  partners:
    - id: myapp
      name: myapp
      redirect_uris:
        - http://localhost:3000/callback
```

Without `-o`, it prints the file.

## Change it

Edit the file, then see what would change:

```bash
beerus diff -f setup.yaml
```

```
Setup beerus

  ~ setup beerus      update   nip.tsq_after 2m → 20s; holidays.add +2026-12-26
  ~ bank bank-b       update   net_debit_cap default → 1,000,000,000.00
  + bank bank-c       create   commercial, NIP 000003 (allocated), NUBAN 003 (allocated)

Plan: 1 to create, 2 to update.
```

`diff` exits with `0` when nothing changes and `2` when something would. Then apply it:

```bash
beerus apply -f setup.yaml
```

A bank or partner that's in Beerus but not in the file is left alone. Add `--prune` to remove it. Removing a bank that holds money needs a money decision, the same as [closing a bank](Banks#close-a-bank): `--money`, `--to` and `--customer` on the command, or `on_remove` in the file.

| Flag           | What it does                                                         |
| -------------- | -------------------------------------------------------------------- |
| `-f`           | The file. `setup.yaml` in `.beerus` when left out                    |
| `--prune`      | Removes banks and partners that aren't in the file                   |
| `--money`, `--to`, `--customer` | The money decision for banks being removed or closed |
| `--settle-now` | Runs an extra settlement session for banks that are closing          |
| `--wait`       | How long to wait for the changes. `0` doesn't wait. 5 minutes by default |

## Start from a file

```bash
beerus init -f setup.yaml
beerus up
```

Or apply it when Beerus starts: `beerus up -f setup.yaml`.

## When the file is wrong

Beerus checks the whole file before changing anything and says where the problem is:

```
beerus: setup.yaml:30:7: banks[bank-b].type "digtal" is not a bank type. Use commercial, digital or microfinance.
```

## Fields

### `spec.nip`

| Field       | What it is                                                                            | Default |
| ----------- | ------------------------------------------------------------------------------------- | ------- |
| `sessions`  | Settlement cutoffs a day. Must split the day into whole minutes, such as 1, 2, 4, 6, 12 or 24 | `4`     |
| `tsq_after` | How long NIBSS waits before asking what happened to a timed-out transfer              | `2m`    |

### `spec.holidays`

| Field    | What it is                                      |
| -------- | ----------------------------------------------- |
| `add`    | Extra holidays, as `YYYY-MM-DD`                 |
| `remove` | Holidays to treat as business days              |

Beerus knows New Year's Day, Workers' Day, Independence Day and Christmas Day. Add the rest yourself. No settlement runs on a holiday: see [Settlement](Settlement).

### `spec.banks[]`

| Field                 | What it is                                                                  |
| --------------------- | --------------------------------------------------------------------------- |
| `id`                  | 2 to 31 lowercase letters, digits or hyphens, starting with a letter        |
| `name`                | The bank's name                                                             |
| `type`                | `commercial`, `digital` or `microfinance`                                   |
| `settles_through`     | For a microfinance bank, the bank it settles through                        |
| `state`               | `active`, `suspended` or `closed`. `closed` needs `on_remove`               |
| `nip_code`, `nuban_code` | Beerus assigns these. Set them only to pin a code                        |
| `net_debit_cap_minor` | The bank's net debit cap in kobo. A placeholder default when left out       |
| `collateral_minor`    | The bank's collateral in kobo, shown in `nip positions`                     |
| `open_banking`        | How the bank treats [Connect](Connect): see below                           |
| `on_remove`           | What happens to the money when the bank is closed or removed: see below     |

`open_banking`:

| Field               | What it is                                              | Default |
| ------------------- | ------------------------------------------------------- | ------- |
| `consent_months`    | How long a customer's consent lasts                     | `12`    |
| `refresh_days`      | How long a refresh token lasts                          | `372`   |
| `dormant_days`      | Days without use before a connection goes dormant       | `180`   |
| `assertion_seconds` | How long a client assertion is valid                    | `300`   |
| `access_seconds`    | How long an access token lasts, from 130 to 3600        | `600`   |

`on_remove`:

```yaml
on_remove:
  money: transfer
  to: bank-a
  customers:
    cus_twfpcoisp6zo5ay2bp3v: payout
```

`money` is `transfer`, `payout` or `leave`, as in [Banks](Banks#close-a-bank). `to` is needed only for `transfer`. `customers` gives one customer a different choice.

### `spec.partners[]`

Partner apps for [Connect](Connect).

| Field           | What it is                                           |
| --------------- | ---------------------------------------------------- |
| `id`            | 1 to 40 lowercase letters, digits or hyphens         |
| `name`          | The name on the consent screen                       |
| `legal_name`    | The legal name on the consent screen                 |
| `purpose`       | Why the app wants the data                           |
| `redirect_uris` | Where Connect may send the browser back to           |
| `webhook_url`   | Where Connect sends webhooks                         |

A partner's secret is never in the file. It's in `.beerus/partners/ID/secret`.

### `spec.connect`

The name and IDs Connect shows on its consent screen: `legal_name`, `brand_name`, `registry_id` and `cac_number`.

## What isn't in the file

Customers, accounts, balances and [businesses](Businesses) live in each bank's database, not in the setup file. The database URL and ports are per machine, in `.beerus/local.yaml`.

Check that two machines run the same setup with `beerus verify`, which prints the setup's hash.
