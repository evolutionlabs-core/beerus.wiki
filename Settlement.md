See what banks owe each other after NIP transfers, settle it at the CBN, and check that it balances.

## How it works

A NIP transfer credits the customer at once, but the banks haven't paid each other yet. NIBSS keeps a running position for each bank: what it sent minus what it received. At each settlement cutoff, NIBSS nets every bank's open transfers into one settlement session and the CBN moves the money between the banks' settlement accounts.

There are 4 cutoffs a day by default: 06:00, 12:00, 18:00 and midnight, Lagos time. They run only on business days, so weekends and public holidays wait for the next business day. Change the number with `spec.nip.sessions` and the holidays with `spec.holidays` in the [Setup file](Setup-file).

A microfinance bank has no CBN account of its own. It settles through the bank named in `--settles-through`: see [Banks](Banks).

## See each bank's position

```bash
beerus nip positions
```

```
BANK    CODE    POSITION    OPEN IN     OPEN OUT    HEADROOM           SETTLES
bank-a  000001  ₦20,000.00  ₦0.00       ₦20,000.00  ₦4,999,980,000.00  Thu 10 Dec 2026 18:00 WAT
bank-b  000002  ₦0.00       ₦20,000.00  ₦0.00       ₦5,000,000,000.00  Thu 10 Dec 2026 18:00 WAT
```

| Column     | What it is                                                     |
| ---------- | -------------------------------------------------------------- |
| `POSITION` | What the bank owes now: open out minus open in, never below zero |
| `OPEN IN`  | Received and not settled yet                                   |
| `OPEN OUT` | Sent and not settled yet                                       |
| `HEADROOM` | How much more it can send before its net debit cap             |
| `SETTLES`  | The next cutoff                                                |

Add `--json` for the full response, with money in kobo. It also has `net_debit_cap_minor`, `cap_source` (`default`, or `configured` when the setup file sets the cap) and `collateral_minor`.

## The net debit cap

A transfer that would take a bank past its cap is refused with code `61`, and nothing is debited. The default cap is ₦5,000,000,000 for commercial and digital banks and ₦500,000,000 for microfinance banks. Set your own with `net_debit_cap_minor` on a bank in the [Setup file](Setup-file).

The net debit caps and CBN opening balances are Beerus placeholders, not CBN or NIBSS figures.

The daily limits and balance caps on customer accounts come from section 16 of the CBN's July 2021 mobile money framework, applied to bank accounts. Beerus labels them a placeholder. See [Transfers](Transfers#limits).

## Settle now

```bash
beerus nip settle-now
```

```
Settled 1 session at Fri 4 Dec 2026 12:39 WAT.
```

Settles every open transfer now instead of waiting for the next cutoff.

## Check that settlement balances

```bash
beerus nip settlement
```

```
Balanced: 5 sessions posted.
```

The count is how many settlement sessions have been posted to the CBN. When something doesn't add up, it prints `Not balanced:` and one line per problem: a cutoff that wasn't posted, transfers that should have settled and didn't, or a bank whose books disagree with the CBN. `Balanced` means NIBSS, the CBN and every bank agree.

Add `--json` for `sessions` and the `problems` list.

## Hold a bank's settlement

**Since 0.4.0**

```bash
beerus fault settlement-delay --bank bank-b --for 2h
```

Bank B's customers are still credited, but its transfers stay out of settlement until the hold ends. They settle at the next cutoff after that. `beerus nip settlement` lists held banks below its summary, and `nip settle-now` skips them. See [Faults](Faults).
