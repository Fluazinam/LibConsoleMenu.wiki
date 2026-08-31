`LibConsoleMenu:CreateAddonMenu(menuId, menuData)` creates a menu and returns an `AddonMenu` handle.

Pass a stable, unique string as `menuId`. Use your add-on name or folder ID rather than the display title.

Add options with `menu:AddOptions(optionsTable)`. You can call it again later to append more options. See [Options](Options).

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `title` | string | (required) | Display title in the Add-ons list and root page header. Color markup is stripped. |
| `author` | string | `nil` | Stored on the menu as metadata. Not shown in the root page header. |
| `version` | string / number | `nil` | Shown as the root page **subtitle**. For example `"1.2.0"`. |
| `category` | string | `nil` | Determines the icon shown for the menu in the Add-ons list. Unknown or missing values use the collections fallback icon. |
| `enableDefaults` | boolean | `true` | Shows the **Defaults** button on pages. Resets the current page using each row's `default` value. |
| `enableReset` | boolean | `false` | Enables the full add-on **Reset** button on the root page. Requires `resetFunc`. |
| `resetFunc` | function | `nil` | Called by the full add-on **Reset** action. Use it to restore saved variables and live state. |
| `childrenAlign` | string | `nil` | Default alignment for immediate children of the root page. See [Alignment](Alignment). |
| `header` | table | `nil` | Configuration for the header displayed above the options list. See [Headers](Headers). |

`enableDefaults` and `enableReset` serve different purposes: **Defaults** resets controls on the current page, while **Reset** restores the entire add-on.

### Header

The menu header is displayed above the options list. The header table lets you override its default fields and configure additional data, message text, and an optional focusable control. The same structure can be used on a submenu.

```lua
local menu = LCM:CreateAddonMenu(MyAddon.name, {
	title = MyAddon.title,
	version = "1.2.0",
	header = {
		messageText = "Configure currency options.",
		control = {
			type = "dropdown",
			name = "Currency",
			choices = { ... },
			getFunc = function() return sv.currency end,
			setFunc = function(value) sv.currency = value end,
		},
	},
})
```

See [Header](Header) for the available fields and `header.control`.

### Refresh

Sibling-row refresh is always enabled; there is no menu-level setting for it.

After a control changes, other rows re-sync their values and `disabled` state. See [Behaviour](Behaviour).

## Example

```lua
local menu = LCM:CreateAddonMenu(MyAddon.name, {
	title = MyAddon.title,
	author = "Fluazinam",
	version = "1.2.0",
	category = "UTILITY",
	enableReset = true,
	childrenAlign = "leftIndent",
	resetFunc = function()
		-- Restore saved variables and re-apply live state.
	end,
})
```

`enableDefaults` is enabled by default, so it does not need to be specified unless you want to make that behavior explicit.

You can pass a hard-coded `title`, or keep an `Addon.title` (or similar) in sync with the manifest `## Title`. Either works.

## Categories

The `category` field determines the icon shown for the menu in the Add-ons list.

Pass a **string**. Values are case-insensitive, and spaces and hyphens are converted to `_`.

For example:

```lua
category = "UTILITY"
category = "ui_graphics"
category = "misc"
```

Accepted values:

| Icon | Category | Icon | Category |
| --- | --- | --- | --- |
| ![ABILITY_BAR](images/icons/categories/gp_mod_listing_category_abilitybar.png) | `ABILITY_BAR` | ![BANK_AND_INVENTORY](images/icons/categories/gp_mod_listing_category_bankandinventory.png) | `BANK_AND_INVENTORY` |
| ![BETA](images/icons/categories/gp_mod_listing_category_beta.png) | `BETA` | ![BUFFS_AND_DEBUFFS](images/icons/categories/gp_mod_listing_category_buffsanddebuffs.png) | `BUFFS_AND_DEBUFFS` |
| ![CAST_BARS_AND_COOLDOWNS](images/icons/categories/gp_mod_listing_category_castbarsandcooldowns.png) | `CAST_BARS_AND_COOLDOWNS` | ![CHARACTER_PROGRESSION](images/icons/categories/gp_mod_listing_category_characterprogression.png) | `CHARACTER_PROGRESSION` |
| ![CHAT](images/icons/categories/gp_mod_listing_category_chat.png) | `CHAT` | ![COMBAT](images/icons/categories/gp_mod_listing_category_combat.png) | `COMBAT` |
| ![CRAFTING](images/icons/categories/gp_mod_listing_category_crafting.png) | `CRAFTING` | ![DATA](images/icons/categories/gp_mod_listing_category_data.png) | `DATA` |
| ![GUILD_TRADERS_AND_VENDORS](images/icons/categories/gp_mod_listing_category_guildtradersandvendors.png) | `GUILD_TRADERS_AND_VENDORS` | ![HOUSING](images/icons/categories/gp_mod_listing_category_housing.png) | `HOUSING` |
| ![INFO_AND_PLUGIN_BARS](images/icons/categories/gp_mod_listing_category_infoandpluginbars.png) | `INFO_AND_PLUGIN_BARS` | ![LIBRARIES](images/icons/categories/gp_mod_listing_category_libraries.png) | `LIBRARIES` |
| ![MAIL](images/icons/categories/gp_mod_listing_category_mail.png) | `MAIL` | ![MAP_AND_COMPASS](images/icons/categories/gp_mod_listing_category_mapandcompass.png) | `MAP_AND_COMPASS` |
| ![MISC](images/icons/categories/gp_mod_listing_category_misc.png) | `MISC` | ![PLUGINS_AND_PATCHES](images/icons/categories/gp_mod_listing_category_pluginsandpatches.png) | `PLUGINS_AND_PATCHES` |
| ![PVP](images/icons/categories/gp_mod_listing_category_pvp.png) | `PVP` | ![ROLEPLAY](images/icons/categories/gp_mod_listing_category_roleplay.png) | `ROLEPLAY` |
| ![SOCIAL](images/icons/categories/gp_mod_listing_category_social.png) | `SOCIAL` | ![TOOLTIP](images/icons/categories/gp_mod_listing_category_tooltip.png) | `TOOLTIP` |
| ![TRIALS](images/icons/categories/gp_mod_listing_category_trials.png) | `TRIALS` | ![UI_GRAPHICS](images/icons/categories/gp_mod_listing_category_uigraphics.png) | `UI_GRAPHICS` |
| ![UNIT_FRAMES](images/icons/categories/gp_mod_listing_category_unitframes.png) | `UNIT_FRAMES` | ![UTILITY](images/icons/categories/gp_mod_listing_category_utility.png) | `UTILITY` |

Fallback when `category` is unknown or missing: ![Collections](images/icons/categories/gp_playermenu_icon_collections.png)

## Next

Continue with [Options](Options): add controls and configure their behavior.

## Related

* [Getting Started](Getting-Started)
* [Behaviour](Behaviour)
