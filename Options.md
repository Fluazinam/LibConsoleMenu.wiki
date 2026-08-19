# Options

Options are added with `menu:AddOptions(optionsTable)` after creating the menu. You can call `AddOptions` again later to append more rows.

Each entry in the options table must have a `type` string. Nested children of `submenu` and `section` use the `options` field.

The sections below describe the fields supported by each control type. Fields marked with `*` are required.

Controls that support `align` can use the alignment modes described in [Alignment](Alignment).

For full working examples of every control, see **LCM Demo**.

---

## `toggle`

Boolean option with configurable labels for its true and false states.

| Field | Type | Description | Example |
|---|---|---|---|
| `name`* | string | Label text | `"Enable Features"` |
| `tooltip` | string | Tooltip while the row is focused | `"Master switch."` |
| `getFunc`* | function | Read the current boolean | `function() return sv.enabled end` |
| `setFunc`* | function | Write the new boolean | `function(value) sv.enabled = value end` |
| `default` | boolean | Default boolean value | `true` |
| `preset` | table value | Built-in On/Off label pair from `LibConsoleMenu.TogglePresets` | `LibConsoleMenu.TogglePresets.YES_NO` |
| `values` | table | Custom On/Off labels; overrides `preset` | `{ on = "Dawn", off = "Dusk" }` |
| `disabled` | boolean / function | Whether the option is disabled | `true` or `function() return … end` |

Presets:

| Preset | On | Off |
|---|---|---|
| `YES_NO` | Yes | No |
| `ENABLED_DISABLED` | Enabled | Disabled |
| `SHOW_HIDE` | Show | Hide |
| `CHARACTER_ACCOUNT` | Character | Account |

Example:

```lua
{
	type = "toggle",
	name = "Enable Features",
	tooltip = "Master switch.",
	getFunc = function() return sv.enabled end,
	setFunc = function(value) sv.enabled = value end,
	default = true,
	preset = LibConsoleMenu.TogglePresets.YES_NO,
	disabled = function() return sv.locked end
}
```

---

## `slider`

Numeric range.

| Field | Type | Description | Example |
|---|---|---|---|
| `name`* | string | Label text | `"Opacity"` |
| `tooltip` | string | Tooltip while the row is focused | `"HUD fade amount."` |
| `getFunc`* | function | Read the current number | `function() return sv.opacity end` |
| `setFunc`* | function | Write the new number | `function(value) sv.opacity = value end` |
| `default` | number | Default number | `80` |
| `min`* | number | Lower bound | `0` |
| `max`* | number | Upper bound | `100` |
| `step` | number | Small step | `1` |
| `bigStep` | number | Large step; inferred if omitted | `10` |
| `decimals` | number | Convenience format using `"%.Nf"` | `1` |
| `format` | string | Optional printf-style format string | `"%.2f"` |
| `unit` | string | Suffix label | `"%"` or `" seconds"` |
| `disabled` | boolean / function | Whether the option is disabled | `true` or `function() return … end` |

Example:

```lua
{
	type = "slider",
	name = "Update Frequency",
	tooltip = "Seconds between updates. L1 / R1 jump in larger steps.",
	getFunc = function() return sv.updateFrequency end,
	setFunc = function(value) sv.updateFrequency = value end,
	default = 5,
	min = 1,
	max = 60,
	step = 1,
	bigStep = 10,
	format = "%.0f",
	unit = " seconds",
	disabled = function() return not sv.enabled end
}
```

---

## `editbox`

Text input field. The `name` label is optional; omit it or set it to `""` to create a box-only row.

| Field | Type | Description | Example |
|---|---|---|---|
| `name` | string | Label text; omit or use `""` to hide the label | `"Player Tag"` |
| `tooltip` | string | Tooltip while the row is focused | `"Short label used in status."` |
| `getFunc`* | function | Read the current string | `function() return sv.name end` |
| `setFunc`* | function | Write the new string | `function(value) sv.name = value end` |
| `default` | string | Default saved value | `"Hero"` |
| `maxInputCharacters` | number | Maximum input length | `32` |
| `textType` | number | Character filter (`TextType` constant) | `TEXT_TYPE_NUMERIC_UNSIGNED_INT` |
| `placeholderText` | string | Empty-state hint; not the saved `default` value | `"Tag..."` |
| `multiLine` | boolean | Uses a taller multiline template; Enter inserts a newline | `true` |
| `isPassword` | boolean | Masks the input | `true` |
| `align` | string | Horizontal placement of the name label | `"center"`, `"leftIndent"`, or `"leftFlush"` |
| `disabled` | boolean / function | Whether the option is disabled | `true` or `function() return … end` |

`textType` is passed to the game's `SetTextType` on the edit control. Allowed values:

| Constant | Description |
|---|---|
| `TEXT_TYPE_ALL` | Any characters (LCM default) |
| `TEXT_TYPE_ALPHABETIC` | Letters only |
| `TEXT_TYPE_ALPHABETIC_NO_FULLWIDTH_LATIN` | Letters, excluding fullwidth Latin |
| `TEXT_TYPE_NUMERIC` | Numeric input; exact sign and decimal behavior may depend on the client |
| `TEXT_TYPE_NUMERIC_UNSIGNED_INT` | Non-negative integers only |

The value box remains **full content width**. Left alignment moves the name label; the box is offset so the row does not widen.

Example:

```lua
{
	type = "editbox",
	name = "Notes",
	tooltip = "Free-form notes. Enter inserts a newline.",
	getFunc = function() return sv.notes end,
	setFunc = function(value) sv.notes = value end,
	default = "",
	maxInputCharacters = 200,
	textType = TEXT_TYPE_ALL,
	placeholderText = "Write a short note...",
	multiLine = true,
	align = "leftIndent",
	disabled = function() return not sv.enabled end
}
```

Password masking:

```lua
{
	type = "editbox",
	name = "Secret",
	getFunc = function() return sv.secret end,
	setFunc = function(value) sv.secret = value end,
	maxInputCharacters = 32,
	isPassword = true
}
```

Nameless editbox:

```lua
{
	type = "header",
	name = "Invite Code"
},
{
	type = "editbox",
	getFunc = function() return sv.inviteCode end,
	setFunc = function(value) sv.inviteCode = value end,
	maxInputCharacters = 6,
	textType = TEXT_TYPE_NUMERIC_UNSIGNED_INT,
	placeholderText = "Enter code"
}
```

---

## Choices

`selector`, `dropdown`, and `checklist` share the same `choices` format.

* **Strings**: the label and stored value are the same (`"Dark"` → `"Dark"`).
* **Tables**: `{ name = "Dark", value = "dark", tooltip? }`.

When the display name differs from the stored value, set `value` explicitly.

`getFunc` and `setFunc` use the stored **value**, not the display name.

---

## `selector`

Horizontal choice list for gamepad.

| Field | Type | Description | Example |
|---|---|---|---|
| `name`* | string | Label text | `"Theme"` |
| `tooltip` | string | Tooltip while the row is focused | `"Cycle with left / right."` |
| `choices`* | table | String list or `{ name, value?, tooltip? }` tables | `{ "Light", "Dark" }` |
| `getFunc`* | function | Read the current choice value | `function() return sv.profile end` |
| `setFunc`* | function | Write the new choice value | `function(value) sv.profile = value end` |
| `default` | string / number | Default stored choice value | `"balanced"` |
| `disabled` | boolean / function | Whether the option is disabled | `true` or `function() return … end` |

Example:

```lua
{
	type = "selector",
	name = "Profile",
	tooltip = "Cycle with left / right. Labels can differ from the stored value.",
	choices = {
		{ name = "Performance", value = "performance" },
		{ name = "Balanced", value = "balanced" },
		{ name = "Quality", value = "quality" }
	},
	getFunc = function() return sv.profile end,
	setFunc = function(value) sv.profile = value end,
	default = "balanced",
	disabled = function() return not sv.enabled end
}
```

---

## `dropdown`

Single-select ComboBox popup.

| Field | Type | Description | Example |
|---|---|---|---|
| `name`* | string | Label text | `"Font Size"` |
| `tooltip` | string | Tooltip while the row is focused | `"Open with A."` |
| `choices`* | table | String list or `{ name, value?, tooltip? }` tables | See sample |
| `getFunc`* | function | Read the current choice value | `function() return sv.difficultyMode end` |
| `setFunc`* | function | Write the new choice value | `function(value) sv.difficultyMode = value end` |
| `default` | string / number | Default stored choice value | `"seasoned"` |
| `align` | string | Horizontal placement of the name label | `"center"`, `"leftIndent"`, or `"leftFlush"` |
| `disabled` | boolean / function | Whether the option is disabled | `true` or `function() return … end` |

Per-choice `tooltip` is supported when choices are tables.

Example:

```lua
{
	type = "dropdown",
	name = "Challenge Style",
	tooltip = "Open with A. Some options show their own tips when highlighted.",
	choices = {
		{ name = "Adventurer", value = "adventurer", tooltip = "Gentler overland experience." },
		{ name = "Seasoned", value = "seasoned", tooltip = "Standard challenge." },
		{ name = "Master", value = "master", tooltip = "Highest challenge." }
	},
	getFunc = function() return sv.difficultyMode end,
	setFunc = function(value) sv.difficultyMode = value end,
	default = "seasoned",
	align = "leftIndent",
	disabled = function() return not sv.enabled end
}
```

---

## `checklist`

Multi-select ComboBox.

| Field | Type | Description | Example |
|---|---|---|---|
| `name`* | string | Label text | `"Roles"` |
| `tooltip` | string | Tooltip while the row is focused | `"Pick up to three tags."` |
| `choices`* | table | String list or `{ name, value?, tooltip? }` tables | See sample |
| `getFunc`* | function | Read the current table of selected values | `function() return sv.tags end` |
| `setFunc`* | function | Write the table of selected values | `function(values) sv.tags = values end` |
| `default` | table | Default selected values | `{ "ui" }` |
| `maxSelections` | number | Maximum number of selections | `3` |
| `noSelectionText` | string | Label when nothing is selected | `"No Tags"` |
| `selectionTextFormat` | string | Closed-row summary format | `"<<1[$d Tag/$d Tags]>>"` |
| `align` | string | Horizontal placement of the name label | `"center"`, `"leftIndent"`, or `"leftFlush"` |
| `disabled` | boolean / function | Whether the option is disabled | `true` or `function() return … end` |

Example:

```lua
{
	type = "checklist",
	name = "Feature Tags",
	tooltip = "Pick up to three tags. Empty and multi-select wording is customized.",
	choices = {
		{ name = "UI", value = "ui", tooltip = "Interface and layout." },
		{ name = "Combat", value = "combat", tooltip = "Combat feedback and alerts." },
		{ name = "Social", value = "social", tooltip = "Guild and group helpers." },
		{ name = "Economy", value = "economy", tooltip = "Currency and inventory." }
	},
	getFunc = function() return sv.featureTags end,
	setFunc = function(value) sv.featureTags = value end,
	default = { "ui" },
	maxSelections = 3,
	noSelectionText = "No Tags",
	selectionTextFormat = "<<1[$d Tag/$d Tags]>>",
	align = "leftIndent",
	disabled = function() return not sv.enabled end
}
```

---

## `colorpicker`

RGBA color picker. Values are `{ r, g, b, a }` in the range 0–1.

| Field | Type | Description | Example |
|---|---|---|---|
| `name`* | string | Label text | `"Accent"` |
| `tooltip` | string | Tooltip while the row is focused | `"Primary accent color."` |
| `getFunc`* | function | Read the current color table | `function() return sv.accent end` |
| `setFunc`* | function | Write the new color table | `function(color) sv.accent = color end` |
| `default` | table | Default `{ r, g, b, a }` value | `{ 0.2, 0.75, 1, 1 }` |
| `disabled` | boolean / function | Whether the option is disabled | `true` or `function() return … end` |

Example:

```lua
{
	type = "colorpicker",
	name = "Accent",
	tooltip = "Primary accent color for the demo UI.",
	getFunc = function() return sv.accent end,
	setFunc = function(color) sv.accent = color end,
	default = { 0.2, 0.75, 1, 1 },
	disabled = function() return not sv.enabled end
}
```

---

## `iconpicker`

Icon picker using either a list of texture paths or a texture atlas. `getFunc` and `setFunc` use a **1-based index**.

| Field | Type | Description | Example |
|---|---|---|---|
| `name`* | string | Label text | `"Marker Icon"` |
| `tooltip` | string | Tooltip while the row is focused | `"Map marker texture."` |
| `getFunc`* | function | Read the current 1-based index | `function() return sv.iconIndex end` |
| `setFunc`* | function | Write the new 1-based index | `function(index) sv.iconIndex = index end` |
| `default` | number | Default index | `1` |
| `choices` | table | List of texture paths; required unless using an atlas | See sample |
| **Atlas options** | | **Used when displaying icons from a texture atlas.** | |
| `texture` | string | Atlas sheet path; required with atlas size when not using `choices` | `"MyAddon/icons.dds"` |
| `atlasSizeX` | number | Column count on the sheet; required with `texture` | `4` |
| `atlasSizeY` | number | Row count on the sheet; required with `texture` | `4` |
| `atlasStart` | number | First tile in a contiguous range; ignored when `atlasIndices` is set | `1` |
| `atlasEnd` | number | Last tile in that range; defaults to `atlasSizeX * atlasSizeY`; ignored when `atlasIndices` is set | `16` |
| `atlasIndices` | table | Explicit tile list; replaces `atlasStart` / `atlasEnd` | `{ 1, 3, 5 }` |
| `disabled` | boolean / function | Whether the option is disabled | `true` or `function() return … end` |

Provide either `choices` (a path list) or a texture atlas (`texture` with `atlasSizeX` and `atlasSizeY`).

Tiles on an atlas are numbered left to right, top to bottom, starting at 1. A 4×4 sheet is tiles 1–16. `atlasStart` and `atlasEnd` offer a contiguous range (1–16 if omitted). `atlasIndices = { 1, 3, 5 }` offers only those three tiles instead, and start/end are ignored. `getFunc` / `setFunc` still use the tile number (1, 3, or 5), not the position in that list.

Example:

```lua
{
	type = "iconpicker",
	name = "Marker Icon",
	tooltip = "Map marker texture.",
	getFunc = function() return sv.iconIndex end,
	setFunc = function(index) sv.iconIndex = index end,
	default = 1,
	choices = {
		"EsoUI/Art/Icons/icon_emptyslot.dds",
		"EsoUI/Art/Icons/mapkey/mapkey_wayshrine.dds"
	},
	disabled = function() return not sv.enabled end
}
```

---

## `button`

Action row. The primary action runs `func`; `getFunc` and `setFunc` are not required.

| Field | Type | Description | Example |
|---|---|---|---|
| `name`* | string | Button / row label | `"Reload Overlay"` |
| `tooltip` | string | Tooltip while the row is focused | `"Rebuild the HUD overlay."` |
| `func`* | function | Called when the button is activated | `function() MyAddon:Refresh() end` |
| `align` | string | Horizontal placement of the name label | `"center"`, `"leftIndent"`, or `"leftFlush"` |
| `disabled` | boolean / function | Whether the option is disabled | `true` or `function() return … end` |

Example:

```lua
{
	type = "button",
	name = "Print Status to Chat",
	tooltip = "Prints enabled state and player tag to chat.",
	func = function()
		d(string.format(
			"[MyAddon] enabled=%s tag=%s",
			tostring(sv.enabled),
			tostring(sv.playerTag)
		))
	end,
	align = "leftFlush",
	disabled = function() return not sv.enabled end
}
```

---

## `submenu`

Drill-in page containing another options table. Nesting can be multi-level (submenu inside submenu).

| Field | Type | Description | Example |
|---|---|---|---|
| `name`* | string | Row label | `"Advanced"` |
| `tooltip` | string | Tooltip while the row is focused | `"Opens a nested page."` |
| `options`* | table | Nested options table | See sample |
| `icon` | string | Texture path; shown on left-aligned rows only | `"EsoUI/Art/Icons/..."` |
| `align` | string | Horizontal placement; submenus support `"center"` and `"leftIndent"` only | `"center"` or `"leftIndent"` |
| `childrenAlign` | string | Default alignment for immediate children of this submenu page. See [Alignment](Alignment). | `nil` |
| `onEnter` | function | Called when the submenu is opened | `function() MyAddon:OnEnterAdvanced() end` |
| `onExit` | function | Called when the submenu is left | `function() MyAddon:OnExitAdvanced() end` |
| `disabled` | boolean / function | Whether the option is disabled | `true` or `function() return … end` |

### Layout: center vs left

| Layout | Look |
|---|---|
| **Center** (default) | Full-width chip; label centered; chevron shown on focus only. |
| **Left indent** (`align = "leftIndent"`) | Stock nav-style row with indent; chevron on the right. |

Flush-left (`leftFlush`) is not supported on submenus; it falls back to `"center"`. See [Alignment](Alignment).

Submenu rows follow the same precedence as other controls: explicit `align` on the row, then `childrenAlign` on the parent page, then `"center"`.

### Icons

- `icon` is shown for **left-aligned** (non-centered) rows; tinted on selection.
- Centered chip rows do not show the row icon.

### Scene header while drilled in

| Depth | Header title | Subtitle |
|---|---|---|
| Root panel | Addon `name` | `version` |
| Inside a submenu | That submenu's `name` | (none) |

Example:

```lua
{
	type = "submenu",
	name = "Advanced",
	tooltip = "Opens a nested page.",
	options = {
		{
			type = "slider",
			name = "Opacity",
			getFunc = function() return sv.opacity end,
			setFunc = function(value) sv.opacity = value end,
			default = 80,
			min = 0,
			max = 100,
			step = 1
		}
	},
	icon = "EsoUI/Art/Icons/mapkey/mapkey_wayshrine.dds",
	align = "leftIndent",
	onEnter = function() MyAddon:OnEnterAdvanced() end,
	onExit = function() MyAddon:OnExitAdvanced() end,
	disabled = function() return not sv.enabled end
}
```

---

## `header`

Section title above the following controls. A header is not a focusable row by itself. See [Headers & Tooltips](Headers-and-Tooltips).

| Field | Type | Description | Example |
|---|---|---|---|
| `name`* | string | Header text | `"General"` |
| `align` | string | Horizontal placement of the header text | `"center"`, `"leftIndent"`, or `"leftFlush"` |

Example:

```lua
{
	type = "header",
	name = "General",
	align = "leftIndent"
}
```

---

## `section`

Authoring shorthand for a titled group on the **same page**. A section expands to a `header` followed by its `options` when the menu is registered. It is not a submenu.

| Field | Type | Description | Example |
|---|---|---|---|
| `name`* | string | Section title; becomes the header text | `"Performance"` |
| `align` | string | Horizontal placement of the section header | `"center"`, `"leftIndent"`, or `"leftFlush"` |
| `options`* | table | Nested options table; any control type is allowed | See sample |

Example:

```lua
{
	type = "section",
	name = "Performance",
	align = "leftIndent",
	options = {
		{
			type = "slider",
			name = "Update Rate",
			getFunc = function() return sv.updateRate end,
			setFunc = function(value) sv.updateRate = value end,
			default = 1,
			min = 0.5,
			max = 5,
			step = 0.5
		}
	}
}
```

---

## Unsupported / removed

There is **no** `description` or label-paragraph control. Use headers, tooltips, or buttons instead. See [Headers & Tooltips](Headers-and-Tooltips).

## Next

Continue with [Alignment](Alignment): control how menu content is positioned.