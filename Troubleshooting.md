Fixes for the problems people hit most. Find the message you see.

## Postgres can't be reached

```bash
beerus init
```

```
Checking Postgres                       ✗  0.0s
beerus: cannot reach Postgres at 127.0.0.1:18489. Postgres is not installed or not running.
```

Beerus keeps its data in Postgres and can't start without it. This message comes from `beerus init`. The address in it is the one Beerus tried.

If Postgres isn't running, start it. See [Install](Install). If it runs somewhere else, set `BEERUS_DATABASE_URL`, then run `beerus init` again:

```bash
export BEERUS_DATABASE_URL=postgres://USER:PASSWORD@HOST:5432/postgres
```

If Postgres goes away after `beerus init`, `beerus up` stops with:

```
cbn | beerus: open the CBN books: cannot reach Postgres for the bank ledger (failed to connect to `user=postgres database=postgres`:
cbn | 	127.0.0.1:18489 (127.0.0.1): dial error: dial tcp 127.0.0.1:18489: connect: connection refused
cbn | 	127.0.0.1:18489 (127.0.0.1): dial error: dial tcp 127.0.0.1:18489: connect: connection refused); start Postgres or set database_url in local.yaml
beerus: the CBN exited before it was ready: exit status 1
```

Start Postgres, or fix `BEERUS_DATABASE_URL` or `database_url` in `.beerus/local.yaml`, then run `beerus up` again.

## Beerus is not running

```bash
beerus get banks
```

```
beerus: Beerus is not running. Start it with beerus up.
```

The command found the `.beerus` folder, but nothing is answering. Start Beerus in another terminal, from the folder that holds `.beerus`:

```bash
beerus up
```

If you start `beerus up` in a different folder, it makes a different setup. Run every `beerus` command from the folder you started in, or set `BEERUS_DIR`.

With no `.beerus` folder you see this instead. Run `beerus init`:

```
beerus: .beerus holds no Beerus setup; run beerus init to make one
```

## A bank never opens, or `*.localhost` addresses don't load

Beerus's parts reach each other through `cbn.localhost`, `connect.localhost` and `BANK_ID.localhost`, such as `bank-a.localhost`. Most systems resolve any `*.localhost` name to your own machine. Some don't, such as a Linux machine whose `/etc/resolv.conf` lists only public DNS servers. A bank there can stay in `provisioning` or `repairing`, and your browser can't open the bank's address. See `beerus get banks` for a bank's state.

Check whether your machine resolves the name:

```bash
curl -I http://bank-a.localhost:PORT
```

If it can't find the host, add one line for each name to `/etc/hosts`. The CBN and Connect names are always needed. Add a line for each bank you create:

```
127.0.0.1 cbn.localhost
127.0.0.1 connect.localhost
127.0.0.1 bank-a.localhost
127.0.0.1 bank-b.localhost
```

Then run `beerus up` again. Beerus doesn't edit `/etc/hosts` for you.

## A transfer's answer was lost

```bash
beerus transfer --from ADA_ACCOUNT --from-bank bank-a --to TUNDE_ACCOUNT --to-bank bank-b --amount 400
```

```
beerus: Bank A got the request but sent no answer, so it may have gone through. Retry with the same idempotency key to get the result. The key is idk_xa4qqe7n9bxt0z40.
```

The bank got the transfer, and the answer didn't come back. This happens after `beerus fault drop-response`, or when a bank is too slow. Don't send it as a new transfer. Run it again with the key from the message. Nothing moves twice:

```bash
beerus transfer --from ADA_ACCOUNT --from-bank bank-a --to TUNDE_ACCOUNT --to-bank bank-b --amount 400 --idempotency-key idk_xa4qqe7n9bxt0z40
```

See [Faults](Faults#drop-the-answer).

## A command acts like the old version after an upgrade

`beerus up` keeps running the version you started it with. Installing a new `beerus` doesn't change it, so the new commands talk to the old Beerus. A command can then fail like this:

```bash
beerus account tier ACCOUNT --bank bank-a --tier 2
```

```
beerus: No such endpoint.
```

```bash
beerus fault drop-response --bank bank-a
```

```
beerus: kind "drop-response" must be down or timeout
```

Stop `beerus up` with Ctrl+C in its terminal, check the version, then start it again from the same folder:

```bash
beerus version
beerus up
```

Your banks and accounts are kept.

## Leftover databases or a broken setup

```bash
beerus doctor
```

```
6 databases belong to .beerus.
Leftover databases:
  beerus_075b6dd6f21a_bank_old
Run beerus doctor --fix to clean this up.
```

`doctor` lists the databases this setup owns and any it should not. Stop `beerus up` first, then run:

```bash
beerus doctor --fix
```

```
6 databases belong to .beerus.
Leftover databases:
  beerus_075b6dd6f21a_bank_old
Fixed.
```

`--fix` drops the leftover databases and forgets banks that no longer exist. While `beerus up` is running it refuses:

```
beerus: beerus up is running; stop it before using --fix (or delete .beerus/running if it is not)
```

A database listed as missing isn't a problem. `beerus up` makes it again.

If that doesn't help, `reset` starts over. It needs the name of the setup, which `beerus doctor` doesn't print. It is `metadata.name` in `.beerus/setup.yaml`, `beerus` by default:

```bash
beerus reset beerus
```

```
Dropped databases:
  beerus_075b6dd6f21a_bank_a
  beerus_075b6dd6f21a_bank_b
  beerus_075b6dd6f21a_bank_c
  beerus_075b6dd6f21a_cbn
  beerus_075b6dd6f21a_nibss
Cleared .beerus (kept local.yaml). Run beerus init to start again.
```

`reset` deletes every database this Beerus made and clears `.beerus`. It can't be undone. It keeps `local.yaml`. Use it last. If `beerus up` is running, it stops with:

```
beerus: reset .beerus: Beerus is running; stop it first, or delete the running file if it is not
```
