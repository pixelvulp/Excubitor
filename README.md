# Excubitor - the supervisor process for skulk

```
  /|,,  "))   __
 (0     /    /  \    keeps watch.
  \  \_( __ /    /
  (_/  _/ \_\
```

**Excubitor** is a small process supervisor — written in
[Vixen](https://github.com/pixelvulp/Vixen), a small, friendly scripting
language. It keeps long-running commands up: starts them detached, watches
them, restarts the ones that crash with doubling backoff, and stops them
cleanly.

One file, no dependencies beyond the Vixen interpreter.

## Quick start

Build and install Vixen first (one `cc` command, see the Vixen README), then:

```sh
vixen excubitor.vix init                 # write an example excubitor.conf.vix
$EDITOR excubitor.conf.vix
vixen excubitor.vix start                # start every autostart service
vixen excubitor.vix status
```

With Vixen on your `PATH`, the script also runs directly via its shebang:

```sh
chmod +x excubitor.vix
./excubitor.vix status
```

## Commands

```sh
vixen excubitor.vix init                 # write an example excubitor.conf.vix
vixen excubitor.vix start [name ...]     # start services (no names: every autostart one)
vixen excubitor.vix stop [name ...]      # stop services (no names: all of them)
vixen excubitor.vix restart [name ...]   # stop then start
vixen excubitor.vix status               # what is up, since when, how often it crashed
vixen excubitor.vix log <name> [lines]   # tail a service log (default 30 lines)
vixen excubitor.vix supervise            # the watch loop, foreground (Ctrl-C stops watching)
vixen excubitor.vix daemon               # the watch loop, backgrounded
vixen excubitor.vix halt                 # stop every service and the daemon
```

Options: `--config <file>` (or `-c`, or `$EXCUBITOR_CONFIG`) — default
`excubitor.conf.vix`.

## Configuring services

The config is a Vixen module — plain Vixen, evaluated on load:

```vix
let services = {
    web: {
        cmd: "python3 -m http.server 8080",
        cwd: "/srv/www",          # optional
        env: {PORT: "8081"},      # optional
        autostart: true,          # optional (default true): picked up by bare `start` and `daemon`
        restarts: 5,              # optional (default 5): crashes in a row before Excubitor gives up
        backoff: 1,               # optional (default 1): seconds before the first restart, doubling
        backoff_max: 30,          # optional (default 30): ceiling for the doubling
        grace: 5,                 # optional (default 5): seconds between SIGTERM and SIGKILL
    },
}

let poll = 0.5                  # optional (default 1): seconds between liveness checks
let state_dir = ".excubitor"    # optional (default .excubitor): state, pids, logs
```

## How it works

- Every service runs detached in its **own session** (`setsid`, so pid ==
  pgid); its stdout/stderr is appended to `<state_dir>/logs/<name>.log`.
- **Liveness** is read from `/proc/<pid>/stat` — a zombie counts as dead,
  which `kill -0` alone would miss.
- **Stopping** means SIGTERM to the whole process group, a grace wait, then
  SIGKILL to the group — pipelines and children go down with their parent.
- **Crashes** restart with doubling backoff; exceeding the service's
  `restarts` budget marks it `failed` until you start it again.
- `<state_dir>/state.tsv` is the **single source of truth**, shared by the
  CLI and the watch loop: the loop re-reads it every tick, so anything the
  CLI writes (a `stop`, a manual `start`) is honored on the next tick — the
  daemon never resurrects a service you stopped.
- The daemon **hops to the fast `--native` engine** for its poll loop (the
  same trick `vixwatch.vix` uses in the Vixen repo).

## Limits worth knowing

- `cmd` should stay in the foreground: a command that backgrounds its own
  children and exits looks like a crash.
- A `cmd` that daemonizes itself into a new session escapes the group kill.
- Ctrl-C on a foreground `supervise` stops the watching, not the services —
  they keep running until a `stop`, `halt`, or reboot.

## License

MIT — see [LICENSE](LICENSE).
