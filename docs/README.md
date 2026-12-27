# The blood-pg tutorial

`blood-pg` is a program for looking into databases, and it runs in your terminal. It finds the PostgreSQL and Redis databases in your Docker containers by itself, so most of the time there is nothing to set up.

This tutorial starts from nothing. You make a small practice database, and by the end you will have browsed it, queried it, changed it, broken it and brought it back.

## How to read it

If you are new here, read the first three chapters in order. They take you from installing the program to your first query. After that, pick what you need.

1. [Installing](installing.md)
2. [First steps](first-steps.md): a practice database and your first query
3. [Finding your databases](connections.md): containers, saved connections, colours
4. [Looking around](looking-around.md): tables, rows, details, the map, searching everywhere
5. [Writing queries](queries.md): suggestions, layout, history, blanks, tabs
6. [Working with results](results.md): sorting, copying, charts, JSON, exporting
7. [Changing data](changing-data.md): cells, rows, several changes at once, test data
8. [Staying safe](safety.md): read-only, transactions, the question about `WHERE`
9. [Snapshots and backups](snapshots.md): copy, restore, compare
10. [Watching the server](server.md): plans, running queries, messages
11. [Redis](redis.md)
12. [All keys](keys.md)
13. [When something goes wrong](problems.md)
14. [Limits and details](details.md)

## Three keys to remember

| Key | What it does |
|---|---|
| `F1` | shows all keys |
| `Esc` | goes back, or closes what is open |
| `Ctrl-Q` | quits |

The bottom line of the screen always shows the keys that work right now. You never have to know them by heart.

## Reading this without the internet

The tutorial is part of the program. This command writes the pages into the folder `blood-pg-docs` in your home folder, and opens them in your browser:

```sh
blood-pg docs
```
