# Staying safe

## The forgotten WHERE

Type this into the editor, and press `F5`:

```sql
delete from orders
```

It does not run yet:

```text
 (y/n) No WHERE: this deletes ALL rows of orders. There is no undo. Run it?
```

Press `n`. The same happens for an `UPDATE` without `WHERE`.

This is a net for a mistake that everybody makes once, and no more than that. `WHERE true` passes, and `TRUNCATE` and `DROP` do not ask.

## Try something, and take it back

Between `BEGIN` and `COMMIT`, nothing is final. Run these one after the other with `F5`:

```sql
begin;
update products set price = price * 2 where id = 1;
select * from products;
rollback;
```

After `begin`, the top line says `IN TRANSACTION`. The `select` shows the new price, and after `rollback` it is the old one again. With `commit` instead, the change would stay.

Do not leave a transaction open for long. Others may have to wait for you.

## Read-only

Press `w` on a connection in the list. The server then refuses every change, and the top line says `READ-ONLY`. For a database that you only want to look at, this is the best protection.

It protects you from accidents, not from somebody who wants to get around it: a statement can switch it off again.

Redis has no such thing. There, `blood-pg` itself asks the server about each command, and refuses those that are not known to only read.

## Before something big

Take a snapshot. It is one key, and the next chapter is about it.

Next: [Snapshots and backups](snapshots.md)
