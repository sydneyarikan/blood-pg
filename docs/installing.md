# Installing

You need Linux on a 64-bit Intel or AMD computer. To find databases in containers, `blood-pg` also needs the `docker` command and permission to use it. Everything else works without Docker.

## Download it

1. Open the [releases page](https://github.com/sydneyarikan/blood-pg/releases) and download the file for Linux, whose name ends in `linux-x64.tar.gz`.
2. Unpack it, and put the program where your shell finds it:

```sh
tar xzf blood-pg-*-linux-x64.tar.gz
mkdir -p ~/.local/bin
mv blood-pg-*/blood-pg ~/.local/bin/
```

3. Check that it works:

```sh
blood-pg --version
```

If the shell says `command not found`, then `~/.local/bin` is not in your `PATH`. On many systems it is enough to log out and in again.

The program is one single file, and this tutorial is inside it: `blood-pg docs` opens it. The same pages are in the folder `docs` of the download.

## Or build it yourself

`blood-pg` is written in [Blood](https://blood-lang.org). With Blood 0.0.24 installed:

```sh
git clone https://github.com/sydneyarikan/blood-pg.git
cd blood-pg
blood build blood_pg.main -o ./blood-pg
```

## Check Docker

```sh
docker ps
```

If this shows a table, even an empty one, all is well. If it says `permission denied`, your user may not use Docker yet. Docker's own guide explains [how to allow it](https://docs.docker.com/engine/install/linux-postinstall/).

Next: [First steps](first-steps.md)
