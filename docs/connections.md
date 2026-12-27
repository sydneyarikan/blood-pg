# Finding your databases

`blood-pg` without anything behind it shows the list of connections. From inside a database, `F9` brings you back to it, and your tabs and results are still there when you return.

## What is in the list

- **Running containers** with PostgreSQL or Redis.
- **Stopped containers.** `Enter` asks before it starts one.
- **Services in compose files.** Your home folder is searched for projects with a `compose.yaml` or `docker-compose.yml` that use PostgreSQL or Redis, even if they were never started.
- **Connections you saved yourself.**

`r` searches again, for example after you have started another container.

User, password and database name come from the container, or from the compose file and its `.env`. They stay in memory, and are not written to disk.

## Keys in the list

| Key | What it does |
|---|---|
| `Enter` | open |
| `a` | add a connection by hand |
| `s` | save a found one as your own connection |
| `e` | change a saved one |
| `d` | remove a saved one from the list; the database is not touched |
| `w` | switch read-only on or off |
| `o` | give it another colour |
| `x`, `t` | stop or restart its container |
| `b`, `c` | [snapshots and backups](snapshots.md), and comparing |

## Add a connection by hand

For a database that is not in Docker here, press `a`, fill in the form and press `Enter`. `Tab` goes from field to field, and `Space` changes the switches at the end.

Instead of typing the password, you can name an `.env` file, and which variable in it holds the password. It is then read each time you connect. That is the better way, because a password in the form is stored as plain text in `~/.config/blood-pg/connections.json`. Only you can read that file.

## Colours

Press `o` on a connection to give it a colour. The top line then has that colour the whole time the database is open. Try it: make `learn-postgres` green, and later the database of your real shop red. You will never again wonder which one you are in.

## Open one directly

A name from the list works on the command line too, and so does an address:

```sh
blood-pg learn-postgres
PGPASSWORD=learn blood-pg postgres://postgres@127.0.0.1:54410/shop
```

A password belongs in `PGPASSWORD` and not in the address, because other users of the computer can see the command line of a running program.

Next: [Looking around](looking-around.md)
