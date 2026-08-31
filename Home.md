Welcome. This wiki is for developers who want to create menus for their Elder Scrolls Online add-ons on console.

## What LCM is

**LibConsoleMenu (LCM)** is a library for building gamepad option menus for add-ons on console. You describe your options in a LibAddonMenu-style table; LCM turns them into a native-style menu with nested pages.

In practice:
- **Console-only** (`IsConsoleUI()`); it does not provide a keyboard/PC gamepad UI.
- **Library-based** (`## IsLibrary: true`); add-ons depend on it via `## ConsoleDependsOn: LibConsoleMenu`.
- **Native-style menus** with nested submenus, sections, toggles, sliders, dropdowns, checklists, and more.

## Requirements

- Elder Scrolls Online on console (Xbox / PlayStation)
- Your add-on’s `.addon` declares a console dependency on LibConsoleMenu

## Start here

Read these in order if you are new:

1. [**Getting Started**](Getting-Started): build your first menu from start to finish
2. [**Menu**](Menu): configure your menu and how it appears to players
3. [**Options**](Options): add controls and configure their behavior
4. [**Alignment**](Alignment): control how menu content is positioned
5. [**Sections & Tooltips**](Sections-and-Tooltips): add structure and helpful information to your menu
6. [**Header**](Header): customize the header above the options list
7. [**Behaviour**](Behaviour): control defaults, refreshing, and when options are available
8. [**FAQ**](FAQ): answers to common questions

## Demo

**LCM Demo** (`LCMDemo`) exercises every control type and alignment mode. Use it as a living reference alongside this wiki.

## PC support

LCM is for **console**. Preferring gamepad UI on PC is not the same check, and that path is **not** supported.

A PC gamepad build could be feasible later for authors who already share a LAM-style options table, but it is not planned yet. Mode switching, menu injection, and packaging add real complexity, and existing PC menu libraries already cover keyboard and PC gamepad well.
