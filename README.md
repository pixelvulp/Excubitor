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

One file, no dependencies beyond the Vixen interpreter — and riding along
with it, **Custos** (`custos.vix`), the guard fox: it watches who is logged
into the machine, growls at trespassers, and — if you flip `enforce` —
removes them. See [The guard fox](#the-guard-fox--custosvix) below.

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

## The guard fox — custos.vix

**Custos** (Latin: *the guard*) is the sentry that pairs with the watchman.
It watches who is logged into the machine (`who -u`), and anyone not on its
`trusted` list is a trespasser. One file, same interpreter, no new
dependencies:

```sh
vixen custos.vix init        # write an example custos.conf.vix
vixen custos.vix who         # show sessions + the fox's verdict (never acts)
vixen custos.vix scan        # one pass: growl at (and, if enforce, remove) trespassers
vixen custos.vix watch       # scan every poll seconds — run this under Excubitor
vixen custos.vix excubitor   # is the watchman on duty?
```

Its config (`custos.conf.vix`, also a Vixen module — optional; without it the
fox trusts only root and growls):

```vix
let trusted = ["bee"]      # users the fox never touches ("root" always is)
let poll = 30              # seconds between scans in watch mode
let enforce = false        # false: growl (alert + log). true: remove their sessions
let lock_account = false   # with enforce, also lock the account (needs root)
let allow_self = false     # let the fox remove its own user? almost always no
let use_sudo = true        # non-root teeth: remove via `sudo -n` (needs a sudoers entry)
let log = "custos.log"     # where the fox writes what it saw and did
```

`enforce` is the fox's teeth, and it ships **off**: `false` only alerts and
logs. `true` removes a trespasser with `pkill -KILL -u <user>` (optionally
`usermod -L`), logs every command it ran and its exit code. Three guards
against biting the wrong leg:

- **A non-root fox bites through `sudo -n`.** The kernel won't let bee kill
  another user's processes, so the fox prefixes the two removal commands
  with `sudo -n` (never prompts; fails cleanly when no sudoers entry exists)
  and logs the command, its exit code and stderr. Give it teeth with a
  narrow sudoers entry — `custos.vix teeth` prints the exact lines for the
  current user. With `use_sudo: false`, non-root enforce downgrades to
  growl-only instead.
- **The fox never removes its own user** unless `allow_self: true` says it
  may (the one legitimate case: locking your own compromised account from
  another machine).
- `root` is always trusted, whatever the config says.

Sessions are read from `who -u`; if that comes back empty while `w -h` sees
users (some servers don't populate `utmp` for `who`), the fox falls back to
`w -h` — sessions from that source have no pid column and report `pid 0`,
which removal doesn't need (`pkill -u` works by user).

The pairing is mutual. Run the fox as a supervised service, so a trespasser
who kills the fox only gets it back with backoff:

```vix
let services = {
    guard: {
        cmd: "vixen custos.vix watch",
        autostart: true,
        restarts: 1000000,       # the fox comes back. always.
        backoff: 1,
        backoff_max: 60,
        grace: 2,
    },
}
```

And `custos.vix excubitor` turns the question around — it checks for a live
`excubitor.vix daemon`/`supervise` process and reports the supervised
services, alerting and logging `EXCUBITOR down` (exit code 1) when the
watchman is off duty.

## Limits worth knowing

- `cmd` should stay in the foreground: a command that backgrounds its own
  children and exits looks like a crash.
- A `cmd` that daemonizes itself into a new session escapes the group kill.
- Ctrl-C on a foreground `supervise` stops the watching, not the services —
  they keep running until a `stop`, `halt`, or reboot.

## License

MIT — see [LICENSE](LICENSE).
