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
| App tile navy | `#1B3552` | Official app icon tile background (separates cleanly on `#0E1A27`) |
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

## App icons

Official Freesbee apps share one icon grammar so the app grid and taskbar look
cohesive:

- **Format:** SVG, `viewBox="0 0 64 64"`.
- **Shape:** rounded square tile `<rect width="64" height="64" rx="16" .../>`
  (25% corner radius).
- **Palette:** `#1B3552` tile background, `#14283D` for subtle recessed inner
  surfaces when needed, `#FFFFFF` for primary geometric strokes/shapes, and
  `#F5B700` (honey) for the focal accent.
- **One accent:** each icon has a single honey element, the part that says
  what the app is about (the calculator's display, the folder's tab, the
  terminal's cursor). With the same tile and white shapes on every app, that
  accent is what keeps the set cohesive and each icon recognizable.
- **Clarity:** simple geometric shapes with 3–5 px strokes that remain legible
  at both 192 px and 24–32 px on light (`#F5F5F2`) and dark (`#0E1A27`)
  backgrounds.
- **Symbolic icon (optional, for tray/panel use):** `viewBox="0 0 24 24"`,
  monochrome using `currentColor`.
- **Location:** `assets/icons/freesbee-<app>.svg` (installed to
  `share/icons/hicolor/scalable/apps/`).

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
