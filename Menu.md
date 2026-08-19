# Menu

`LibConsoleMenu:CreateAddonMenu(menuId, menuData)` creates a menu and returns an `AddonMenu` handle.

Pass a stable, unique string as `menuId`. Use your addon name or folder ID rather than the display title.

Add options with `menu:AddOptions(optionsTable)`. You can call it again later to append more options. See [Options](Options).

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `title` | string | (required) | Display title in the Add-ons list and root page header. Color markup is stripped. |
| `author` | string | `nil` | Stored on the menu as metadata. Not shown in the root page header. |
| `version` | string / number | `nil` | Shown as the root page **subtitle**. For example `"1.2.0"`. |
| `category` | string | `nil` | Determines the icon shown for the menu in the Add-ons list. Unknown or missing values use the collections fallback icon. |
| `enableDefaults` | boolean | `true` | Shows the **Defaults** button on pages. Resets the current page using each row's `default` value. |
| `enableReset` | boolean | `false` | Enables the full-addon **Reset** button on the root page. Requires `resetFunc`. |
| `resetFunc` | function | `nil` | Called by the full-addon **Reset** action. Use it to restore saved variables and live state. |
| `childrenAlign` | string | `nil` | Default alignment for immediate children of the root page. See [Alignment](Alignment). |

`enableDefaults` and `enableReset` serve different purposes: **Defaults** resets controls on the current page, while **Reset** restores the entire addon.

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

| Icon | Category |
| --- | --- |
| ![LIBRARIES](images/icons/categories/gp_mod_listing_category_libraries.png) | `LIBRARIES` |
| ![MAIL](images/icons/categories/gp_mod_listing_category_mail.png) | `MAIL` |
| ![COMBAT](images/icons/categories/gp_mod_listing_category_combat.png) | `COMBAT` |
| ![CHAT](images/icons/categories/gp_mod_listing_category_chat.png) | `CHAT` |
| ![MISC](images/icons/categories/gp_mod_listing_category_misc.png) | `MISC` |
| ![ABILITY_BAR](images/icons/categories/gp_mod_listing_category_abilitybar.png) | `ABILITY_BAR` |
| ![GUILD_TRADERS_AND_VENDORS](images/icons/categories/gp_mod_listing_category_guildtradersandvendors.png) | `GUILD_TRADERS_AND_VENDORS` |
| ![BANK_AND_INVENTORY](images/icons/categories/gp_mod_listing_category_bankandinventory.png) | `BANK_AND_INVENTORY` |
| ![BUFFS_AND_DEBUFFS](images/icons/categories/gp_mod_listing_category_buffsanddebuffs.png) | `BUFFS_AND_DEBUFFS` |
| ![CAST_BARS_AND_COOLDOWNS](images/icons/categories/gp_mod_listing_category_castbarsandcooldowns.png) | `CAST_BARS_AND_COOLDOWNS` |
| ![CHARACTER_PROGRESSION](images/icons/categories/gp_mod_listing_category_characterprogression.png) | `CHARACTER_PROGRESSION` |
| ![CRAFTING](images/icons/categories/gp_mod_listing_category_crafting.png) | `CRAFTING` |
| ![DATA](images/icons/categories/gp_mod_listing_category_data.png) | `DATA` |
| ![UI_GRAPHICS](images/icons/categories/gp_mod_listing_category_uigraphics.png) | `UI_GRAPHICS` |
| ![SOCIAL](images/icons/categories/gp_mod_listing_category_social.png) | `SOCIAL` |
| ![HOUSING](images/icons/categories/gp_mod_listing_category_housing.png) | `HOUSING` |
| ![INFO_AND_PLUGIN_BARS](images/icons/categories/gp_mod_listing_category_infoandpluginbars.png) | `INFO_AND_PLUGIN_BARS` |
| ![MAP_AND_COMPASS](images/icons/categories/gp_mod_listing_category_mapandcompass.png) | `MAP_AND_COMPASS` |
| ![PVP](images/icons/categories/gp_mod_listing_category_pvp.png) | `PVP` |
| ![ROLEPLAY](images/icons/categories/gp_mod_listing_category_roleplay.png) | `ROLEPLAY` |
| ![TOOLTIP](images/icons/categories/gp_mod_listing_category_tooltip.png) | `TOOLTIP` |
| ![TRIALS](images/icons/categories/gp_mod_listing_category_trials.png) | `TRIALS` |
| ![UNIT_FRAMES](images/icons/categories/gp_mod_listing_category_unitframes.png) | `UNIT_FRAMES` |
| ![UTILITY](images/icons/categories/gp_mod_listing_category_utility.png) | `UTILITY` |
| ![BETA](images/icons/categories/gp_mod_listing_category_beta.png) | `BETA` |
| ![PLUGINS_AND_PATCHES](images/icons/categories/gp_mod_listing_category_pluginsandpatches.png) | `PLUGINS_AND_PATCHES` |

Unknown or missing categories use the collections fallback icon.

## Next

Continue with [Options](Options): every control type and the fields each one accepts.

## Related

* [Getting Started](Getting-Started)
* [Options (Part 2)](Options2): submenu layout, per-row `align`, page `childrenAlign`
* [Behaviour](Behaviour)
