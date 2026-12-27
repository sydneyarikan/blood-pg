# Changing data

You can always write `UPDATE`, `INSERT` and `DELETE` yourself. But for small changes there is a quicker way, which shows you the exact SQL before anything happens.

## Change one value

1. Show the rows of `customers`: select it in the table list and press `Enter`.
2. Press `Tab` until you are in the results, and go to the city of Ada.
3. Press `e`, change `London` to `Paris`, and press `Enter`.

Now you see what would run:

```sql
UPDATE "public"."customers"
SET "city" = 'Paris'
WHERE "id" = '1'
  AND pg_catalog.format('%s', "city") = 'London'
RETURNING *
```

`y` runs it, and `n` goes back to editing. The part with `'London'` is there on purpose: if somebody else has changed the city in the meantime, nothing happens, and you do not overwrite their work.

In the field, `Ctrl-N` stands for `NULL`, and `Alt-Enter` begins a new line.

`a` adds a row, and `d` deletes the selected one. Both also show you the SQL first.

> This works for results that come straight from one table and contain its primary key.

## Several changes, all or none

Press `s` instead of `y`, and the change is only **collected**. Try it:

1. Change the city of Grace to `Boston`, and press `s`.
2. Go to Linus, press `d`, and then `s`.

Collected values are yellow, and rows to be deleted are red. Nothing is saved yet. `w` shows the list:

```text
 Collected changes                      2 changes: all or none
 change  customers, id 3 · city: New York → Boston
 delete  customers, id 2
```

Press `y` to make them all:

```text
 Change 2 of 2 failed, so none was made. ERROR 23503: update or delete on table "customers"…
 Key (id)=(2) is still referenced from table "orders".
```

Linus still has an order, so PostgreSQL refuses. And because one change failed, Grace stayed in New York as well. This is the point of collecting: you never end up with half of your changes.

Press `w` again, select the deletion, and drop it with `d`. Now `y` works. `x` drops all of them.

Collected changes exist only while the program runs. If you quit, it reminds you first.

## Test data

Select `customers` in the table list, press `g`, and type how many rows you want. An `INSERT` appears in the editor that makes them up, with names, e-mail addresses and so on that suit the columns. It also respects foreign keys. Look at it, change what you like, and run it with `F5`.

Next: [Staying safe](safety.md)
