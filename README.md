# blood-pg

A PostgreSQL and Redis client for the terminal, written in [Blood](https://blood-lang.org). It finds the databases in your Docker containers by itself.

**New here? Read the [tutorial](docs/README.md)**, or run `blood-pg docs` to open it in your browser, also without the internet.

## Install

Download the file for Linux from the [releases page](https://github.com/sydneyarikan/blood-pg/releases); the tutorial explains [each step](docs/installing.md). Or build it with Blood 0.0.24:

```sh
blood build blood_pg.main -o ./blood-pg
ln -s "$PWD/blood-pg" ~/.local/bin/blood-pg    # once, to run it from any folder

blood-pg           # pick from your containers and saved connections
blood-pg shop      # open the one called shop
PGPASSWORD=secret blood-pg postgres://me@127.0.0.1:5432/shop
```

## Databases in containers

The list shows, next to the connections you saved:

- running PostgreSQL and Redis containers (also Valkey, KeyDB and Dragonfly),
- stopped ones, and
- PostgreSQL services in the compose files of your home directory, even if they were never started.

`Enter` opens one. If it is not running, it asks before it starts it. `F9` brings the list back, to switch to another database; your tabs and results are still there when you return. `s` saves a found database as a connection, and `r` searches again.

`x` stops a running container and `t` restarts it. Both ask first and show the command. Programs that use the database lose their connection, and the data stays. PostgreSQL gets a minute to shut down properly.

User, password and database are read from the container or from the compose file and its `.env`. Passwords found this way stay in memory and are not written to disk, unless you save the connection.

It needs the `docker` command, and permission to use it. Hidden folders and those like `node_modules` are not searched.

## Snapshots and backups

Press `b` on a database in the list.

- `n` takes a **snapshot**: a copy on the same server, for example before a migration. Nobody is disconnected for it. If the database is in use, copying takes longer.
- `b` makes a **backup** file with the container's own `pg_dump`, in `~/blood-pg-backups` unless you type another place. Only you can read it.
- `Enter` restores the selected copy, and `f` any other `.dump` or plain `.sql` file. Both ask first.
- `c` shows what has changed since a snapshot, `o` opens it, and `d` deletes a snapshot or a backup.

A restore replaces **everything** in the database. The new contents are complete before the old ones go, so if it fails or you stop it with `Esc`, nothing has changed. Programs that use the database are disconnected for a moment at the end. Owner, settings and rights of the database stay as they are.

Snapshots take up as much room on the server as the database itself. Backups need a database in a container, and roles are not part of them. Subscriptions and other things outside the database are not copied either.

## Redis

A Redis database opens on a screen of its own: keys on the left, the value of the selected one on the right.

- `/` searches: `user` finds it anywhere in a key, and `user:*` is a pattern.
- `:` runs any command, such as `HGETALL cart:1`. `↑` brings back earlier ones, and `Ctrl-C` ends one that waits.
- `e` changes the value: it puts the exact command in the line, for you to edit and run.
- `d` deletes the key, or on the right one element. `t` sets how long the key lives.
- `c` copies, `i` shows facts about the server, and `F1` lists all keys.

Keys are read in small steps with `SCAN`, so a busy server is not held up. Of a long list, hash or set you see the first 1000 elements, and of a long text the first 256 kB.

Redis itself has no read-only connections. With `w`, blood-pg asks the server about each command and refuses all that are not marked as reading. `SUBSCRIBE`, `MONITOR` and `MULTI` do not work here, and commands such as `FLUSHALL` ask first. Snapshots, backups and comparing are for PostgreSQL only. The password is read from `--requirepass` or `REDIS_PASSWORD`; other ways need a saved connection. Its own address or `redis://HOST:PORT/NUMBER` works too, with the password in `REDISCLI_AUTH`.

## Comparing two databases

Press `c` on one database, then `Enter` on another. The list shows schemas, tables, columns, constraints, indexes, views, functions, triggers, types, sequences and extensions that differ. Rows, rights, owners, comments, row security policies and aggregates are not compared.

`Enter` opens the second database with SQL that makes it like the first; nothing runs until you press `F6`. Whatever could lose data, such as dropping a column or changing its type, is only a comment. `x` swaps the two.

If something depends on what changes, for example a view on a column whose type differs, PostgreSQL refuses and that transaction changes nothing.

## Saved connections

In the list, `a` adds a connection, `e` edits, `w` switches read-only, `o` changes the colour and `d` removes. They are kept in `~/.config/blood-pg/connections.json`, readable only by you. A password is stored there as plain text, unless you name an `.env` file to read it from.

The colour fills the top line while the connection is open. Give production a red one, for example, and you always see where you are. Databases found in Docker can have one too. Those are kept in `colors.json` beside the connections.

Read-only is a session default that the server enforces. It prevents accidents, but SQL such as `SET default_transaction_read_only = off` can lift it.

If `PGHOST`, `PGUSER` or `PGDATABASE` is set, `blood-pg` connects there instead of showing the list, also using `PGPORT` and `PGSSLMODE`. Prefer `PGPASSWORD` to a password in the URL, which other users of the computer can see in the process list.

## Keys

`F1` shows all of them. The mouse works too: click to select, click the same place again to open, and scroll with the wheel. To select text with the mouse hold `Shift`, which works in most terminals.

| Where | Keys |
|---|---|
| Anywhere | `F2` history, `F3` kept queries, `F7` server activity, `F8` map of tables, `F9` databases, `Ctrl-L` messages, `Tab` next pane, `Ctrl-T`/`Ctrl-G`/`Ctrl-X` new/next/close tab, `Ctrl-C` cancel the query, `Ctrl-Q` quit |
| Tables | `Enter` show rows or fold a schema, `d` details, `s` search all tables, `a` add a row, `g` test data, `w` collected changes, `i` import CSV, `/` filter, `r` reload |
| Editor | `F5` or `Ctrl-R` run the statement at the cursor, `F6` run everything, `F4` plan, `Ctrl-F` format, `Ctrl-S` keep the query, `Tab` accept a suggestion, `Ctrl-Space` ask for suggestions, `Ctrl-P`/`Ctrl-N` older/newer query, `Ctrl-Z` undo |
| Results | `Enter` whole row, `f` follow a foreign key, `b` go back, `s` sort, `/` search, `c` copy, `e` change the cell, `a` add a row, `d` delete the row, `w` collected changes, `v` look into JSON, `p` chart, `x` export to a file |

## What it can do

- **Blanks.** `{{name}}` in a query is asked for when you run it, and inserted as a quoted value. Kept queries are most useful with these.
- **Sorting and searching** happen here when all rows are on screen, and otherwise by asking the server again.
- **Changing rows.** `e` changes a cell, `a` adds a row and `d` deletes one. You always see the exact SQL first, and `y` runs it. The result must come straight from a table and include its primary key. If someone else changed the cell meanwhile, nothing is changed.
- **Several changes together.** Press `s` instead of `y` to collect a change. The grid shows collected values in yellow and rows to be deleted in red. `w` lists them, and `y` there makes all of them in one transaction: if one fails, none is made. They are kept only while the program runs.
- **Test data.** `g` on a table writes an `INSERT` for as many rows as you like into the editor, and runs nothing. It follows foreign keys, enums and simple rules, and picks values that suit the column names. Look at it, change it, and press `F5`. Rows that would repeat something unique are left out.
- **Formatting.** `Ctrl-F` lays out the SQL in the editor: clauses on lines of their own, long lists one item per line. Only spaces and line breaks change, and keywords become capitals if the statement begins with one. `Ctrl-Z` takes it back. Statements such as `CREATE TABLE` are left alone.
- **Export** writes CSV, JSON, Excel or Markdown, depending on how the file name ends. `Tab` goes through them.
- **CSV import** adds rows to a table. The first line of the file must name its columns. If any line is wrong, no rows are added.
- **Forgotten `WHERE`.** Before an `UPDATE` or `DELETE` without `WHERE` runs from the editor, you are asked first, because it changes every row. This looks for the word only: `WHERE true` passes, and `TRUNCATE` and `DROP` run without a question.
- **Plan** runs the statement to measure it only if it is a single query that reads; anything else is only estimated. A `SELECT` that calls a function with side effects does run.
- **Table details.** `d` on a table shows its columns, indexes, constraints and triggers, the tables that refer to it, and `CREATE` statements that would make it again. `Enter` on a foreign key goes to the other table. Rights, owners and row security rules are not part of the statements.
- **Search all tables.** `s` in the table list looks for a text in every column of every table, small tables first. `=text` finds only whole values and respects capitals. It reads all tables completely, so it can take a while on a large database. `Ctrl-C` stops it and keeps what it has found.
- **Messages.** `Ctrl-L` listens to channels and shows what programs send with `NOTIFY`, also while you do something else. PostgreSQL does not keep messages: those sent before you listen, or while the connection is lost, are never seen.
- **Server activity** refreshes every two seconds over a connection of its own, and can cancel a query that is stuck.

## How it works

`main.blood` connects the parts, which are in these folders. Tests are beside the code they check.

| Folder | What is in it |
|---|---|
| `connect/` | the list of connections, and finding containers and compose files |
| `copies/` | snapshots, backups, restoring, and comparing two databases |
| `editing/` | changing, adding and deleting rows, collected changes, and test data |
| `redis_db/` | the Redis screen, and talking to Redis |
| `server/` | talking to PostgreSQL in the background, understanding SQL text, and reading what a database contains |
| `screen/` | the state of the main screen, its keys, panels and drawing. It never touches the network, so tests need no server |
| `results/` | what can be done with a result: sorting, copying, CSV, JSON, Excel, plans, charts and the map |
| `explore/` | looking into a database: table details, search and messages |
| `writing/` | help with writing SQL: completion and formatting |
| `docs/` | the tutorial, in Markdown |
| `manual/` | turns the tutorial into web pages, for `blood-pg docs`. After changing a chapter, run `blood run blood_pg.main -- embed-docs` |
| `safety/` | the question about a missing `WHERE`, and the colours of connections |
| `storage/` | the files it keeps: saved connections, history and kept queries |

## Completion

Suggestions appear while you type. They know the schemas, tables, views, columns, functions, types, indexes, sequences and roles of the database, and the keywords of its PostgreSQL version. What is offered depends on the place: tables after `FROM`, the columns of `customers` after `c.` in `FROM customers c`, types after `::`. Names are quoted when they need to be.

The names are read when you connect, after you create, alter or drop something here, and when you press `r` in the table list. Press `r` after changes made by another program.

After `JOIN orders o ON` it offers the whole condition if there is a foreign key, such as `o.customer_id = c.id`. The columns of subqueries and `WITH` queries are known too, and tables are offered only where they can be used.

It reads the words around the caret rather than parsing SQL, so in unusual queries it can miss something. The columns that a function returns are known only if the query names them.

## Good to know

- An export covers the whole result, not only the rows on screen. It reads the rest straight into the file, so those rows cannot be scrolled to afterwards; run the query again for that. The file appears only once it is complete. In CSV, `NULL` is an empty field and an empty text is `""`, as in PostgreSQL's own CSV.
- In Excel files, numbers and dates are real numbers and dates. Numbers with more than 15 digits, times with a time zone and dates before 1900 are written as text, because Excel cannot hold them exactly. Excel allows 1,048,575 rows and 32,767 characters in a cell; longer values are cut, and the program tells you how many.
- Only one result can be read on at a time. Running something else, in any tab, leaves the others with the rows they have.
- Copying uses `wl-copy`, `xclip` or `xsel`. Without one of them it asks the terminal, and some terminals ignore that.
- Kept queries are in `~/.config/blood-pg/queries.json`, per database.
- The last 1000 queries are kept in `~/.local/state/blood-pg/history.json`, readable only by you, and each database shows its own. A query containing the word `password` is not saved to disk, but other sensitive values in queries are.
- A single query is read 500 rows at a time through a cursor. While rows remain unread, its transaction stays open on the server, which holds locks on the tables it reads. Reaching the end or running something else closes it.
- When several statements run together, only the last result with columns is shown.
- Statements that cannot be paged, such as `EXPLAIN` or `INSERT ... RETURNING`, load their whole result.
- It connects over TCP and IPv4 only, without Unix sockets, and MD5 passwords are not supported.
- Blood is pre-alpha, and its cryptography and TLS are unaudited. Use this for development databases, not production.
