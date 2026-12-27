# Translations & Help

## Language policy

- **English is the default language** for all source strings, documentation,
  comments, commit messages, and changelogs.
- **Brazilian Portuguese (`pt_BR`)** is the first translation maintained across
  Freesbee and every official app.

## Making strings translatable

- Wrap every user-facing string in QML with `qsTr(...)`.
- Wrap every user-facing string in C++ with `tr(...)` (inside `Q_OBJECT`
  classes) or direct `QCoreApplication::translate("Context", "...")` calls.
- **Do not hide `translate()` behind custom C++ helper functions or macros.**
  Qt's `lupdate` scans source code syntactically and will miss strings passed
  through wrapper functions.
- **Keep FreeBSD terms as they are.** Names of systems, programs, commands
  and file systems are never translated: FreeBSD, ZFS, UFS, ARC, `pkg`,
  `sysrc`, `bectl`, labwc. Neither are FreeBSD's own terms that have no
  everyday equivalent and that users find, as is, in the FreeBSD Handbook,
  man pages and forums — translating them would leave the user unable to
  search for help. Ordinary concepts that have a natural word in the language
  are translated.

  | English | pt_BR | Why |
  |---|---|---|
  | jail | jail | FreeBSD term, used as is by Brazilian users |
  | port, ports tree | port, árvore de ports | FreeBSD term |
  | dataset, pool, snapshot | dataset, pool, snapshot | ZFS terms |
  | swap | swap | in common use |
  | boot environment | ambiente de boot | ordinary words describe it |
  | package | pacote | ordinary word |
  | file system | sistema de arquivos | ordinary words |

  When a new term comes up, check how the core's
  `translations/freesbee_pt_BR.ts` already writes it and follow that, so the
  desktop and every app use the same word.
- Use `QLocale()` for locale-aware formatting (decimal separator, weekday
  names, default measurement system, API language parameter when supported):
  `QLocale().toString(v, 'f', 1)`, never `QString::number(v, 'f', 1)`, so
  "18.4 GiB" in English is "18,4 GiB" in Portuguese. The same goes for sizes,
  percentages, load averages and anything with a decimal separator. Add a
  unit test that sets `QLocale::setDefault(QLocale(QLocale::Portuguese,
  QLocale::Brazil))` and expects the comma, then sets the C locale back.
- Always visually inspect translated screenshots (`LANG=pt_BR.UTF-8`):
  Portuguese strings are often 15–30% longer than English and can clip inside
  compact cards if not checked.

## Translation build pipeline (`translations/CMakeLists.txt`)

Follow Freesbee's pattern so translations are optional when `qt6-tools` is not
installed:

1. Find `Qt6 6.7 QUIET COMPONENTS LinguistTools`; if absent, log a status
   message and return so the app still builds in English.
2. Define `qt_add_lupdate` with a dedicated update target (e.g.
   `<app>_update_translations`) and options `-no-obsolete -locations relative`.
3. Define `qt_add_lrelease` copying compiled `.qm` files into
   `${CMAKE_BINARY_DIR}/translations/` (for running directly from `build/`)
   and installing them to
   `${CMAKE_INSTALL_DATADIR}/freesbee-<app>/translations`.
4. In `main.cpp`, load `freesbee-<app>_<locale>.qm` via `QTranslator` searching
   the build translations directory first, then the install directory, then
   `QStandardPaths::GenericDataLocation`.

When some sources are built only on one platform (such as a FreeBSD backend
and a Linux development backend), list them all in `qt_add_lupdate(... SOURCES
...)` as well: `lupdate` only reads the sources of the targets being built, so
refreshing on the other platform would delete those strings and their
translations.

Refresh `.ts` files whenever source strings change:

```sh
cmake --build build --target <app>_update_translations
```

No `type="unfinished"` entries should remain in `pt_BR` at release time.

## Offline Help (`F1`)

Every official app ships its own offline documentation opened by pressing `F1`
in the Freesbee Help viewer (`freesbee-help`):

1. Set `helpPage: "<app>"` and `appName: qsTr("<App>")` on `FreesbeeWindow` in
   `Main.qml`. `FreesbeeWindow` automatically binds `F1` to
   `AppHelp.open("<app>")` and prepends **\<App\> Help** to the **Help** menu.
2. Write plain GitHub-flavored Markdown (no raw HTML) in:
   - `docs/help/en/<app>.md`
   - `docs/help/pt_BR/<app>.md`
3. Cover what the app does, its main controls, keyboard shortcuts (in a
   Markdown table), and any privacy/storage notes. Keep the prose short and
   practical.
4. Install the directory in `CMakeLists.txt`:

   ```cmake
   install(DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}/docs/help/
           DESTINATION ${CMAKE_INSTALL_DATADIR}/freesbee/help)
   ```

Preview a page locally while writing it:

```sh
FREESBEE_HELP_DIR=docs/help/pt_BR freesbee-help <app>
```
