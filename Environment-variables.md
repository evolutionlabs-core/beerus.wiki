Every environment variable Beerus reads, what it does and its default.

## For users

| Variable              | What it does                                                                                                   | Default                |
| --------------------- | -------------------------------------------------------------------------------------------------------------- | ---------------------- |
| `BEERUS_DIR`          | The state directory every command uses. `--dir` overrides it                                                   | `.beerus`              |
| `BEERUS_DATABASE_URL` | The Postgres server. Wins over `database_url` in `local.yaml`. `beerus up` passes it to the banks, NIBSS and the CBN it starts | `postgres:///postgres` |
| `SHELL`               | The shell `beerus use` opens. `beerus use` fails without it                                                    | None                   |
| `ZDOTDIR`             | zsh only. `beerus use` still loads your `.zshenv` and `.zshrc` from here                                       | `$HOME`                |
| `BEERUS_SESSION`      | Set by `beerus use` inside its shell. Names the file holding the chosen bank, which commands use when `--bank` is left out | Set by Beerus |

The Postgres URL follows the usual Postgres rules, so `PGHOST`, `PGPORT`, `PGUSER` and `PGPASSWORD` fill in what it leaves out. See [Install](Install).

## For contributors and containers

### `beerus run`

Each container runs one participant with `beerus run`. `beerus compose` sets these for every container.

| Variable          | What it does                                                                                                   | Default                        |
| ----------------- | -------------------------------------------------------------------------------------------------------------- | ------------------------------ |
| `BEERUS_BIND`     | The address it listens on                                                                                      | `127.0.0.1`                    |
| `BEERUS_CORE_URL` | Default for `--core`: where banks reach the core's control API                                                 | The URL in the bank's own file |
| `BEERUS_DATABASE_URL` | The Postgres server. A bank, NIBSS and the CBN fail to start without it                                    | None                           |

### First start of the `cbn` container

`beerus run --participant cbn` reads these only when the state directory has no setup yet. Set later, they're ignored, and the CBN logs a warning for `BEERUS_PARTNER_*`.

| Variable                      | What it does                                                                     | Default                     |
| ----------------------------- | -------------------------------------------------------------------------------- | --------------------------- |
| `BEERUS_SETUP_FILE`           | The [setup file](Setup-file) to build the setup from                             | The built-in default setup  |
| `BEERUS_PARTNER_REDIRECT_URI` | Registers one [Connect](Connect) partner app with this callback URL              | None                        |
| `BEERUS_PARTNER_ID`           | The partner app's ID. Required with `BEERUS_PARTNER_REDIRECT_URI`                | None                        |
| `BEERUS_PARTNER_NAME`         | The partner app's name. Required with `BEERUS_PARTNER_REDIRECT_URI`              | None                        |
| `BEERUS_PARTNER_LEGAL_NAME`   | The partner's legal name. Required with `BEERUS_PARTNER_REDIRECT_URI`            | None                        |
| `BEERUS_PARTNER_PURPOSE`      | What the partner uses the data for. Required with `BEERUS_PARTNER_REDIRECT_URI`  | None                        |
| `BEERUS_PARTNER_WEBHOOK_URL`  | Where Connect sends the partner's webhooks                                       | None                        |
| `BEERUS_PARTNER_PORT`         | Connect partner API port                                                         | `7443`                      |
| `BEERUS_WIDGET_PORT`          | Connect widget port                                                              | `7444`                      |
| `BEERUS_CONTROL_PORT`         | Core control API port                                                            | `7480`                      |
| `BEERUS_HEALTH_PORT`          | CBN container health check port                                                 | `7490`                      |
| `BEERUS_NIBSS_PORT`           | NIBSS port                                                                       | `7481`                      |
| `BEERUS_CBN_PORT`             | CBN port                                                                         | `7446`, or the next free one |
| `BEERUS_CONNECT_CONTROL_PORT` | Connect control API port                                                         | `7482`, or the next free one |

Ports must be whole numbers above zero. When the setup has no partner, the `beerus compose` output needs the five required `BEERUS_PARTNER_*` set before it starts.

### Docker Compose

Docker Compose reads these from your shell when it runs the `beerus compose` output. The image sets `BEERUS_DIR` to `/state`.

| Variable       | What it does                              | Default          |
| -------------- | ----------------------------------------- | ---------------- |
| `BEERUS_UID`   | The user ID the containers run as         | `10001`          |
| `BEERUS_GID`   | The group ID the containers run as        | `10001`          |
| `BEERUS_STATE` | The volume or folder mounted at `/state`  | The `state` volume |

### Tests

| Variable                   | What it does                                                                                       | Default                                      |
| -------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------- |
| `BEERUS_TEST_DATABASE_URL` | The Postgres server `go test` uses                                                                 | Unset: tests try a local Postgres, or skip   |
| `BEERUS_CONTRACT_DIR`      | Contract tests run against the stack in this state directory instead of starting their own. Tests that need their own stack skip | Unset: tests start their own stack |
