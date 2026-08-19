# LibConsoleMenu Wiki

Welcome. This wiki is for **addon authors** who want console option menus in Elder Scrolls Online.

## What LCM is

**LibConsoleMenu (LCM)** is a library for building gamepad option menus for addons on console. You describe your options in a LibAddonMenu-style table; LCM turns them into a native-style menu with nested pages.

In practice:
- **Console-only** (`IsConsoleUI()`); it does not provide a keyboard/PC gamepad UI.
- **Library-based** (`## IsLibrary: true`); addons depend on it via `## ConsoleDependsOn: LibConsoleMenu`.
- **Native-style menus** with nested submenus, headers, toggles, sliders, dropdowns, checklists, and more.

## Requirements

- Elder Scrolls Online on console (Xbox / PlayStation)
- Your addon’s `.addon` declares a console dependency on LibConsoleMenu

## Start here

Read these in order if you are new:

1. [**Getting Started**](Getting-Started): build your first menu from start to finish
2. [**Menu**](Menu): configure your menu and how it appears to players
3. [**Options**](Options): add controls and configure their behavior
4. [**Alignment**](Alignment): control how menu content is positioned
5. [**Headers & Tooltips**](Headers-and-Tooltips): add structure and helpful information to your menu
6. [**Behaviour**](Behaviour): control defaults, refreshing, and when options are available
7. [**FAQ**](FAQ): answers to common questions

## Demo

**LCM Demo** (`LCMDemo`) exercises every control type and alignment mode. Use it as a living reference alongside this wiki.

## What about PC?

LCM is for **console**. Preferring gamepad UI on PC is not the same check, and that path is **not** supported.

A PC gamepad build could be feasible later for authors who already share a LAM-style options table, but it is not planned yet. Mode switching, menu injection, and packaging add real complexity, and existing PC menu libraries already cover keyboard and PC gamepad well.

---

Source of truth while offline: this `Wiki/` folder.
