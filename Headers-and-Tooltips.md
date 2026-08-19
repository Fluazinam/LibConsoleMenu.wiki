# Headers & Tooltips

Headers and tooltips add structure and context to an options menu.

**Headers** divide controls into sections, while **tooltips** provide additional information when a control or choice is focused.

## Headers

Headers are section titles displayed above groups of controls. LCM provides two ways to author them; both produce the same native gamepad header in the player UI.

### Standalone header

Add a `header` entry directly to the options table:

```lua
{
	type = "header",
	name = "Performance",
	align = "center",
},
{
	type = "slider",
	name = "Update Rate",
	-- ...
},
```

A `type = "header"` is **pending** until the next real control. It becomes that control's inline list header.

| Field | Type | Description | Example |
| --- | --- | --- | --- |
| `name` | string | Header text | `"Performance"` |
| `align` | string | Horizontal placement of the header text | `"center"`, `"leftIndent"`, or `"leftFlush"` |

### Grouped section

Use a `section` to group a header and its controls together:

```lua
{
	type = "section",
	name = "Performance",
	align = "center",
	options = {
		{
			type = "slider",
			name = "Update Rate",
			-- ...
		},
		{
			type = "slider",
			name = "Opacity",
			-- ...
		},
	},
},
```

`section` is authoring shorthand only. When the menu is registered, LCM expands it into a `header` followed by its options on the **same page**.

A section does not create a new page. Use a `submenu` when the controls should open on a separate page.

Sections can contain other sections, and sections can also be used inside a submenu's `options`.

Use `section` when keeping a group together makes the structure of the options table easier to understand. Use `header` for a flatter list.

## Tooltips

Tooltips provide additional information without adding another row to the menu.

There are two places where tooltips can be defined:

| Field | Type | Where it appears |
| --- | --- | --- |
| `tooltip` on a control | string | While that row is focused |
| `tooltip` on a choice | string | While that choice is highlighted in a selector, dropdown, or checklist |

For example, a control can provide general information about the setting:

```lua
{
	type = "dropdown",
	name = "Theme",
	tooltip = "Choose the appearance used by the addon.",
	choices = {
		{
			name = "Dark",
			value = "dark",
			tooltip = "Uses a darker color scheme.",
		},
		{
			name = "Light",
			value = "light",
			tooltip = "Uses a lighter color scheme.",
		},
	},
	-- ...
},
```

The control tooltip describes the **setting as a whole**. A choice tooltip describes the **individual choice**.

## Static descriptions

LCM does not provide a static description or label row.

Native gamepad Options does not use instructional paragraphs as list entries. When you need to provide additional information, use the native structures available to the menu:

| Need | Use |
| --- | --- |
| Section title | `header` or `section` |
| Additional explanation | `tooltip` |
| Action or status | `button`, or refreshable UI outside the options list |

A former `description` / label control was removed for this reason.

## Next

Continue with [Behaviour](Behaviour): page Defaults, full Reset, live refresh, and disabling rows.

## Related

- [Alignment](Alignment): header alignment
- [Options](Options)