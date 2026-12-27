# When something goes wrong

## My database is not in the list

- Is it running? Look with `docker ps`.
- Press `r` to search again.
- Can your computer reach it? A container without a published port has no address outside of Docker. `docker ps` shows something like `127.0.0.1:5432->5432/tcp` if it has one. In a compose file, that is the part under `ports:`.
- Hidden folders and those like `node_modules` are not searched for compose files.
- Databases that do not run in Docker are never found. Add them with `a`.

## It says that Docker needs permission

Your user may not use Docker. See [Installing](installing.md).

## The password is wrong

PostgreSQL reads `POSTGRES_PASSWORD` only when it creates the database. If you have changed it in the compose file later, the old password still counts. Save the connection with `s`, and correct the password in the form.

## Copying gives nothing

Install `wl-clipboard` if your desktop uses Wayland, or `xclip` if it uses X11.

## Selecting text with the mouse does not work

`blood-pg` uses the mouse itself. Hold `Shift` while you drag, which works in most terminals.

## `blood-pg docs` opens nothing

The command always prints where the pages are, so you can open `index.html` there yourself. Over SSH there is no browser to open. You can then name a folder, and copy it to your own computer:

```sh
blood-pg docs ./pages
```

## A connection is called docs

Then `blood-pg docs` shows this tutorial and not your database. Open it from the list.

## A query hangs

`Ctrl-C` cancels it. If it waits for somebody else, `F7` shows who, in the column `blocked by`.

## It is something else

Please [open an issue](https://github.com/sydneyarikan/blood-pg/issues), and say what you did and what you saw. Leave out passwords and real data.

Next: [Limits and details](details.md)
