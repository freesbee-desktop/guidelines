# Desktop & System Services

This page covers the shared boundaries for components of the core
[freesbee](https://github.com/freesbee-desktop/freesbee) desktop repository.
Fast-moving internal design notes live next to the code in `freesbee/docs/`.

## FreeBSD first

The core Freesbee desktop is built specifically for FreeBSD (`ZFS`, `bectl`,
`pkg`, `sysrc`, `jails`, `seatd`, `DTrace`, `labwc`). It is not designed to be
a cross-platform Linux desktop.

Official standalone apps under `freesbee-desktop` follow the same FreeBSD-first
focus unless an app explicitly chooses to be cross-platform outside the org.

## Shell and compositor (`freesbee-shell` + `labwc`)

- `freesbee-shell` renders the background, top bar, bottom bar, app grid,
  quick settings, and notifications as Wayland layer-shell surfaces
  (`LayerShellQt`) over `labwc`.
- Apps publish their top-bar menus through `FreesbeeWindow.menus`
  (`MenuExport`) and discoverability through standard XDG `.desktop` files and
  hicolor SVG icons — the shell never hardcodes app internals.
- When `LayerShellQt` is absent during development inside another desktop,
  shell bars fall back to regular windows so development stays convenient.

## Privileged services

Two components form the security boundary of the desktop and follow strict
rules (documented in full in `freesbee/SECURITY.md`):

- **`freesbee-helperd`:** root service handling a fixed allowlist of system
  changes over `/var/run/freesbee-helperd.sock` (`0660`, `wheel` group by
  default), checking peer credentials, authenticating through PAM, rate-limiting
  failures, and running commands by absolute path with no shell.
- **`freesbee-lock`:** screen locker using the Wayland `ext-session-lock-v1`
  protocol and PAM authentication (`unix-selfauth-helper`, no setuid).

New privileged operations require an explicit review and must never be added by
spawning `sudo`, `su`, or shell scripts from a GUI app.

## Observability and performance

- **DTrace probes:** FreeBSD builds of `FreesbeeUI` include zero-overhead USDT
  probes (`freesbee` provider: `startup`, `frame`, `event`) so performance stays
  measurable in release builds.
- **Performance tracking:** CI runs `tools/perf/perf.py` on FreeBSD, compares
  every change against the baseline on the `perf` branch, and records startup
  time, memory use, and object counts per commit on `main`.
