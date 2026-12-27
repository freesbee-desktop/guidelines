# Security

"Safe by default" is one of Freesbee's core goals. Security is not an
afterthought added before a 1.0 release — every official app applies these
rules from its first commit.

## Privilege boundaries

- Official apps run as **unprivileged user processes**. Never require root,
  setuid binaries, or `sudo` from an app.
- Any system-wide change on FreeBSD (packages, boot environments, time,
  networking) goes strictly through `freesbee-helperd` with PAM
  authentication.

## QML rendering safety

- **Always set `textFormat: Text.PlainText`** on every QML `Text` element that
  displays untrusted or external strings (API responses, file names, decoded
  QR payloads, terminal OSC titles, error strings, saved config data).
  Qt Quick's default `Text.AutoText` interprets HTML tags as RichText.
- **Never open URLs automatically** (for example after scanning a QR code or
  receiving a notification). Always show the destination clearly and wait for
  an explicit click.
- **Validate URLs before `QDesktopServices::openUrl()`:**
  - For fixed documentation/repository links (such as the About dialog), allow
    only `https` with a non-empty host.
  - For apps whose purpose is opening user-supplied links (such as a QR
    reader), allow only an explicit allowlist (`https`, `http`, `mailto`) —
    never `file://`, `javascript:`, or arbitrary URI schemes.

## Networking and privacy

- **No telemetry, no analytics, no silent phone-home, and no automatic location
  tracking** (IP or GPS) without explicit user action.
- **No API keys or secrets committed to repositories.**
- For every `QNetworkRequest`:
  - Use `https://` endpoints only.
  - Set `QNetworkRequest::RedirectPolicyAttribute` to
    `QNetworkRequest::NoLessSafeRedirectPolicy` (blocks `HTTPS → HTTP`
    downgrades).
  - Disable automatic cookie loading and saving
    (`QNetworkRequest::Manual`) unless a feature explicitly needs cookies.
  - Set a transfer timeout (`setTransferTimeout(...)`, e.g. 15 seconds).
  - Set a clear `User-Agent: freesbee-<app>/<version>`.
- **Bound response sizes:** never call unbounded `reply->readAll()` on
  untrusted network responses. Read at most `kMaxBytes + 1` with
  `reply->read(...)` and reject oversized payloads cleanly.
- **Validate parsed data:** check `std::isfinite(...)` and valid numeric ranges
  (for example latitude in `[-90, 90]`, longitude in `[-180, 180]`), cap list
  sizes, and sanitize control characters.

## Local files and persistence

- Write user config and cache files atomically with `QSaveFile`.
- Create the app's own config and cache directories with `0700`
  (`ReadOwner | WriteOwner | ExeOwner`), so user data (saved cities, settings,
  caches) is not readable by other users on multi-user FreeBSD machines; files
  inside them are then private whatever the umask. A file the app writes
  anywhere else gets `0600` (`ReadOwner | WriteOwner`).
- Cap file read sizes when loading JSON/config files from disk, and treat disk
  data as untrusted input.
- Do not write anything to disk in `--demo` mode or in stateless utilities.

## Child processes and terminals

- **Never invoke a shell (`/bin/sh -c`) to run commands.** Pass arguments as an
  explicit `argv` vector to `execvp()` or `QProcess`, so no file name, network
  value or setting can become shell syntax.
  - The one exception is a terminal running a command line the **user** typed
    for it (`freesbee-terminal -e "htop -d 5"`, as in xterm): the user is
    asking their shell to run it. Never build that string from anything else.
  - Small launcher scripts that are part of the desktop itself (such as
    `freesbee-open-terminal`) may be `sh`, as long as they pass their
    arguments on with `"$@"` and never `eval` them.
- Mark file descriptors created by the parent with `FD_CLOEXEC`.
- When using `forkpty()` / `fork()`:
  - Reset the inherited signal mask (`sigprocmask`) and default signal handlers
    in the child before `execvp()`.
  - Close inherited file descriptors `>= 3` (`closefrom(3)` on FreeBSD).
- In terminal emulators:
  - Do not enable OSC 52 clipboard writes from programs inside the terminal.
  - Sanitize `ESC` (`U+001B`) and C1 CSI (`U+009B`) and cap size when pasting
    text so pasted content cannot break out of bracketed paste mode.
  - Strip control characters and bound length on OSC window titles.

## Reporting policy

Every official repository under `freesbee-desktop` must include:

1. A root `SECURITY.md` describing the app's threat model, supported versions,
   and private reporting via **security@freesbee.dev**.
2. A **Security** section in `README.md`, right before **License**, with
   this notice, word for word, so every repository says the same:

   ```markdown
   ## Security

   > [!IMPORTANT]
   > Please do not report security problems in public issues: email
   > security@freesbee.dev instead. See [SECURITY.md](SECURITY.md).
   ```

   The smoke test checks that both files mention the address (see
   [Testing, Screenshots & CI](testing-and-ci.md)).
