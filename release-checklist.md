# Release Checklist

Run through this list before tagging and pushing a release of any official
Freesbee app.

## Versioning and docs

- [ ] `FreesbeeUI` is pinned to a Freesbee release tag (`FREESBEE_GIT_TAG`
      `vX.Y.Z`), not a branch.

- [ ] `project(freesbee-<app> VERSION X.Y.Z ...)` in `CMakeLists.txt` matches
      the release version (single source of truth; no hardcoded version drift).
- [ ] `CHANGELOG.md` has a section for `X.Y.Z`. Apps start each entry with
      one of the standard prefixes (`New`, `Feat`, `Fix`, `Break`, `Docs`);
      the core repository, which covers many components, groups its entries
      under headings by area (Desktop, Apps, System, …) instead.
- [ ] `README.md` is up to date, written in plain direct prose, includes a real
      `FREESBEE_SCREENSHOT` image in `docs/screenshots/`, and has the
      **Security** section from [Security](security.md#reporting-policy),
      word for word.
- [ ] `LICENSE` (BSD-2-Clause) and `SECURITY.md` are present and accurate.
- [ ] If the binary links a GPL library, the README's License section, the
      port's `LICENSE`/`LICENSE_COMB` and the About dialog say so
      ([Licensing](architecture.md#licensing)).
- [ ] `.gitignore` excludes `build/` and local `notes/`.

## Interface, translations, and help

- [ ] App icon (`assets/icons/freesbee-<app>.svg`) follows the `64×64`,
      `rx="16"`, `#1B3552` / `#F5B700` / `#FFFFFF` grammar with a single honey
      accent, and reads cleanly at small and large sizes in both light and
      dark modes.
- [ ] QML imports only `Freesbee.UI` (never `Mahina` directly) and uses
      `FreesbeeWindow` with `menus`, `appName`, and `helpPage`.
- [ ] `AboutDialog` shows the app icon, version, description, copyright,
      `BSD-2-Clause`, credits, and GitHub link (`https://`).
- [ ] Numbers with decimals follow the locale (`QLocale().toString`): the
      `pt_BR` screenshot shows "4,2 MiB", not "4.2 MiB".
- [ ] Translations refreshed (`<app>_update_translations`) with zero
      `unfinished` entries in `translations/freesbee-<app>_pt_BR.ts`.
- [ ] Offline Help pages exist in both `docs/help/en/<app>.md` and
      `docs/help/pt_BR/<app>.md` and are installed to `share/freesbee/help`.

## Security

- [ ] All `Text` elements displaying external/untrusted data set
      `textFormat: Text.PlainText`.
- [ ] External links opened via `openUrl()` validate `https://` (or an explicit
      safe allowlist) and never open automatically.
- [ ] Network requests (if any) use `https://`, `NoLessSafeRedirectPolicy`,
      disabled cookies, timeouts, and bounded response reads.
- [ ] Local files (if any) use `QSaveFile`, `0700` app directories (`0600` for
      files written elsewhere), and bounded reads; `--demo` touches neither
      network nor disk.
- [ ] Child processes (if any) use direct `execvp()` (no shell, except a
      terminal running a command line the user typed), `FD_CLOEXEC`, clean
      signal masks, and `closefrom(3)` on FreeBSD.

## Automated checks

- [ ] `cmake --build build` succeeds cleanly.
- [ ] `ctest --test-dir build --output-on-failure` — 100% pass.
- [ ] `cmake --build build --target freesbee-<app>_qmllint` — **0 warnings**.
- [ ] `sh tools/ci/smoke.sh build` — `version`, `demo-light`, `demo-dark`, and
      `pt_BR-demo-dark` all pass, and screenshots were visually inspected.
- [ ] `.github/workflows/ci.yml` passes on FreeBSD 15.1 after pushing.
