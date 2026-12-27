# blood-pg

A PostgreSQL client for the terminal, written in [Blood](https://blood-lang.org).

```sh
blood build blood_pg.main -o ./blood-pg
ln -s "$PWD/blood-pg" ~/.local/bin/blood-pg    # once, to run it from any folder

blood-pg           # pick a saved connection
blood-pg shop      # open the one called shop
PGPASSWORD=secret blood-pg postgres://me@127.0.0.1:5432/shop
```

In the list, `a` adds a connection, `e` edits, `w` switches read-only, `d` removes and `Enter` opens. They are kept in `~/.config/blood-pg/connections.json`, readable only by you. A password is stored there as plain text, unless you name an `.env` file to read it from.

Read-only is a session default that the server enforces. It prevents accidents, but SQL such as `SET default_transaction_read_only = off` can lift it.

If `PGHOST`, `PGUSER` or `PGDATABASE` is set, `blood-pg` connects there instead of showing the list, also using `PGPORT` and `PGSSLMODE`. Prefer `PGPASSWORD` to a password in the URL, which other users of the computer can see in the process list.

| Where | Keys |
|---|---|
| Anywhere | `Tab`/`Shift-Tab` next/previous pane, `Ctrl-C` cancel the query, `Ctrl-Q` quit |
| Tables | `Enter` show rows or fold a schema, `d` columns, `/` filter, `r` reload |
| Editor | `F5` or `Ctrl-R` run everything in it, `Ctrl-Z` undo |
| Results | arrows move, `Enter` the whole row, `Esc` back |

## How it works

- `sql.blood` decides whether a text is a single query that can be paged.
- `db.blood` runs jobs on a background task and sends the outcome to the screen.
- `saved.blood` stores connections, and `picker.blood` is the list and its form.
- `app.blood` holds the state and reacts to keys. It never touches the network, so tests need no server.
- `view.blood` draws, and `main.blood` connects the parts.

## Good to know

- A single query is read 500 rows at a time through a cursor. While rows remain unread, its transaction stays open on the server, which holds locks on the tables it reads. Reaching the end or running something else closes it.
- When several statements run together, only the last result with columns is shown.
- Statements that cannot be paged, such as `EXPLAIN` or `INSERT ... RETURNING`, load their whole result.
- It connects over TCP and IPv4 only, without Unix sockets, and MD5 passwords are not supported.
- Blood is pre-alpha, and its cryptography and TLS are unaudited. Use this for development databases, not production.
