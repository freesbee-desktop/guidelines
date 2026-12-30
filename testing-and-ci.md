# Testing, Screenshots & CI

Every official app must build cleanly on FreeBSD, pass automated unit tests,
produce zero `qmllint` warnings, and survive an offscreen GUI boot check before
merging or releasing.

## Unit tests (CTest)

- Keep parsing, formatting, protocol handling, and core logic in a static
  library separate from the Qt Quick UI so it compiles and runs fast under
  CTest without a display.
- Fix the default locale (`QLocale::setDefault(QLocale::c())`) at the start of
  tests that assert English formatting so tests stay deterministic on any
  developer machine.
- Test security boundaries explicitly (for example invalid coordinates,
  malformed URIs, OSC title sanitization, and bracketed-paste breakout
  attempts).

## QML linting and AOT compilation

- Run the app's `qmllint` target in CI and locally:

  ```sh
  cmake --build build --target freesbee-<app>_qmllint
  ```

- The target is **0 warnings**.
- Periodically check `all_aotstats` to confirm that the app's QML module
  compiles ahead of time (typically 80%+ when `DEPENDENCIES TARGET FreesbeeUI
  TARGET Mahina` is declared).

## Offscreen smoke test (`tools/ci/smoke.sh`)

Every official app ships a POSIX `sh` smoke test script (`tools/ci/smoke.sh`)
that can be run identically on a developer machine and in CI:

1. Verify `freesbee-<app> --version`.
2. Run any headless CLI checks (when the app has CLI functionality).
3. Boot the GUI offscreen with `QT_QPA_PLATFORM=offscreen` and
   `FREESBEE_SCREENSHOT=<dir>` in `--demo` mode:
   - light mode (`--demo`)
   - dark mode (`--demo --dark`)
   - Brazilian Portuguese (`LANG=pt_BR.UTF-8 LC_ALL=pt_BR.UTF-8 --demo --dark`)
     when the `.qm` file was built.
4. Fail on any non-zero exit code, any QML runtime error in stderr/stdout
   (`\.qml:[0-9]+|ReferenceError|TypeError|Binding loop|Cannot assign|is not a
   type|failed to load|module .* is not installed`), or a missing PNG.
5. Create a temporary `XDG_RUNTIME_DIR` with mode `0700` when unset and clean it
   up on exit with `trap`.
6. Fail when `README.md` or `SECURITY.md` does not give the address for
   security reports (see [Security](security.md#reporting-policy)):

   ```sh
   for doc in README.md SECURITY.md; do
       grep -q 'security@freesbee.dev' "$doc" || { echo "FAIL $doc: no security notice"; exit 1; }
   done
   ```

## README screenshots

Capture README screenshots directly from the real binary using
`FREESBEE_SCREENSHOT` in `--demo` mode and store them in
`docs/screenshots/<app>.png`. Do not commit hand-drawn mockups as app
screenshots.

## GitHub Actions CI (`.github/workflows/ci.yml`)

- Set top-level `permissions: contents: read` and `concurrency` to cancel
  superseded PR runs.
- Test on **FreeBSD 15.1** via `vmactions/freebsd-vm@v1` using standard `pkg`
  packages (`cmake ninja git qt6-base qt6-declarative qt6-tools` plus any
  app-specific packages such as `libvterm`).
- Run, in order:
  1. `cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release`
  2. `cmake --build build`
  3. `ctest --test-dir build --output-on-failure`
  4. `cmake --build build --target freesbee-<app>_qmllint`
  5. `sh tools/ci/smoke.sh build shots`
  6. `python3 tools/icon-lint.py --strict assets/icons` (with `librsvg2-rust`
     installed; see [App icons](design.md#checking-icons))
- Upload `shots/` as a workflow artifact (`if: always()`) so visual regressions
  can be inspected directly from CI runs.
