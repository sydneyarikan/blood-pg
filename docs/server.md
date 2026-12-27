# Watching the server

## Why is this query slow?

Put the cursor into a query, and press `F4` instead of `F5`:

```text
 Plan                        ran in 0.40 ms · planned in 0.36 ms
 step                                              own time
 Sort                                               0.04 ms
   └ Aggregate                                      0.04 ms
     └ Hash Join                                    0.03 ms
       └ Seq Scan on orders o                       0.01 ms
```

Each line is a step, and the time beside it is what this step alone took. Look for the biggest number. On a large table, a `Seq Scan` with a big number often means that an index is missing.

A query that only reads really runs for this, and its rows are thrown away. Anything else is only estimated, so `F4` on an `UPDATE` changes nothing.

## What is the server doing?

`F7` shows it, new every two seconds:

- `1`: all connections, what they run, and who blocks whom
- `2`: locks
- `3`: the size of each table, and how it is read

`c` on a connection cancels its query, after asking you.

## Messages

PostgreSQL can pass messages between programs, with `LISTEN` and `NOTIFY`. Many job queues use them. Press `Ctrl-L`, and name the channels to listen to, for example `jobs`. Then press `n`, and send one yourself:

```text
 Send, as channel: text: jobs: hello from me
```

```text
 Messages                                     listening to jobs
 22:03:35  jobs  hello from me
```

It goes on listening when you close the panel, and the top line counts what is new.

PostgreSQL does not store messages. You only see those that are sent while you listen.

Next: [Redis](redis.md)
