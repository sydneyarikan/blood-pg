# blood-pg

A PostgreSQL client for the terminal, written in [Blood](https://blood-lang.org). It finds the databases in your Docker containers by itself.

```sh
blood build blood_pg.main -o ./blood-pg
ln -s "$PWD/blood-pg" ~/.local/bin/blood-pg    # once, to run it from any folder

blood-pg           # pick from your containers and saved connections
blood-pg shop      # open the one called shop
PGPASSWORD=secret blood-pg postgres://me@127.0.0.1:5432/shop
```

## Databases in containers

The list shows, next to the connections you saved:

- running PostgreSQL containers,
- stopped ones, and
- PostgreSQL services in the compose files of your home directory, even if they were never started.

`Enter` opens one. If it is not running, it asks before it starts it. `F9` brings the list back, to switch to another database; your tabs and results are still there when you return. `s` saves a found database as a connection, and `r` searches again.

User, password and database are read from the container or from the compose file and its `.env`. Passwords found this way stay in memory and are not written to disk, unless you save the connection.

It needs the `docker` command, and permission to use it. Hidden folders and those like `node_modules` are not searched.

## Saved connections

In the list, `a` adds a connection, `e` edits, `w` switches read-only and `d` removes. They are kept in `~/.config/blood-pg/connections.json`, readable only by you. A password is stored there as plain text, unless you name an `.env` file to read it from.

Read-only is a session default that the server enforces. It prevents accidents, but SQL such as `SET default_transaction_read_only = off` can lift it.

If `PGHOST`, `PGUSER` or `PGDATABASE` is set, `blood-pg` connects there instead of showing the list, also using `PGPORT` and `PGSSLMODE`. Prefer `PGPASSWORD` to a password in the URL, which other users of the computer can see in the process list.

## Keys

`F1` shows all of them.

| Where | Keys |
|---|---|
| Anywhere | `F2` history, `F3` kept queries, `F7` server activity, `F8` map of tables, `F9` databases, `Tab` next pane, `Ctrl-T`/`Ctrl-G`/`Ctrl-X` new/next/close tab, `Ctrl-C` cancel the query, `Ctrl-Q` quit |
| Tables | `Enter` show rows or fold a schema, `d` columns, `i` import CSV, `/` filter, `r` reload |
| Editor | `F5` or `Ctrl-R` run the statement at the cursor, `F6` run everything, `F4` plan, `Ctrl-S` keep the query, `Tab` accept a suggestion, `Ctrl-Space` ask for suggestions, `Ctrl-P`/`Ctrl-N` older/newer query, `Ctrl-Z` undo |
| Results | `Enter` whole row, `f` follow a foreign key, `b` go back, `s` sort, `/` search, `c` copy, `e` change the cell, `v` look into JSON, `p` chart, `x` export to CSV |

## What it can do

- **Blanks.** `{{name}}` in a query is asked for when you run it, and inserted as a quoted value. Kept queries are most useful with these.
- **Sorting and searching** happen here when all rows are on screen, and otherwise by asking the server again.
- **Changing a cell** first shows the exact `UPDATE`. The result must come straight from a table and include its primary key. If someone else changed the cell meanwhile, nothing is changed.
- **CSV import** adds rows to a table. The first line of the file must name its columns. If any line is wrong, no rows are added.
- **Plan** runs the statement to measure it only if it is a single query that reads; anything else is only estimated. A `SELECT` that calls a function with side effects does run.
- **Server activity** refreshes every two seconds over a connection of its own, and can cancel a query that is stuck.

## How it works

- `sql.blood` decides whether a text is a single query that can be paged.
- `db.blood` runs jobs on a background task and sends the outcome to the screen.
- `saved.blood` stores connections, and `picker.blood` is the list and its form.
- `catalog.blood` reads what the database contains, and `completion.blood` decides what to suggest.
- `history.blood` keeps past queries, and `csv.blood` writes CSV.
- `app.blood` holds the state and reacts to keys. It never touches the network, so tests need no server.
- `panels.blood` holds the questions and panels, with `plan.blood`, `chart.blood`, `map.blood` and `json.blood` for what they show.
- `grid.blood` sorts, copies, follows and changes results.
- `discover.blood` finds containers and compose files.
- `view.blood` and `panels_view.blood` draw, and `main.blood` connects the parts.

## Completion

Suggestions appear while you type. They know the schemas, tables, views, columns, functions, types, indexes, sequences and roles of the database, and the keywords of its PostgreSQL version. What is offered depends on the place: tables after `FROM`, the columns of `customers` after `c.` in `FROM customers c`, types after `::`. Names are quoted when they need to be.

The names are read when you connect, after you create, alter or drop something here, and when you press `r` in the table list. Press `r` after changes made by another program.

It reads the words around the caret rather than parsing SQL, so in nested queries it may also offer columns from an outer or inner query. The columns of subqueries and `WITH` queries are not known.

## Good to know

- An export covers the whole result, not only the rows on screen. It reads the rest straight into the file, so those rows cannot be scrolled to afterwards; run the query again for that. The file appears only once it is complete. `NULL` is an empty field and an empty text is `""`, as in PostgreSQL's own CSV.
- Only one result can be read on at a time. Running something else, in any tab, leaves the others with the rows they have.
- Copying uses `wl-copy`, `xclip` or `xsel`. Without one of them it asks the terminal, and some terminals ignore that.
- Kept queries are in `~/.config/blood-pg/queries.json`, per database.
- The last 1000 queries are kept in `~/.local/state/blood-pg/history.json`, readable only by you, and each database shows its own. A query containing the word `password` is not saved to disk, but other sensitive values in queries are.
- A single query is read 500 rows at a time through a cursor. While rows remain unread, its transaction stays open on the server, which holds locks on the tables it reads. Reaching the end or running something else closes it.
- When several statements run together, only the last result with columns is shown.
- Statements that cannot be paged, such as `EXPLAIN` or `INSERT ... RETURNING`, load their whole result.
- It connects over TCP and IPv4 only, without Unix sockets, and MD5 passwords are not supported.
- Blood is pre-alpha, and its cryptography and TLS are unaudited. Use this for development databases, not production.
