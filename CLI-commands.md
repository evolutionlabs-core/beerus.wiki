Every `beerus` command, what it does, and the page that explains it. `beerus <command> --help` shows a command's flags.

## Flags most commands take

| Flag     | What it does                                                                        |
| -------- | ----------------------------------------------------------------------------------- |
| `--bank` | The bank to work in. Left out inside a `beerus use` shell: see [Banks](Banks#pick-a-bank-to-work-in) |
| `--dir`  | The state folder. `.beerus` in the current folder by default, or `BEERUS_DIR`       |
| `--json` | Prints the API response as JSON instead of text                                     |
| `--limit`, `--cursor` | Page through a list: see [Customers and accounts](Customers-and-accounts#lists-are-paged) |

Amounts are in naira, such as `10000` or `2500.50`. Errors print `beerus: MESSAGE` and exit with `1`.

## Main commands

| Command | What it does | Read |
| --- | --- | --- |
| `beerus up [-f FILE] [--prune]` | Starts Beerus and applies your setup. Keeps running | [Install](Install) |
| `beerus bank list [--state STATE]` | Banks and their state, as JSON | [Banks](Banks) |
| `beerus bank create --name NAME [--id ID] [--type TYPE] [--settles-through BANK]` | Creates a bank | [Banks](Banks) |
| `beerus bank suspend BANK` | Suspends a bank | [Banks](Banks#suspend-a-bank) |
| `beerus bank resume BANK` | Resumes a suspended bank | [Banks](Banks#suspend-a-bank) |
| `beerus bank close BANK [--money CHOICE] [--to BANK] [--yes]` | Closes a bank and decides what happens to its money | [Banks](Banks#close-a-bank) |
| `beerus bank purge BANK [--yes]` | Deletes a bank and its database | [Banks](Banks#delete-a-bank) |
| `beerus customer create --name NAME --phone PHONE --dob YYYY-MM-DD` | Creates a customer | [Customers and accounts](Customers-and-accounts) |
| `beerus customer close CUSTOMER_ID` | Closes a customer with no open accounts | [Customers and accounts](Customers-and-accounts#close-an-account-or-a-customer) |
| `beerus account open --customer CUSTOMER_ID --type current\|savings [--tier 1\|2\|3]` | Opens an account | [Customers and accounts](Customers-and-accounts#open-an-account) |
| `beerus account tier ACCOUNT --tier N` | Moves an account to another KYC tier | [Customers and accounts](Customers-and-accounts#change-an-accounts-tier) |
| `beerus account close ACCOUNT` | Closes an empty account | [Customers and accounts](Customers-and-accounts#close-an-account-or-a-customer) |
| `beerus business add --name NAME [--webhook-url URL]` | Adds a business with a pool account and an API key | [Businesses](Businesses) |
| `beerus business list` | A bank's businesses | [Businesses](Businesses#manage-businesses) |
| `beerus business rekey BUSINESS_ID` | A new API key. The old one stops working | [Businesses](Businesses#manage-businesses) |
| `beerus business remove BUSINESS_ID` | Removes a business whose pool account is empty | [Businesses](Businesses#manage-businesses) |
| `beerus business webhooks` | Webhooks sent to businesses, and the signing key | [Webhooks](Webhooks) |
| `beerus business webhooks replay WEBHOOK_ID` | Sends a webhook again | [Webhooks](Webhooks#see-and-resend-webhooks) |
| `beerus transfer --from ACCOUNT --to ACCOUNT --amount NAIRA` | Sends money, over NIP when the banks differ | [Transfers](Transfers) |
| `beerus nip status SESSION_ID` | Asks NIBSS about a transfer now | [Transfers](Transfers#check-a-transfer) |
| `beerus nip name-enquiry BANK_CODE ACCOUNT` | The name on an account | [Transfers](Transfers#look-up-a-name) |
| `beerus nip participants` | The banks in the NIBSS directory, with their NIP codes | [Banks](Banks#see-your-banks) |
| `beerus nip positions` | What each bank owes, and its cap | [Settlement](Settlement#see-each-banks-position) |
| `beerus nip settle-now` | Settles open transfers now | [Settlement](Settlement#settle-now) |
| `beerus nip settlement` | Checks that settlement balances | [Settlement](Settlement#check-that-settlement-balances) |

## Setup

| Command | What it does | Read |
| --- | --- | --- |
| `beerus init [-f FILE]` | Checks Postgres and creates `.beerus`. Port flags pick the ports | [Install](Install) |
| `beerus apply [-f FILE] [--prune]` | Applies a setup file to the running Beerus | [Setup file](Setup-file) |
| `beerus diff [-f FILE]` | Shows what `apply` would change | [Setup file](Setup-file#change-it) |
| `beerus get banks\|partners` | Lists banks or partner apps | [Banks](Banks#see-your-banks) |
| `beerus describe bank\|partner ID` | One bank or partner in detail | [Banks](Banks#see-your-banks) |
| `beerus export [-o FILE]` | Writes the running setup as a file | [Setup file](Setup-file) |
| `beerus verify` | Prints the hash of the applied setup | [Setup file](Setup-file#what-isnt-in-the-file) |
| `beerus reset SETUP_NAME` | Deletes every database this Beerus made and clears `.beerus`. Can't be undone | [Install](Install#check-or-remove-it) |

## Banking

| Command | What it does | Read |
| --- | --- | --- |
| `beerus use BANK` | Opens a shell where commands use this bank | [Banks](Banks#pick-a-bank-to-work-in) |
| `beerus customers` | A bank's customers | [Customers and accounts](Customers-and-accounts#see-customers-and-accounts) |
| `beerus accounts [--customer CUSTOMER_ID]` | A bank's accounts and balances | [Customers and accounts](Customers-and-accounts#see-customers-and-accounts) |
| `beerus deposit ACCOUNT --amount NAIRA` | Puts cash in | [Customers and accounts](Customers-and-accounts#put-cash-in-and-take-it-out) |
| `beerus withdraw ACCOUNT --amount NAIRA` | Takes cash out | [Customers and accounts](Customers-and-accounts#put-cash-in-and-take-it-out) |
| `beerus statement ACCOUNT [--from DATE] [--to DATE]` | An account's statement | [Customers and accounts](Customers-and-accounts#read-a-statement) |

## Open banking

| Command | What it does | Read |
| --- | --- | --- |
| `beerus partner add ID --redirect-uri URL` | Registers a partner app for Connect | [Connect](Connect) |
| `beerus partner list` | Partner apps | [Connect](Connect) |
| `beerus partner rotate-key ID` | A new secret for a partner app | [Connect](Connect) |
| `beerus partner remove ID` | Removes a partner app | [Connect](Connect) |
| `beerus connections` | Partner connections | [Connect](Connect) |
| `beerus revoke CONNECTION_ID` | Revokes a connection at the bank | [Connect](Connect) |
| `beerus sync` | Syncs every connection now | [Connect](Connect) |
| `beerus webhooks list` | Recent Connect webhook deliveries | [Connect](Connect) |
| `beerus webhooks replay DELIVERY_ID` | Sends a Connect webhook again | [Connect](Connect) |
| `beerus registry list` | Open banking clients registered with the banks | [Connect](Connect) |
| `beerus registry add-client ID --cert-cn CN --public-key FILE --redirect-uri URL` | Registers an open banking client | [Connect](Connect) |
| `beerus registry consents [--bank BANK]` | Consent changes | [Connect](Connect) |

## Faults

| Command | What it does | Read |
| --- | --- | --- |
| `beerus fault down [--for DURATION]` | Takes a bank down | [Faults](Faults) |
| `beerus fault timeout --outcome credited\|failed\|unknown [--count N]` | Makes transfers time out | [Faults](Faults) |
| `beerus fault drop-response` | Lets the next transfer go through and drops its answer | [Faults](Faults) |
| `beerus fault settlement-delay --for DURATION` | Holds a bank's settlement | [Faults](Faults) |
| `beerus fault list` | Active faults | [Faults](Faults) |
| `beerus fault clear` | Clears a bank's faults | [Faults](Faults) |

## Running Beerus

| Command | What it does | Read |
| --- | --- | --- |
| `beerus info` | Every address Beerus runs, and the partner apps | [Install](Install) |
| `beerus doctor [--fix]` | Finds leftovers. `--fix` drops leftover databases and forgets banks that no longer exist | [Install](Install#check-or-remove-it) |
| `beerus health URL` | Checks that a URL answers | |
| `beerus run --participant cbn\|core\|nibss\|connect\|BANK` | Runs one participant on its own, as `compose` does | |
| `beerus compose` | Prints a Docker Compose file for the setup | |
| `beerus version` | Prints the version | |
