# blood-pg

A PostgreSQL and Redis client for the terminal, written in [Blood](https://blood-lang.org), a new and experimental language. It finds the databases in your Docker containers by itself, so most of the time there is nothing to set up.

**[Read the tutorial](https://sydneyarikan.github.io/blood-pg/)**: from a practice database to your first query, and on to everything else.

```text
╭──────────────╮╭─────────────────────────────────────────────────────╮
│Tables        ││ select c.name, sum(o.quantity * p.price) as total   │
│▾ public      ││ from orders o join customers c on …                 │
│   customers  │╰─────────────────────────────────────────────────────╯
│   orders     │╭─────────────────────────────────────────────────────╮
│   products   ││ name   total                                        │
│              ││ Ada    64.00                                        │
│              ││ Linus  24.50                                        │
╰──────────────╯╰─────────────────────────────────────────────────────╯
```

## Install

For Linux on a 64-bit Intel or AMD computer:

1. Download the file ending in `linux-x64.tar.gz` from the [latest release](https://github.com/sydneyarikan/blood-pg/releases/latest).
2. Unpack it, and put the program where your shell finds it:

```sh
tar xzf blood-pg-*-linux-x64.tar.gz
mkdir -p ~/.local/bin
mv blood-pg-*/blood-pg ~/.local/bin/
```

It is one file and needs nothing else, except the `docker` command for finding containers.

## Start

```sh
blood-pg           # choose from your containers and saved connections
blood-pg shop      # open the one called shop
blood-pg docs      # the tutorial in your browser, also offline
```

Inside, `F1` shows all keys, and `Ctrl-Q` quits. The mouse works too.

## What it can do

- **Find databases** in running and stopped containers and in compose files, and switch between them.
- **Write SQL** with suggestions that know your tables and foreign keys, formatting, history, and kept queries with blanks to fill in.
- **Look around**: follow foreign keys from row to row, see a map of the tables, and search every table for a value.
- **Use results**: sort, search, draw charts, fold JSON, and export to CSV, JSON, Excel or Markdown.
- **Change data** cell by cell. You see the exact SQL first, and several changes can be made all or none.
- **Take snapshots** before something risky, restore them, make backups, and compare two databases.
- **Watch the server**: query plans, running queries, locks, and `NOTIFY` messages.
- **Browse Redis**: keys, values, and any command.

## Before you rely on it

This is a young program in a young language. The encryption (TLS) of Blood has not been checked by independent experts, so use `blood-pg` for development databases and not for production. The tutorial lists all [limits and details](https://sydneyarikan.github.io/blood-pg/details.html).

## Working on the code

It is written in [Blood](https://blood-lang.org), version 0.0.24.

```sh
blood pkg fetch                             # once: download the packages
blood test
blood build blood_pg.main -o ./blood-pg
```

`main.blood` connects the parts, which are in these folders. Tests are beside the code they check, and the comments also explain the language to people who are new to it.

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
| `manual/` | turns the tutorial into web pages, for `blood-pg docs` |
| `safety/` | the question about a missing `WHERE`, and the colours of connections |
| `storage/` | the files it keeps: saved connections, history and kept queries |

To change the tutorial, edit the chapters in `docs/` and run `blood run blood_pg.main -- embed-docs`, which puts them into the program. The website follows `main` by itself.

## License

See [LICENSE](LICENSE).
