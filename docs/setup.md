# Setup and operation

Set variables in the environment or in a `.env` file in the working directory, then restart Zimuarr.

## Master key

Generate a key once, with `openssl rand -base64 32`, and keep a copy. Set it in one of these, never both:

| Variable | Holds |
| --- | --- |
| `ZIMUARR_SECRET_KEY` | the key itself |
| `ZIMUARR_SECRET_KEY_FILE` | the path of a file with the key, such as a Docker secret |

> [!WARNING]
> On an existing install, never generate a new key to get past an error. Zimuarr would start, but it could no longer read the secrets it has stored.

If the key is missing or refused, set it again exactly as you saved it. Look for a variable lost in an upgrade, a stray space, a missing character or quotes that became part of the key.

If you changed the key by mistake, set the old one back. If you must change it, enter every stored secret again afterwards.

## Database

Give the database a folder of its own, on a persistent volume. The database is `data/zimuarr.db` in the working directory, unless `ZIMUARR_DATABASE_PATH` names another file.

To back up, stop Zimuarr and copy the whole folder. The `.db` file alone is not a backup: some or all of the data, even the owner account, can be in the files beside it. Keep a copy of the master key too, but not in the same place.

To restore, stop Zimuarr, replace the whole folder with the copy, and start Zimuarr with the same key. After a bad upgrade, also go back to the version the backup was made with.

## Reverse proxy

If your proxy changes the `Host` header, set `ORIGIN` to the address browsers use, such as `https://zimuarr.example`, without a path. Otherwise leave it out, rather than empty.

If you see "Access denied" when you submit a form:

- **If `ORIGIN` is set,** it must match the address in the browser exactly.
- **If it isn't set,** the proxy changes the `Host` header. Set `ORIGIN`, or pass `Host` on. In nginx, use `proxy_set_header Host $http_host;`.

> [!WARNING]
> Once someone opens Zimuarr over HTTPS, their browser uses only HTTPS for that host name, on every port, for a year. Before you turn on HTTPS, give Zimuarr its own host name if other apps there use plain HTTP.

## Server

Change these only if the defaults don't suit you:

| Variable | Holds | Default |
| --- | --- | --- |
| `HOST` | the address to listen on | all interfaces |
| `PORT` | the port to listen on | `3000` |
| `SHUTDOWN_TIMEOUT` | seconds that open requests get to finish when stopping | `30` |
| `CONNECTION_IDLE_TIMEOUT` | seconds before an idle connection closes, above 5 and at most 255 | `10` |
| `BODY_SIZE_LIMIT` | the largest request body | `512K` |

In a container, allow more than 5 seconds on top of `SHUTDOWN_TIMEOUT` for stopping. With the default, set `stop_grace_period: 40s` in Compose. Docker's own 10 seconds can end Zimuarr before it closes the database.

For health checks, use `/healthz`. It fails when Zimuarr can't read or write its database.

## Logs

Read the logs from standard output, one JSON entry per line. Set `ZIMUARR_LOG_DEBUG=true` for more detail.

Passwords, tokens and keys are removed from log entries. The setup token is printed beside them in plain text, so keep the output private until you have claimed Zimuarr: whoever reads a valid token can take it over.
