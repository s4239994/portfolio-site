Title: redis-java: A Redis Server From Scratch
Date: 2026-12-12
Tags: java, networking, systems
Summary: A Redis server in plain Java with no dependencies. It speaks the real wire protocol, so redis-cli connects without knowing the difference.

**Source code:** [github.com/s4239994/redis-java](https://github.com/s4239994/redis-java)

I wanted to know what actually happens between typing `SET foo bar` and
getting `+OK` back. So I wrote the server end myself, following the
Codecrafters "Build your own Redis" challenge.

## How it works

- Parses RESP, Redis's wire protocol, by hand. It also accepts inline
  commands, so you can talk to it with plain `nc`.
- Each client gets its own virtual thread. Commands run one at a time behind
  a single lock, which gives the same guarantee Redis's single thread does.
- Keys can expire. An expired key is removed when someone reads it, and a
  background sweep catches the rest.
- `BLPOP` waits on a condition variable instead of polling. A waiting client
  sleeps until someone pushes to the list.
- `MULTI`/`EXEC` transactions run every queued command without any other
  client getting a turn in between.
- Snapshots are saved in Redis's own RDB format. Saves write to a temporary
  file and then rename it, so a crash mid-save can't corrupt the old one.
- An end-to-end test starts the server on a random port and checks every
  command over TCP, including 50 clients incrementing one counter at once.
  It runs in CI on Linux, macOS and Windows.

## Stack

Java 21, plain `javac`, no dependencies.
