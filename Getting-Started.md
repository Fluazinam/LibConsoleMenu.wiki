Build a minimal add-on menu from scratch, step by step.

## 1. Manifest dependency

In your add-on’s `.addon` manifest:

```
## ConsoleDependsOn: LibConsoleMenu
```

You can also specify a minimum library version:

```
## ConsoleDependsOn: LibConsoleMenu>=1
```

## 2. Ensure the library loaded

Initialize your menu after your add-on has loaded. The exact initialization pattern is up to your add-on; the following is a typical ESO pattern:

```lua
EVENT_MANAGER:RegisterForEvent(MyAddon.name, EVENT_ADD_ON_LOADED, function(_, name)
	if name ~= MyAddon.name then
		return
	end
	EVENT_MANAGER:UnregisterForEvent(MyAddon.name, EVENT_ADD_ON_LOADED)

	local LCM = LibConsoleMenu
	if not LCM or type(LCM.CreateAddonMenu) ~= "function" then
		return
	end

	-- create menu + add options here
end)
```

LCM only creates console menus, so an extra `IsConsoleUI()` check is optional. A console-only add-on may still want it to prevent the rest of its initialization from running on PC.

## 3. Create the menu

Pass the menu a stable, unique ID as the first argument. Use your add-on name or folder ID rather than the display title. The `title` field is what players see.

```lua
local menu = LCM:CreateAddonMenu(MyAddon.name, {
	title = MyAddon.title,
	author = "You",
	version = MyAddon.version,
	category = "utility",
})
```



## 4. Add options

```lua
local sv = MyAddon.sv

menu:AddOptions({
	{
		type = "section",
		name = "General",
		options = {
			{
				type = "toggle",
				name = "Enable Features",
				tooltip = "Master switch for demo features.",
				getFunc = function()
					return sv.enabled
				end,
				setFunc = function(value)
					sv.enabled = value
				end,
				default = true,
			},
			{
				type = "submenu",
				name = "Advanced",
				tooltip = "Opens a nested page.",
				options = {
					{
						type = "slider",
						name = "Opacity",
						min = 0,
						max = 100,
						step = 1,
						unit = "%",
						getFunc = function()
							return sv.opacity
						end,
						setFunc = function(value)
							sv.opacity = value
						end,
						default = 80,
					},
				},
			},
		},
	},
})
```

Create the menu first, then call `AddOptions` (once with a complete option tree, or again later to append).

## 5. How players open it

LCM adds an **Add-ons** entry to the gamepad **main menu** (above Activity Finder). Your menus appear under that entry. Players:

1. Open the gamepad main menu
2. Open **Add-ons**
3. Select your menu by its `title`

The main menu header shows **title** + **version**. After opening a submenu, its header shows the **submenu title** only. Optional `header` fields can add message text or a header control; see [Headers](Headers).

## Next

Continue with [Menu](Menu): configure your menu and how it appears to players.