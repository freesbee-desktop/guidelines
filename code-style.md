# Code Style

Freesbee follows Qt's own conventions, the
[Qt Coding Style](https://wiki.qt.io/Qt_Coding_Style) and
[Qt Coding Conventions](https://wiki.qt.io/Coding_Conventions) for C++ and the
[QML Coding Conventions](https://doc.qt.io/qt-6/qml-codingconventions.html).
The code then reads like Qt's documentation and examples, and like most of
KDE, which is where contributors are most likely to come from. Tools check
what they can; this page covers the rest.

The shared configuration files are in [`templates/`](templates/). Copy them
to the root of each repository unchanged; a change starts here.

| File | Purpose |
| --- | --- |
| [`.clang-format`](templates/.clang-format) | C++ formatting: Qt's own file |
| [`.clang-tidy`](templates/.clang-tidy) | Static checks for bugs and slow code |
| [`.editorconfig`](templates/.editorconfig) | Indentation, line endings, final newline |

## C++

### Formatting

- **`clang-format` decides**, with Qt's configuration: 4 spaces, at most 100
  columns, a function's or class's brace on its own line, other braces on the
  same line, `T *p` and `const T &r`.
- **Use one version.** Formatting changes slightly between clang-format
  releases, so CI and developers use the same one. It is pinned in the CI
  snippet below; install the same locally with
  `pipx install clang-format==<version>`.
- **Tables stay aligned by hand.** Demo data and lookup tables read better as
  columns; wrap them in `// clang-format off` and `// clang-format on`, and
  nothing else.

### Naming

- Classes, structs, enums and enum values: `UpperCamelCase`
  (`ClockController`, `LogSeverity::Warning`).
- Functions, variables and Q_PROPERTY names: `lowerCamelCase`; members
  `m_name`. File-local helpers go in an anonymous namespace.
- Boolean getters read as a question (`isRunning()`, `hasError()`); setters
  are `setName()`; the change signal is `nameChanged()`.
- Namespaces: lower case, by project and component (`freesbee::logs`).
- Files: lower case with underscores, one main class each
  (`clock_controller.h`/`.cpp`).

### Language

- **C++20**, as [Architecture & Build](architecture.md) sets it, with the
  compiler in FreeBSD's base system (Clang 19 and its libc++ on 15.x) as the
  limit. Use what makes code shorter and safer:
  - defaulted comparisons (`bool operator==(const T &) const = default;`,
    `<=>` where an order is needed) instead of hand-written ones;
  - designated initializers for structs and tables
    (`{.id = 1, .readable = true}`);
  - `std::span` for a view of contiguous data, `starts_with()`/`ends_with()`
    on string views, `contains()` on maps and sets;
  - concepts instead of `enable_if`, `using enum` in long `switch`es,
    `<bit>` (`std::popcount`, `std::bit_cast`).
- **Not used:**
  - modules: CMake, moc and Qt's tooling do not handle them reliably yet;
  - coroutines: Qt's signals, `QFuture` and `QtConcurrent` already cover
    asynchronous work, and mixing the two models is harder to read;
  - `std::chrono` time zones (`get_tzdb`) and `std::jthread`, missing from
    FreeBSD's libc++: use `QTimeZone` and `QThread`;
  - `std::format` for text a person reads: it bypasses translation, so use
    `tr()` with `QString::arg()`; it is fine for logs and debug output;
  - `std::ranges` pipelines where a plain loop is as short: they compile
    slowly and are harder to debug.
- **Ownership is always clear.** A `QObject` has a parent or is owned by a
  `std::unique_ptr`; anything else is a value or a `std::unique_ptr`. A raw
  `new` without an owner is a leak waiting to happen.
- `explicit` on constructors that take one argument, `override` on every
  override, `= default` and `= delete` instead of empty bodies or private
  declarations.
- `QStringLiteral("…")` for fixed strings, `QLatin1Char` and `QLatin1String`
  where an API takes them; `tr("…")` for anything a person reads (see
  [Translations & Help](i18n-and-help.md)).
- `connect()` with member function pointers, never `SIGNAL()`/`SLOT()`; a
  lambda always gets a context object (`connect(src, &Src::done, this, […])`)
  so it dies with its receiver.
- `nullptr` instead of `0` or `NULL`; `auto` where the type is obvious from
  the right-hand side (`auto *button = new QPushButton(this)`).

### Comments

- Say **why**, not what the next line does. A comment that only repeats the
  code is removed.
- Full sentences in English, starting with a capital and ending with a full
  stop.
- A public class or function in a library (`FreesbeeUI`, a parser) gets a
  comment on what it promises: inputs, outputs, ownership, threads.

## QML

QML follows the
[QML Coding Conventions](https://doc.qt.io/qt-6/qml-codingconventions.html)
and has **zero `qmllint` warnings** ([Testing & CI](testing-and-ci.md)).
`qmlformat` is not used: it expands one-line objects such as
`Item { Layout.fillWidth: true }` and regroups every `anchors.*`, which makes
Freesbee's QML longer without making it clearer.

- **Order inside an object:** `id`, then `required property` and other
  property declarations, signals, JavaScript functions, then property
  assignments, attached properties and states, and child objects last.
- **One-line objects** are fine when they set one or two properties.
- **4 spaces and no semicolons**, in property assignments and in JavaScript
  alike; JavaScript blocks keep their braces on the same line.
- **Delegates use `required property`** for their model data (`index`,
  `modelData`, roles), never the implicit context names.
- **`id` names describe the role** (`saveButton`, `entryList`); when the root
  object of a file needs an id, it is `root`.
- **Logic goes to C++.** QML binds, lays out and animates; parsing,
  validation, files, processes and anything worth a unit test live in the C++
  core ([Architecture & Build](architecture.md)).

## Commit messages

```
type(scope): what is different now, as a sentence about the result

Optional body: why the change was needed and anything a reviewer should
know, wrapped at 72 columns.
```

- **Types:** `feat` (new behaviour), `fix` (a bug), `docs`, `build` (CMake,
  ports, packaging), `ci`, `test`, `refactor` (no change in behaviour),
  `style` (formatting only, such as running clang-format), `chore`.
- **Scope** is the part of the repository (`shell`, `settings`, `session`,
  `labwc`); leave it out in a small app repository.
- **The summary describes the result**, not the action: "the player on
  Discover is Media", not "change the player name".
- English, no full stop at the end of the summary.
- No `Co-authored-by` or "generated with" lines for tools; the author of the
  commit is the person who answers for it.

## Adopting the style in a repository

1. Copy the files from [`templates/`](templates/) to the repository root.
2. Format everything once, in one commit of its own:

   ```sh
   git ls-files '*.cpp' '*.h' | xargs clang-format -i
   git commit -am "style: formatted with Freesbee's clang-format"
   ```

3. Add that commit to `.git-blame-ignore-revs`, so `git blame` and GitHub skip
   it:

   ```sh
   git rev-parse HEAD >> .git-blame-ignore-revs
   git config blame.ignoreRevsFile .git-blame-ignore-revs
   ```

4. Add the checks below to CI, then fix what `clang-tidy` reports.

## Checking in CI

The checks run in a Linux job of their own, next to the FreeBSD one. The
format check looks only at the lines a push or pull request changes, so old
code never blocks new work. `clang-tidy` needs a configured build: it reads
the compile database (`-DCMAKE_EXPORT_COMPILE_COMMANDS=ON`), and the build
makes the headers moc generates.

```yaml
style:
  name: Code style
  runs-on: ubuntu-latest
  timeout-minutes: 30

  steps:
    - uses: actions/checkout@v4

    - name: Tools
      run: pipx install clang-format==23.1.8 && pipx install clang-tidy==23.1.8

    - name: Format
      run: |
        base=${{ github.event.pull_request.base.sha || github.event.before }}
        case "$base" in
          ""|0000000000000000000000000000000000000000) echo "No base commit to compare with"; exit 0 ;;
        esac
        git fetch --depth=1 origin "$base"
        git clang-format --diff "$base" -- '*.cpp' '*.h'

    - name: Qt
      uses: jurplel/install-qt-action@v4
      with:
        version: "6.11.3"
        cache: true

    - name: Build
      run: |
        sudo apt-get update -q && sudo apt-get install -y -q ninja-build libgl1-mesa-dev libxkbcommon-dev
        cmake -B build -G Ninja -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
        cmake --build build

    - name: Static checks
      run: |
        git ls-files 'src/*.cpp' 'tests/*.cpp' \
          | xargs clang-tidy -p build --quiet --warnings-as-errors='*'
```

- **`pipx`, not `pip`**: the runner's system Python can refuse a plain
  `pip install` (an externally managed environment, PEP 668); `pipx` gives
  each tool its own environment and puts it on the `PATH`.
- **No base commit** on a manual run (`workflow_dispatch`) or on a branch's
  first push: there are no changed lines to check, so the step passes.
- **Qt from install-qt-action**: Ubuntu's own Qt is older than the 6.5 the
  apps need. Use the version FreeBSD's ports ship (`pkg query %v qt6-base`).
- `git clang-format --diff` exits 1 when a line needs formatting, which fails
  the job; its output is the change to make.

[clazy](https://invent.kde.org/sdk/clazy), the Qt-aware analyzer, catches
mistakes that clang-tidy cannot see: containers detached by accident,
`connect()` to something that is not a signal, lambdas without a context
object. Use levels 0 and 1 (`CLAZY_CHECKS=level0,level1`) once a repository
passes clang-tidy.
