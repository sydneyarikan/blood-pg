# Redis

Redis is not a database of tables. It keeps values, and each has a name, the *key*. So its screen is different too: the keys are on the left, and the value of the selected one on the right.

## A practice Redis

```sh
docker run -d --name learn-redis -p 127.0.0.1:54411:6379 redis:alpine
docker exec learn-redis redis-cli set greeting hello
docker exec learn-redis redis-cli hset user:1 name Ada city London
docker exec learn-redis redis-cli zadd scores 310 Ada 275 Linus
```

Press `r` in the list of connections, and open `learn-redis`:

```text
 Keys                    3 of 3   user:1                    hash
 greeting                string   field  value
 scores                    zset   city   London
 user:1                    hash   name   Ada
```

`Enter` goes to the value, and `Esc` back to the keys.

## Find a key

`/` searches. `user` finds it anywhere in a key, and `user:*` is a pattern in which `*` stands for anything.

## Change a value

Go to the city of `user:1`, and press `e`. The command that changes it appears in the bottom line, ready for you to edit:

```text
 This will run: HSET user:1 city London
```

`Enter` runs it. So you learn the commands along the way. `d` deletes the element, or on the left the whole key, and `t` sets how many seconds a key may live.

## Any command

`:` opens a line for commands. Try these:

```text
INCR visits
ZRANGE scores 0 -1 WITHSCORES
```

`↑` brings back earlier ones. Commands that would delete everything, such as `FLUSHALL`, ask first.

## Clean up

```sh
docker rm -f -v learn-redis
```

Next: [All keys](keys.md)
