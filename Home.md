# LibConsoleMenu Wiki

Welcome. This wiki is for **addon authors** who want console settings menus in Elder Scrolls Online.

LibConsoleMenu (LCM) builds gamepad-friendly option panels and injects them under the console **Add-ons** menu. Players open your panel from there; you register controls with a LibAddonMenu-style options table.

## What LCM is

- Console-only (`IsConsoleUI()`). It does not provide a keyboard/PC settings UI.
- A library (`## IsLibrary: true`) your addon depends on via `## ConsoleDependsOn: LibConsoleMenu`.
- Nested submenus, native-style headers, toggles, sliders, dropdowns, checklists, and more.

## Requirements

- ESO console / gamepad UI
- Your addon’s `.addon` (or TOC) declares a console dependency on LibConsoleMenu
- Registration only runs when `IsConsoleUI()` is true

## Start here

1. **[Getting Started](Getting-Started)**: minimal panel + options
2. **[Panel Options](Panel-Options)**: `RegisterAddonPanel` fields
3. **[Controls](Controls)**: control types and fields
4. **[Alignment](Alignment)**: `align` / `indent`
5. **[Submenus](Submenus)**: nesting, chips, icons
6. **[Headers & Tooltips](Headers-and-Tooltips)**: section titles and help text
7. **[Defaults / Refresh / Disabled](Defaults-Refresh-Disabled)**: defaults, live refresh, locking rows
8. **[FAQ](FAQ)**: common questions

## Demo

**LCM Demo** (`LCMDemo`) exercises every control type and alignment mode. Use it as a living reference alongside this wiki.

## What about PC?

LCM is for **console** (`IsConsoleUI()`). PC gamepad preferred mode is a different gate and is **not** supported.

Supporting PC gamepad later might be technically possible with little extra work for authors who already share a LAM-style options table, but it is **not** on the roadmap. Mode switching, menu injection, and packaging add real complexity, and existing PC settings libraries already cover that case well.
