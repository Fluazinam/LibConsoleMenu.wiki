# FAQ

## Does LCM work on PC or keyboard UI?

No. LibConsoleMenu is a **console-only** library. PC keyboard and gamepad UI are not supported.

## Is LCM a drop-in replacement for LibAddonMenu (LAM)?

Not fully.

LCM uses a **LAM-inspired options table**, with familiar fields such as `type`, `getFunc`, `setFunc`, and `default`. However, the console UI, available controls, and some behaviours differ from LAM.

In particular:

- Console controls and presentation are different.
- Some LAM control types and behaviours are not available or work differently.
- LCM does not provide a static description / label control.

Existing LAM options tables need to be adapted rather than used unchanged.

## Where do players find my menu?

LCM adds an **Add-ons** entry to the console gamepad main menu. Your menu appears under that entry using its `title`.

The root page shows the menu `title` and `version` in its header.

## Where can I find a full example?

**LCM Demo** (`LCMDemo` in this repository) provides a complete working menu covering the available control types, nested submenus, and alignment modes.

## Why doesn't LCM get the version automatically?

ESO exposes `AddOnVersion` through the AddOnManager API, but this is an integer used for addon dependency and load ordering. It is not the human-readable `## Version` value from your manifest.

Pass the version you want displayed as `menuData.version`:

```lua
LCM:CreateAddonMenu(MyAddon.name, {
	title = MyAddon.title,
	version = MyAddon.version,
})
```

Authors commonly keep `MyAddon.version` in sync with the manifest `## Version`.

## Can I use left-aligned controls?

Not every control supports left alignment. Support depends on the control type.

See the [Alignment](Alignment) support matrix for the complete list of supported alignment modes.

Unsupported alignment values automatically fall back to `"center"`.

## Why doesn't LCM have a description control?

Native gamepad Options does not use static instructional paragraphs as list entries. A non-interactive row that looks like a button can also create confusing focus behaviour.

For additional information, use [Headers & Tooltips](Headers-and-Tooltips).

## Next

That is the end of the guided path. Return to [Home](Home), or open **LCM Demo** for a complete working example.