# Looking around

Open `learn-postgres`, and press `Shift-Tab` until the table list on the left is active.

## Rows

Select `orders` and press `Enter`:

```text
 public.orders                               row 1/5 · column 1/5
   id  customer_id  product_id  quantity  ordered_at
    1            1           1         2  2026-01-05 09:30:00
    2            1           3         1  2026-02-11 14:00:00
    3            2           2         5  2026-02-12 08:15:00
```

Large tables are no problem. Only the first rows are read, and more come as you scroll down.

If there are many tables, press `/` in the list and type a part of the name. `Enter` keeps the filter, and `Esc` clears it.

## Follow a foreign key

Who is customer 1? Press `Tab` until you are in the results, go to a cell in the column `customer_id`, and press `f`:

```text
 public.customers                b goes back row 1/1 · column 1/4
   id  name  email            city
    1  Ada   ada@example.com  London
```

`b` goes back to the orders. You can follow keys from table to table like links on a web page, and go back the same way.

`Enter` shows the selected row in full, one value per line. This is handy for wide tables. `Esc` closes it.

## Everything about a table

In the table list, press `d` on `orders`. You see its size, columns, indexes, constraints and triggers, and which other tables refer to it. At the end are `CREATE` statements that would make the table again.

- `Enter` on a foreign key goes to the other table, and `b` goes back.
- `c` copies the line, or on the statements at the end all of them.
- `e` puts the statements into the editor. They do not run by themselves.

## The map

`F8` draws how the tables belong together:

```text
                      customer_id ╭───────────╮
                    ╭────────────▶│ customers │
       ╭──────────╮ │             ╰───────────╯
       │ orders   │─┤
       ╰──────────╯ │  product_id ╭───────────╮
                    ╰────────────▶│ products  │
                                  ╰───────────╯
```

The arrow keys choose a table, `Enter` puts it into the middle, and `b` goes back.

## Search everywhere

You know a value, but not where it is? Press `s` in the table list, and type `london`:

```text
 Search for “london”                                3 of 3 tables
 public.customers.city          2 rows  London
```

`Enter` shows those rows. The search does not care about capitals, and finds the text anywhere in a value. With `=` in front, as in `=London`, only whole values count, written exactly like this.

It reads every table completely. On a large database this can take a while and is work for the server. `Ctrl-C` stops it and keeps what it has found.

Next: [Writing queries](queries.md)
