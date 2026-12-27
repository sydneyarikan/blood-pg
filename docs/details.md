# Limits and details

The other chapters show how things work. This one has the exact rules and limits, for when you need to know.

## Connecting

- It connects over TCP and IPv4 only. Unix sockets and MD5 passwords are not supported.
- Containers with Valkey, KeyDB and Dragonfly are found as well, and work like Redis.
- If `PGHOST`, `PGUSER` or `PGDATABASE` is set, `blood-pg` connects there instead of showing the list. It then uses `PGPORT` and `PGSSLMODE` too.
- For Redis, the address is `redis://HOST:PORT/NUMBER`, with the password in `REDISCLI_AUTH`. In containers, the password is read from `--requirepass` or `REDIS_PASSWORD`. If it is set in another way, save the connection and type it there.
- When you stop a PostgreSQL container with `x`, it gets a minute to shut down properly.

## Files it keeps

| File | What is in it |
|---|---|
| `~/.config/blood-pg/connections.json` | saved connections |
| `~/.config/blood-pg/colors.json` | colours of databases found in Docker |
| `~/.config/blood-pg/queries.json` | kept queries, for each database |
| `~/.local/state/blood-pg/history.json` | the last 1000 queries |
| `~/blood-pg-backups` | backups, unless you choose another place |
| `~/blood-pg-docs` | the pages of this tutorial |

Only you can read the connections, the history and the backups. A query that contains the word `password` is not saved in the history, but other private values in queries are.

## Running queries

- A single query is read 500 rows at a time. While rows remain unread, its transaction stays open on the server and holds locks on the tables it reads. Going to the end, or running something else, closes it.
- Only one result can be read on at a time. If you run something else, in any tab, the others keep the rows they have.
- When several statements run together, only the last result with columns is shown.
- `EXPLAIN`, `INSERT … RETURNING` and others that cannot be read in parts load their whole result.
- `F4` really runs a `SELECT`, so a function in it that changes something does so.

## Suggestions and layout

- Names of tables and columns are read when you connect, and after you change them here. If another program has changed them, press `r` in the table list.
- Suggestions come from the words around the cursor, so in unusual queries something can be missing.
- `Ctrl-F` leaves statements such as `CREATE TABLE` as they are.

## Exporting

- An export reads the remaining rows straight into the file. You cannot scroll to those afterwards, unless you run the query again. The file appears only when it is complete.
- In CSV, `NULL` is an empty field, and an empty text is `""`.
- In Excel, times with a time zone and dates before 1900 are written as text. A sheet holds 1,048,575 rows below the names, and a cell 32,767 characters. Longer values are cut, and you are told how many.

## Test data

It follows foreign keys, enums and simple rules. Rows that would repeat something unique are left out, so you can get fewer than you asked for.

## Table details, snapshots and comparing

- The `CREATE` statements in the table details leave out rights, owners and row security rules.
- Taking a snapshot disconnects nobody. If the database is in use, copying takes longer.
- A restore leaves the owner, settings and rights of the database as they are.
- Roles are not part of a backup. Subscriptions and other things outside of the database are not copied at all.
- Comparing looks at schemas, tables, columns, constraints, indexes, views, functions, triggers, types, sequences and extensions. It does not look at rows, rights, owners, comments, row security policies and aggregates.
- In the SQL that makes one database like the other, everything that could lose data is only a comment. If something else depends on what changes, PostgreSQL refuses, and that transaction changes nothing.

## Redis

- Keys are read in small steps with `SCAN`, so a busy server is not held up.
- Of a long list, hash or set you see the first 1000 elements, and of a long text the first 256 kB.
- `SUBSCRIBE`, `MONITOR` and `MULTI` do not work here.
- Snapshots, backups and comparing are for PostgreSQL only.

## How finished is it?

Blood is a young language, and its encryption (TLS) has not been checked by independent experts. Use `blood-pg` for development databases, and not for production.
