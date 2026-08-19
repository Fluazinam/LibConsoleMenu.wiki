# Behaviour

LCM provides three behaviours that affect how options work after a menu has been created:

- **Page Defaults** reset controls on the current page.
- **Full Reset** lets the addon reset its entire saved state.
- **Refresh** keeps other rows synchronized after a change.
- **Disabled** controls whether a row can currently be changed.

## Page Defaults

Page Defaults is **enabled by default**. Opt out with `enableDefaults = false`.

When the player confirms Defaults, LCM resets controls on the **current page** only. For each control with a `default`, LCM passes that value to its `setFunc`.

Page Defaults does **not** call `resetFunc`.

Give every resettable control a `default` so LCM knows what value to restore:

```lua
{
	type = "toggle",
	name = "Enable",
	getFunc = function() return sv.enabled end,
	setFunc = function(value) sv.enabled = value end,
	default = true,
}
```

Supported `default` values:

| Control | Type | `default` value |
| --- | --- | --- |
| Toggle | boolean | Boolean |
| Slider | number | Number |
| Selector / Dropdown | any | Value from the control's `choices` |
| Checklist | table | Table of selected values |
| Editbox | string | String |
| Colorpicker | table | `{ r, g, b, a }` |
| Iconpicker | number | 1-based icon index |

Buttons do not have a `default`.

## Full Reset

The full-addon Reset button is **disabled by default**. Enable it with `enableReset = true` and provide a `resetFunc`.

Unlike Page Defaults, Full Reset is intended to restore the **entire addon**, including saved variables and state that is not represented by menu controls.

The Reset button appears on the **root page only**. When the player confirms it:

1. LCM calls `resetFunc`.
2. LCM rebuilds the list so controls read their updated values through `getFunc`.

LCM does not walk the controls or call their `setFunc`s during a Full Reset. Your `resetFunc` is responsible for restoring the addon's saved variables and any other state.

A common pattern is to keep one `defaults` table and use it for both your saved variables and the controls' `default` values:

```lua
local defaults = {
	enabled = true,
	opacity = 80,
	accentColor = { 1, 1, 1, 1 },
	featureTags = { "combat", "social" },
}

local function CopyDefaults()
	local sv = MyAddon.sv

	for key, value in pairs(defaults) do
		if type(value) == "table" then
			local copy = {}

			if value[1] ~= nil then
				for i = 1, #value do
					copy[i] = value[i]
				end
			else
				for k, v in pairs(value) do
					copy[k] = v
				end
			end

			sv[key] = copy
		else
			sv[key] = value
		end
	end
end

LCM:CreateAddonMenu(MyAddon.name, {
	title = MyAddon.title,
	enableReset = true,
	resetFunc = function()
		CopyDefaults()

		-- Re-apply any live UI state that does not
		-- update from the saved variables automatically.
	end,
})
```

Point each control's `default` at the same `defaults` table:

```lua
default = defaults.enabled
```

This keeps Page Defaults and Full Reset based on the same source of truth.

When a default value is a table, copy it rather than assigning the table itself. Otherwise, changing the saved value can also change the value stored in `defaults`.

### Why use `resetFunc`?

Page Defaults is designed to reset the controls on one page by calling their individual `setFunc`s.

A full addon reset often needs to restore many saved variables at once, as well as state that does not belong to a menu control. `resetFunc` gives the addon one place to perform that bulk reset.

Because LCM cannot know how an addon stores or applies its state, `enableReset` defaults to `false` and a `resetFunc` is required when Full Reset is enabled.

## Refresh

Sibling-row refresh is **always enabled**. There is no menu setting to turn it off.

After a control changes, LCM refreshes the other rows on the current page so that:

- their displayed values reflect the latest state;
- their `disabled` state is re-evaluated.

For example, a child option can be disabled while a master toggle is off:

```lua
{
	type = "toggle",
	name = "Show Alerts",
	getFunc = function() return sv.showAlerts end,
	setFunc = function(value) sv.showAlerts = value end,
	default = true,
},
{
	type = "toggle",
	name = "Play Sound",
	getFunc = function() return sv.alertSound end,
	setFunc = function(value) sv.alertSound = value end,
	default = true,
	disabled = function()
		return not sv.showAlerts
	end,
}
```

When `Show Alerts` changes, LCM automatically refreshes `Play Sound` and re-evaluates its `disabled` function.

## Disabled

Use `disabled` to prevent a control from being changed while keeping it visible.

| Field | Type | Meaning |
| --- | --- | --- |
| `disabled` | boolean / function | `true` disables the row; a function is evaluated to determine whether the row is disabled. |

For example:

```lua
{
	type = "toggle",
	name = "Play Sound",
	getFunc = function() return sv.alertSound end,
	setFunc = function(value) sv.alertSound = value end,
	default = true,
	disabled = function()
		return not sv.showAlerts
	end,
}
```

Disabled rows remain visible but cannot be changed. Controls such as toggles, dropdowns, and checklists use the appropriate disabled visual treatment instead of behaving like active controls.

## Next

Continue with [FAQ](FAQ): answers to common questions.

## Related

- [Menu](Menu)
- [Options](Options)
- [Getting Started](Getting-Started)