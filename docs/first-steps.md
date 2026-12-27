# First steps

In this chapter you make a small shop to practise on. It lives in a container of its own, so nothing you do can harm your real data.

## Start a practice database

Run this in your shell:

```sh
docker run -d --name learn-postgres \
  -e POSTGRES_PASSWORD=learn -e POSTGRES_DB=shop \
  -p 127.0.0.1:54410:5432 postgres:18-alpine
```

The first time, Docker has to download PostgreSQL, which takes a moment.

## Open it

Start the program:

```sh
blood-pg
```

You see a list of databases, and `learn-postgres` is one of them:

```text
 Connections
    learn-postgres     postgres@127.0.0.1:54410/shop     ● running
```

Select it with `↑` and `↓`, and press `Enter`. You did not have to type a password: `blood-pg` read it from the container.

## The screen

```text
╭─────────────────╮╭──────────────────────────────────────╮
│Tables           ││ SELECT …   (F5 or Ctrl-R runs it)    │
│No tables        ││                                      │
│                 ││             the editor               │
│                 │╰──────────────────────────────────────╯
│   the tables    │╭──────────────────────────────────────╮
│                 ││ Results                              │
│                 ││ Results appear here.                 │
│                 ││             the results              │
╰─────────────────╯╰──────────────────────────────────────╯
 Connected. Write a query and press F5 or Ctrl-R, or pick a table.
 F5 run  F6 run all  …                          F1 all keys
```

There are three parts, called *panes*: the tables on the left, the editor at the top, and the results below. `Tab` goes to the next one, and `Shift-Tab` to the one before. The pane in use has a brighter border. You can also click into a pane.

The two lines at the bottom tell you what just happened, and which keys work right now.

## Fill it

Copy this SQL, and paste it into the editor. In most terminals you paste with `Ctrl-Shift-V`.

```sql
CREATE TABLE customers (
  id    int GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name  text NOT NULL,
  email text UNIQUE,
  city  text
);
CREATE TABLE products (
  id    int GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name  text NOT NULL,
  price numeric(8,2) NOT NULL CHECK (price >= 0),
  info  jsonb
);
CREATE TABLE orders (
  id          int GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  customer_id int NOT NULL REFERENCES customers,
  product_id  int NOT NULL REFERENCES products,
  quantity    int NOT NULL DEFAULT 1,
  ordered_at  timestamp NOT NULL DEFAULT now()
);
INSERT INTO customers (name, email, city) VALUES
  ('Ada', 'ada@example.com', 'London'),
  ('Linus', 'linus@example.com', 'Helsinki'),
  ('Grace', 'grace@example.com', 'New York'),
  ('Alan', NULL, 'London');
INSERT INTO products (name, price, info) VALUES
  ('Coffee mug', 12.50, '{"color": "blue", "sizes": ["S", "L"]}'),
  ('Notebook', 4.90, '{"pages": 120}'),
  ('Lamp', 39.00, NULL);
INSERT INTO orders (customer_id, product_id, quantity, ordered_at) VALUES
  (1, 1, 2, '2026-01-05 09:30'), (1, 3, 1, '2026-02-11 14:00'),
  (2, 2, 5, '2026-02-12 08:15'), (3, 1, 1, '2026-03-01 17:45'),
  (4, 2, 3, '2026-03-02 10:20');
```

Press `F6`, which runs **everything** in the editor. The line at the bottom reports each statement, and three tables appear on the left:

```text
 CREATE TABLE, CREATE TABLE, CREATE TABLE, INSERT 0 4, INSERT 0 3, INSERT 0 5 · 10 ms
```

## Your first query

Press `Ctrl-T` for a new, empty tab, and type:

```sql
select * from customers
```

While you type, suggestions appear. `Tab` accepts the marked one, and `Esc` closes them. Then press `F5`, which runs the statement at the cursor:

```text
 query                                        row 1/4 · column 1/4
   id  name   email              city
    1  Ada    ada@example.com    London
    2  Linus  linus@example.com  Helsinki
    3  Grace  grace@example.com  New York
    4  Alan   NULL               London
```

Press `Tab` to go to the results, and move around with the arrow keys.

## Stop for today

`Ctrl-Q` quits. The practice database keeps running, and the next chapters use it. When you no longer need it, this removes it **with everything in it**:

```sh
docker rm -f -v learn-postgres
```

Next: [Finding your databases](connections.md)
