# Alignment

Alignment controls where labels are positioned horizontally within the menu.

You can set alignment for an individual control with `align`, or provide a default for the immediate children of a menu or submenu with `childrenAlign`.

## Fields

| Field | Set on | Default | Scope |
| --- | --- | --- | --- |
| `align` | Any control, including `submenu`, `header`, and `section` | `"center"` | That row only |
| `childrenAlign` | `CreateAddonMenu` or `submenu` | none | Immediate children of that page |

## Alignment modes

| Mode | Effect |
| --- | --- |
| `"center"` | Centered label, matching the standard options layout. |
| `"leftIndent"` | Left-aligned label with a standard nav indent, leaving space for icons on submenu rows. |
| `"leftFlush"` | Left-aligned label flush with the content edge. |

`"center"` is the default when no other alignment is specified.

## How alignment is resolved

For each row, LCM determines the alignment in this order:

1. An explicit `align` on the control.
2. `childrenAlign` on the page containing the control.
3. `"center"`.

The resolved value is then checked against the control's supported alignment modes. If the control does not support the requested mode, LCM falls back to `"center"`.

This means `childrenAlign` provides a convenient page-wide default, while `align` can override it for individual rows.

## Support

| Control | Center | Left indent | Left flush |
| --- | --- | --- | --- |
| Dropdown | yes | yes | yes |
| Checklist | yes | yes | yes |
| Button | yes | yes | yes |
| Editbox | yes | yes | yes |
| Header / Section | yes | yes | yes |
| Submenu | yes | yes | no¹ |
| Toggle | yes | no² | no² |
| Slider | yes | no² | no² |
| Selector | yes | no² | no² |
| Colorpicker | yes | no² | no² |
| Iconpicker | yes | no² | no² |

¹ A submenu using `leftFlush` falls back to `"center"`.
² Unsupported alignment values fall back to `"center"` silently.

## `childrenAlign`

`childrenAlign` affects only the **immediate children** of the page where it is set. It does not propagate into nested submenus.

For example:

```lua
LCM:CreateAddonMenu("MyAddon", {
	title = "My Addon",
	childrenAlign = "leftIndent",
})
```

All controls directly on the root page now default to `leftIndent`.

A submenu has its own alignment context:

```lua
{
	type = "submenu",
	name = "Resources",
	options = {
		-- Defaults to center.
		{
			type = "dropdown",
			name = "Gold Display",
			choices = { "Compact", "Full" },
		},
	},
}
```

If the submenu should also default its children to `leftIndent`, set `childrenAlign` on the submenu itself:

```lua
{
	type = "submenu",
	name = "Resources",
	align = "leftIndent",
	childrenAlign = "leftIndent",
	options = {
		{
			type = "dropdown",
			name = "Gold Display",
			choices = { "Compact", "Full" },
		},
	},
}
```

The submenu row itself can still have its own `align`, independently of `childrenAlign`.

## Examples

An individual control can override the page default:

```lua
LCM:CreateAddonMenu("MyAddon", {
	title = "My Addon",
	childrenAlign = "leftIndent",
})

{
	type = "header",
	name = "Diagnostics",
	-- Overrides the page default.
	align = "center",
}
```

A control can be positioned flush left:

```lua
{
	type = "button",
	name = "Restore Defaults",
	align = "leftFlush",
	func = function()
		-- ...
	end,
}
```

## Edit boxes

For left-aligned editbox rows, only the **name** label moves. The **value box** stays full width so the row layout stays stable.

## Next

Continue with [Headers & Tooltips](Headers-and-Tooltips): section titles and help text on rows.

## Related

- [Options](Options)
- [Menu](Menu)
- [Submenus](Submenus)
- [Headers & Tooltips](Headers-and-Tooltips)