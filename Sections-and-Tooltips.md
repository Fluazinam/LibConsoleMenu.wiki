Sections and tooltips add structure and context to an options menu.

**Sections** divide controls into titled groups on the same page. **Tooltips** provide additional information when a control or choice is focused. The screen **header** band (title area above the list) is configured separately on the menu or submenu; see [Headers](Headers).

## Sections

Use `type = "section"` to group a title with its controls on the **same page**:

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

| Field | Type | Description | Example |
| --- | --- | --- | --- |
| `name` | string | Section title shown above the first row | `"Performance"` |
| `align` | string | Horizontal placement of the section title | `"center"`, `"leftIndent"`, or `"leftFlush"` |
| `options` | table | Nested options; any control type is allowed. May be empty for modular split registration (title in one `AddOptions` call, rows in a later call). | See sample above |

A section does not create a new page. Use a `submenu` when the controls should open on a separate page.

Sections can contain other sections, and sections can also be used inside a submenu's `options`.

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
	tooltip = "Choose the appearance used by the add-on.",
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
| Section title | `type = "section"` |
| Intro or status under the page title | `header.messageText` (see [Headers](Headers)) |
| Additional explanation | `tooltip` |
| Action or status | `button`, or refreshable UI outside the options list |

A former `description` / label control was removed for this reason.

## Next

Continue with [Header](Header): customize the header above the options list.

## Related

- [Options](Options)
- [Menu](Menu)
