# Snapshots and backups

|  | Snapshot | Backup |
|---|---|---|
| What it is | a copy on the same server | a file on your computer |
| Good for | "I am about to try something" | keeping it, or moving it to another server |
| If the server is lost | it is gone too | you still have it |

Both are for PostgreSQL. Backups also need the database to be in a container, because the container's own `pg_dump` makes them.

## Take a snapshot

Go to the list with `F9`, select `learn-postgres`, and press `b`. Press `n`, and write what it is for:

```text
 Copies of learn-postgres
 snapshot    2026-12-28 01:03:26    7745 kB  before the big change
```

## Break something

Go back with `Esc`, open the database, and run:

```sql
alter table customers add column phone text;
delete from orders where customer_id = 1;
```

## What has changed?

`F9`, then `b` again. Select the snapshot and press `c`:

```text
 learn-postgres, compared with learn-postgres at 2026-12-28 01:03:26
 0 missing, 1 extra, 0 different
 extra      column             public.customers.phone
```

This compares how the databases are built, and not their rows. That is why it does not mention the deleted orders.

In the list of connections, `c` compares any two databases, such as the one you develop with and the one in production. `Enter` in the comparison opens the editor with SQL that makes one like the other. Nothing runs until you press `F6`.

## Bring it back

Select the snapshot and press `Enter`. It asks first, because a restore replaces **everything** in the database. Everybody who uses it is disconnected for a moment.

The new contents are complete before the old ones go. So if it fails or you stop it with `Esc`, nothing has changed.

Open the database again: the column is gone, and Ada's orders are back. `d` deletes a snapshot that you no longer need. Each one takes as much room on the server as the database itself.

## Backups

In the same place, `b` writes a backup file into `~/blood-pg-backups`, or wherever you say. `Enter` restores the selected one. `f` restores any other `.dump` file made with `pg_dump`, or a plain `.sql` file.

Next: [Watching the server](server.md)
