# Writing queries

`F5` runs the statement in which the cursor is, and `F6` runs everything in the editor. `Ctrl-C` cancels a query that takes too long.

## Suggestions

They appear while you type, and know your tables, columns and functions:

```text
 select cu
        customer_id      integer · orders
        customers        table
        current_user     → name
```

`Tab` accepts, `↓` and `↑` choose, and `Esc` closes them. `Ctrl-Space` asks for them.

The best one comes after `JOIN … ON`. Type this, with a space at the end:

```sql
select * from orders o join customers c on
```

It offers the whole condition, `c.id = o.customer_id`, because it knows the foreign key.

## Tidy up

Type this in one line, just as it comes:

```sql
select c.name, count(*) as orders, sum(o.quantity * p.price) as total from orders o join customers c on c.id = o.customer_id join products p on p.id = o.product_id group by c.name order by total desc
```

Press `Ctrl-F`:

```sql
select
  c.name,
  count(*) as orders,
  sum(o.quantity * p.price) as total
from orders o
join customers c on c.id = o.customer_id
join products p on p.id = o.product_id
group by c.name
order by total desc
```

Only spaces and line breaks change. If the statement begins with a capital, as in `SELECT`, all keywords become capitals too. `Ctrl-Z` takes it back.

Now press `F5`:

```text
 name   orders  total
 Ada         2  64.00
 Linus       1  24.50
 Alan        1  14.70
 Grace       1  12.50
```

## Go back to an older query

`Ctrl-P` puts the query before into the editor, and `Ctrl-N` the one after. `F2` shows all of them, also from earlier days. Type a word to find the one you mean, and press `Enter`.

## Keep a query, with blanks

A query that you need often can have a name. Write this:

```sql
select * from customers where city = {{city}}
```

Press `Ctrl-S` and call it `customers in a city`. `F3` lists all kept queries. When you run this one, it asks for the city first. The value is inserted as a properly quoted text, so do not put quotes around the blank.

## Tabs

`Ctrl-T` opens a new tab with an editor and results of its own, `Ctrl-G` goes to the next one, and `Ctrl-X` closes it.

Next: [Working with results](results.md)
