# Freesbee Guidelines

Design, architecture, security, and release standards for
[Freesbee](https://github.com/freesbee-desktop/freesbee) and its official apps.

Freesbee is a FreeBSD desktop with a small set of native apps and one
consistent look. As apps move into their own repositories under
`freesbee-desktop` (such as `weather` and `terminal`), these guidelines keep
them feeling like parts of the same system — visually, technically, and in how
they handle safety and privacy.

These documents describe the shared standards and public contracts across
repositories. Fast-moving implementation details of the shell or a specific app
stay next to their code (for example in `freesbee/docs/`).

## Contents

### Foundations
- [Design & Interface (HIG)](design.md) — colors, typography, icons, sounds,
  window patterns, dialogs, and UI tone.
- [Security](security.md) — safe-by-default rules for QML, networking, local
  files, processes, and reporting vulnerabilities.
- [Translations & Help](i18n-and-help.md) — `qsTr()`/`tr()`, Qt Linguist
  (`pt_BR`), and offline `F1` Help pages.

### Building official apps
- [Code Style](code-style.md) — Qt's conventions for C++ and QML,
  `clang-format` and `clang-tidy` configs, commit messages, and how to adopt
  them in a repository.
- [Architecture & Build](architecture.md) — `Freesbee.UI`, CMake, `qmllint`,
  AOT QML, `.desktop` files, standard CLI flags, and licensing (apps stay
  BSD-2-Clause, even when they link a GPL library).
- [Testing, Screenshots & CI](testing-and-ci.md) — CTest, `--demo`,
  `FREESBEE_SCREENSHOT`, `smoke.sh`, and FreeBSD CI.
- [Release Checklist](release-checklist.md) — quick verification list before
  publishing a version.

### Desktop & system
- [Desktop & System Services](desktop.md) — rules for `freesbee-shell`,
  `labwc`, privileged helpers (`freesbee-helperd`, `freesbee-lock`), and
  performance measurement.

## Contributing

Changes that alter an established rule should start as an issue explaining the
reason before changing the guideline or existing apps.

> [!IMPORTANT]
> Do not report security problems in public issues: please report them directly
> to security@freesbee.dev.

## License

BSD-2-Clause. See [LICENSE](LICENSE).
