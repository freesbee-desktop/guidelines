# Architecture & Build

These rules keep Freesbee and its apps independent, fast to start, and easy to
maintain across separate repositories.

## Repository boundaries

- **Official standalone apps** live under `github.com/freesbee-desktop/<app>`
  with binary name `freesbee-<app>` (for example `freesbee-weather`,
  `freesbee-terminal`).
- **Check that the name is free** before choosing it: the binary, the
  `.desktop` file, the icon and the help page must not match anything the core
  installs (listed in `freesbee/port/x11/freesbee/pkg-plist`) or another
  official app. Two packages installing the same file conflict, and a
  development install silently overwrites one with the other.
- **Apps always `import Freesbee.UI`, never `import Mahina` directly.**
  `Freesbee.UI` re-exports Mahina's types, so one import is enough and the base
  can evolve without rewriting apps.
- **Generic UI components go to [Mahina](https://github.com/ajunior/mahina).**
  Only desktop-specific chrome or FreeBSD-specific integrations belong in
  Freesbee or its apps.
- **Never import `Freesbee.Shell` or another app.** Talk to the shell only
  through public interfaces (`FreesbeeWindow.menus`, `AppHelp`, D-Bus, or the
  control API).
- **Isolate replaceable backends** (such as VT emulators, screen capture, or
  data providers) behind a small C++ interface so the UI and core logic stay
  clean and unit-testable.

## Standard repository layout

```
<app>/
├── CMakeLists.txt
├── LICENSE                     # BSD-2-Clause
├── README.md
├── CHANGELOG.md
├── SECURITY.md
├── .gitignore                  # ignores build/, notes/, editor files
├── freesbee-<app>.desktop
├── assets/icons/
│   └── freesbee-<app>.svg
├── src/                        # C++20 core, backend, Qt/QML bridge, main.cpp
├── qml/                        # Freesbee.UI views (Main.qml, AboutDialog.qml, ...)
├── translations/               # CMakeLists.txt + freesbee-<app>_pt_BR.ts
├── docs/
│   ├── help/
│   │   ├── en/<app>.md
│   │   └── pt_BR/<app>.md
│   └── screenshots/            # real FREESBEE_SCREENSHOT captures for README
├── tools/ci/
│   └── smoke.sh
├── tests/                      # CTest unit tests
└── .github/workflows/ci.yml
```

Keep personal design explorations and mockups in `notes/` and ignore `notes/`
in `.gitignore`.

## Licensing

Every official app keeps Freesbee's licence: its own code is
**BSD-2-Clause**, whatever it links.

- Prefer permissive or LGPL dependencies (Qt is LGPL).
- Linking a **GPL library** is allowed when nothing else does the job on
  FreeBSD (for example libmpv, whose FreeBSD package is the GPL build and the
  only one with OSS audio). Then:
  - Only **link** it: never copy GPL code into the repository, so the source
    stays BSD-2-Clause.
  - Say so in the README's **License** section, word for word apart from the
    library:

    ```markdown
    BSD-2-Clause. See [LICENSE](LICENSE).

    The `freesbee-<app>` binary links <library> (GPLv2+), so the program as
    distributed is covered by the GPL as a whole; the code in this
    repository stays BSD-2-Clause.
    ```

  - The port declares both: `LICENSE= BSD2CLAUSE GPLv2+` with
    `LICENSE_COMB= multi` (both apply, not a choice).
  - The About dialog credits the library with its licence.
- The core (`freesbee-desktop/freesbee`) never links a GPL library, so
  Freesbee itself stays BSD-2-Clause end to end.

## CMake and Qt 6 conventions

- **Toolchain:** CMake 3.21+, Ninja, C++20 (`CMAKE_CXX_STANDARD 20`,
  `CMAKE_CXX_STANDARD_REQUIRED ON`, `CMAKE_CXX_EXTENSIONS OFF`), Qt 6.5+.
  FreesbeeUI declares `cxx_std_20` as a public compile feature, so an app that
  links it builds as C++20 at least; the C++ standard is part of FreesbeeUI's
  public contract. What C++20 to use and what to avoid is in
  [Code Style](code-style.md#language).
- **Qt policies:** always enable `QTP0004 NEW` and `QTP0005 NEW` when known.
- **Single version source of truth:** set `project(freesbee-<app> VERSION X.Y.Z ...)`
  in `CMakeLists.txt` and pass it into C++ via `target_compile_definitions`
  (do not duplicate version strings across `.cpp` files).
- **Prefer system packages on FreeBSD:** use `find_package` or `pkg_check_modules`
  first for C/C++ libraries (e.g. `libvterm`, `zxing-cpp`), with a
  `FetchContent` fallback when useful for development hosts.
- **Pull `FreesbeeUI` with `FetchContent`** when `NOT TARGET FreesbeeUI::FreesbeeUI`.
  Support `-DFETCHCONTENT_SOURCE_DIR_FREESBEE=...` and
  `-DFETCHCONTENT_SOURCE_DIR_MAHINA=...` for local multi-repo development.
- **Pin `FreesbeeUI` to a Freesbee release tag** (`GIT_TAG vX.Y.Z`), never a
  branch such as `main`: a build must give the same result next month, and a
  change in the core must not break an app that did not change. Move the pin
  deliberately when the app needs something newer, and test it.
- **QML module setup:**
  - Strip the `qml/` prefix with `QT_RESOURCE_ALIAS` on each QML file so
    `engine.loadFromModule("Freesbee.<App>", "Main")` resolves cleanly.
  - Declare `DEPENDENCIES TARGET FreesbeeUI TARGET Mahina` on
    `qt_add_qml_module`. Even though QML code only writes `import Freesbee.UI`,
    listing both CMake targets lets `qmllint` and `qmlcachegen` resolve
    re-exported Mahina types — typically lifting AOT compilation from ~45% to
    ~85%+.

## QML and C++ hygiene

- Put `pragma ComponentBehavior: Bound` at the top of every QML file of an
  official app. The core repository adopts it as files are written or changed:
  every new QML file there has it too.
- **Zero `qmllint` warnings** (`cmake --build build --target freesbee-<app>_qmllint`).
- Pass C++ controllers via `engine.setInitialProperties(...)` and
  `required property <ControllerType> controller` in `Main.qml` (avoid
  `setContextProperty`).
- Mark controller types `QML_UNCREATABLE("Provided by the application")`. For
  instantiable `QML_ELEMENT` classes (such as custom `QQuickPaintedItem`s), do
  not mark the C++ class `final` (Qt's `QQmlElement<T>` inherits from `T`).
- Never set `width:` or `height:` directly on items managed by a `RowLayout` /
  `ColumnLayout` / `GridLayout`; use `Layout.preferredWidth` /
  `Layout.preferredHeight`.
- Never put `MouseArea { anchors.fill: parent }` directly inside a `Row` or
  `Column`; wrap it in an `Item` or `Rectangle`.
- Do not shadow built-in `QQuickItem` property names such as `state`.

## Desktop integration and CLI flags

- Call `Freesbee::prepareEngine(engine)` before loading QML.
- Call `app.setDesktopFileName(QStringLiteral("freesbee-<app>"))` to match
  `freesbee-<app>.desktop` so the shell ties windows to the app icon and grid.
- Install:
  - binary → `${CMAKE_INSTALL_BINDIR}`
  - `.desktop` → `${CMAKE_INSTALL_DATADIR}/applications`
  - `.svg` icon → `${CMAKE_INSTALL_DATADIR}/icons/hicolor/scalable/apps`
  - help pages → `${CMAKE_INSTALL_DATADIR}/freesbee/help`
  - `.qm` files → `${CMAKE_INSTALL_DATADIR}/freesbee-<app>/translations`
- Standard CLI options every app should support via `QCommandLineParser`:
  - `--help`, `--version`
  - `--demo` — loads realistic offline sample state without touching the
    network or writing user config/cache (used for reviews, README screenshots,
    and CI).
  - `--dark` — starts with `Theme.dark = true`.
