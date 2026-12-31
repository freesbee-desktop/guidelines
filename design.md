# Design & Interface (HIG)

Freesbee aims to look calm, clear, and consistent. Apps should feel designed
for a desktop — keyboard and mouse first — without visual clutter or
unnecessary chrome.

## Colors

Never hardcode theme colors in QML when a `Theme` token exists. All components
read from `Theme` (applied by `FreesbeeWindow` via `FreesbeeTheme.apply()`).

### Brand colors (`FreesbeeTheme.*`)

| Token | Hex | Use |
|---|---|---|
| `FreesbeeTheme.navy` | `#14283D` | Primary accent in light mode, dark icon layers |
| App tile navy | `#1B3552` | Official app icon tile background; the shell shows it as `#24456B` in dark mode (`FreesbeeTheme.plate`) |
| `FreesbeeTheme.honey` | `#F5B700` | Primary accent in dark mode, highlights, cursors, active indicators |
| `FreesbeeTheme.coral` | `#E5533D` | Brand accent / destructive emphasis |
| `FreesbeeTheme.offWhite` | `#F5F5F2` | Light-mode background and dark-mode ink |

### Surface and text tokens (`Theme.*`)

| Token | Light mode | Dark mode | Role |
|---|---|---|---|
| `Theme.background` | `#F5F5F2` | `#0E1A27` | Window background |
| `Theme.panel` | `#F4F5F7` | `#141A22` | Sidebars, tab bars, panels |
| `Theme.surface` | `#FFFFFF` | `#1A2433` | Cards, inputs, dialogs |
| `Theme.surfaceVariant` | `#F1F2F4` | `#223044` | Subtle fills, hover chips, code boxes |
| `Theme.border` | `#E4E6EA` | `#2A323D` | Hairline dividers and card borders |
| `Theme.textPrimary` | `#1F2933` | `#EEF1F4` | Primary text |
| `Theme.textSecondary` | `#4A5462` | `#AEB7C2` | Secondary labels and metadata |
| `Theme.textDisabled` | `#9AA3AE` | `#6B7480` | Hints and disabled controls |
| `Theme.primary` | `#14283D` | `#F5B700` | Primary action (swaps automatically with `Theme.dark`) |
| `Theme.textOnPrimary` | `#FFFFFF` | `#14283D` | Text on primary filled buttons |

Light mode is Freesbee's default. Every app must look clean and legible in both
light and dark modes, and react immediately when `Theme.dark` changes at
runtime.

## Typography and icons

Mahina bundles three fonts registered by `Freesbee::prepareEngine()`:

- **UI text:** `Theme.fontFamily` (`Inter Variable`)
- **Code, URLs, secrets, terminal:** `Theme.fontFamilyMono` (`JetBrains Mono`)
- **UI glyphs:** `Icon { name: Icons.<glyph> }` (Phosphor Icons)

Never use emoji as UI icons — FreeBSD installs may not have a color emoji font
and will render empty boxes. Use Phosphor glyphs from `Icons.*`.

Glyphs come in six sizes, one job each. Give `Icon { size }` a token, never a
number; CI rejects any other size.

| Token | Size | Job |
|---|---|---|
| `FreesbeeTheme.iconXs` | 12 | Badges, breadcrumb separators |
| `FreesbeeTheme.iconSm` | 16 | Menus, lists, sidebars, the bar's status |
| `FreesbeeTheme.iconMd` | 20 | Buttons, title bar buttons |
| `FreesbeeTheme.iconLg` | 24 | Toolbars, empty states |
| `FreesbeeTheme.iconXl` | 32 | Dialogs, headers |
| `FreesbeeTheme.iconHero` | 40 | An empty page's one big glyph |

The weight is Phosphor Regular everywhere, the window's title bar included.

## App icons

Official Freesbee apps share one icon grammar so the app grid and taskbar look
cohesive. Draw on the 64-unit grid below, then check the icon with
[`icon-lint.py`](templates/icon-lint.py).

- **Format:** SVG, `viewBox="0 0 64 64"`, flat shapes: no gradients, filters
  or embedded images.
- **Plate:** the first shape is the full plate,
  `<rect width="64" height="64" rx="16" fill="#1B3552"/>` (25% corner
  radius), edge to edge. In dark mode the shell draws the plate a step
  lighter (`#24456B`, `FreesbeeTheme.plate`) and adds a rim; draw neither,
  and draw the plate with exactly `#1B3552`, which is what it replaces.
- **Palette:** five colours and no others.

  | Hex | Name | Use |
  |---|---|---|
  | `#1B3552` | Plate | The plate |
  | `#14283D` | Inset | Recessed inner surfaces: a screen, a well |
  | `#FFFFFF` | White | The glyph's outlines and shapes |
  | `#EEF1F4` | Paper | Sheets and pages, a step softer than white |
  | `#F5B700` | Honey | The focal accent |

- **One accent:** each icon has a single honey element, the part that says
  what the app is about (the calculator's display, the folder's tab, the
  terminal's cursor), and it is at most a third of the glyph. With the same
  plate and white shapes on every app, that accent is what keeps the set
  cohesive and each icon recognizable.
- **Keylines:** the glyph fills the keyline that matches its shape, centred
  on the plate:

  | Shape | Keyline |
  |---|---|
  | Square | 40 × 40 |
  | Circle | 44 × 44 |
  | Landscape | 44 × 36 |
  | Portrait | 36 × 44 |

  A wide glyph drawn in the square keyline looks small next to the others; a
  glyph past its keyline crowds the plate's corners.
- **Strokes:** 3 for outlines, 2 for inner detail, with round joins and
  corners of 2. Nothing thinner: it disappears at 24 px.
- **Ink:** the glyph covers 15–30% of the plate. Less reads as an empty tile,
  more as a solid block. A big filled shape (a page, a screen) gives some
  back with an inset or a cut-out.
- **Clarity:** legible at both 192 px and 24–32 px, on light (`#F5F5F2`) and
  dark (`#0E1A27`) backgrounds.
- **Symbolic icon (optional, for tray/panel use):** `viewBox="0 0 24 24"`,
  monochrome using `currentColor`.
- **Location:** `assets/icons/freesbee-<app>.svg` (installed to
  `share/icons/hicolor/scalable/apps/`). The `freesbee-` name is what tells
  the shell the icon has its own plate; any other app's icon is set on a
  neutral one.

### Checking icons

Copy [`templates/icon-lint.py`](templates/icon-lint.py) unchanged to
`tools/icon-lint.py` and run it in CI, after the build:

```sh
python3 tools/icon-lint.py --strict assets/icons
```

- **`--strict`**, as every repo runs it, fails on any broken rule.
- **Without it**, only the viewBox, the plate, the palette and gradients
  fail; the drawing rules (strokes, keylines, ink and honey) are warnings.
  That is for an icon still being drawn.
- The drawing rules are measured on a 256 px render, so the job needs
  `rsvg-convert` (`pkg install librsvg2-rust`; `librsvg2-bin` on Ubuntu) or
  ImageMagick. Without either they are skipped, with a note.

## Sounds

Freesbee's sounds are the **Nectar** sound theme, installed to
`share/sounds/nectar` over the freedesktop theme. A desktop that makes few
sounds is heard when it matters, so sound is for what happens out of sight or
needs attention, not for what the person just did.

**When an app makes a sound:**

- **Yes:** a message arrived, a long task finished while the window was in the
  background, an action was refused (the bell).
- **No:** a click, a menu, opening or closing a window, switching a tab, an
  ordinary success the person is looking at, any hover.
- **Never information only by sound:** everything that sounds is also shown,
  because some people work with the sound off, or can't hear it.

**Ask by name, not by file.** An app asks for a sound from the theme by its
freedesktop name, and ships no sound files for system events.

| Name | For |
|---|---|
| `message-new-instant` | A message or a notification arrived |
| `dialog-warning` | Something needs attention now |
| `dialog-error` | Something failed |
| `bell` | An action was refused (`bell-terminal` and `bell-window-system` find it) |
| `complete` | A long task finished (`complete-download`, `complete-copy` find it) |
| `trash-empty` | The Trash was emptied |
| `screen-capture` | A screenshot was taken |

A name falls back by dropping its last part, so `complete-download` plays
`complete` until the theme has one of its own. Use the most specific name
that is true. The volume, the low battery, devices and the charger, locking,
login and logout are the shell's to play, not an app's.

An app brings its own sounds only when they are its content: a game, a music
player, a call's ringtone.

**Notifications.** A notification plays `message-new-instant`, and
`dialog-warning` when it is critical.

- To play another sound, set the `sound-name` hint to a name from the theme.
- For a silent notification, set `suppress-sound`.
- `sound-file` is ignored: a notification can't make the shell read a file it
  names.

**Who plays sounds today.** The shell plays notifications, the volume, the
charger, USB devices plugged in and taken out, and the low battery, following
the sound effects switch and Do Not Disturb, which silences everything but the
low battery. GTK apps use Nectar through libcanberra (`freesbee-gtk-settings`
selects it). A Freesbee app plays a sound with
`Freesbee::playSound("screen-capture")` (`freesbee/sound.h`), which asks the
shell over D-Bus (`org.freesbee.Shell.Sounds.Play`); the shell's own sounds
are refused. An event that also posts a notification plays its sound through
the notification (`sound-name`), not besides it: it sounds once, and any
notification server plays at least its own sound.

**Changing Nectar or adding a sound.** Every sound is synthesised by
[`tools/sound-theme.py`](https://github.com/freesbee-desktop/freesbee/blob/main/tools/sound-theme.py)
from Python's standard library. Never add a recording, or a sound taken or
imitated from another system. Edit the generator, run it, listen, and commit
it together with the `.oga` files it writes. The rules keep the set one family:

- **Notes:** F major pentatonic (F G A C D), nothing below C4, which laptop
  speakers don't play. The generator refuses both.
- **Materials:** wood for everyday sounds, glass for what asks for attention.
- **Direction:** up for something arriving or going well, down for a warning
  or for something leaving.
- **Length:** frequent sounds are heard for 0.4 s at most, attention sounds
  for about 0.8 s; every file fades fully to silence.
- **Loudness:** matched on the loudest 100 ms, not on the peak. Everyday
  sounds at −19 dB, attention sounds 2 dB above, no peak above −8 dBFS. The
  generator prints these for each sound.
- **Hearing it:** `python3 tools/sound-theme.py --listen <dir>` writes WAVs
  and the whole sequence. Listen at a low volume, on headphones and on a
  laptop speaker, and next to the sounds around it.

## Window and layout patterns

- **Base window:** always use `FreesbeeWindow` as the root window. Set `width`,
  `height`, `minimumWidth`, `minimumHeight`, `title`, `appName`, `menus`, and
  `helpPage`.
- **Keep toolbars minimal:** include only actions the user genuinely needs.
  Prefer keyboard shortcuts and clean defaults over rows of secondary buttons.
- **Master–detail apps** (such as Settings and Weather): left sidebar in
  `Theme.panel` (~220–240 px wide) with a 1 px `Theme.border` divider on the
  right, search field at top, and content in `Theme.background` with
  `Theme.surface` cards on the right.
- **Tabbed apps** (such as Terminal): hide the tab bar when only one tab is
  open; show it automatically from the second tab onward, with a `+` button and
  a 2 px `FreesbeeTheme.honey` accent bar on the active tab.
- **Dialogs:** use Mahina's `Dialog` (re-exported by `Freesbee.UI`). Because
  `Dialog`'s internal body is a `Column`, set `width: parent.width` on the root
  layout inside the dialog (not `Layout.fillWidth: true`), and put action
  buttons in `footer: Row { spacing: Theme.sp2; ... }`.
- **About dialog:** every app should provide an `AboutDialog` (accessible from
  **Help → About \<App\>** and, when useful, a discreet info button) showing:
  the 64×64 app icon, app name, `v<version>` badge, one-line description,
  copyright, license (`BSD-2-Clause`), main technologies/data credits (with
  the licence of any GPL library the binary links, see
  [Licensing](architecture.md#licensing)), a
  **GitHub** link button, and **Close**.

## Writing style

- Keep UI labels short and plain. Use sentence case for descriptions and
  messages, title case for menu items and button labels.
- State clearly what an action does. Avoid marketing language, exclamation
  marks, or cute error messages.
- Document READMEs and changelogs in direct prose — no centered HTML banners,
  no emoji headers, and no buzzword feature lists.
