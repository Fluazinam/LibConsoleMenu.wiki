# Headers

Set `header` on `CreateAddonMenu` or on a `submenu` to customize the header displayed above the options list. See [Menu](Menu#header) for a short overview.

The `header` table overrides selected fields in the game's `headerData`. Fields that are omitted retain their LCM defaults or remain hidden when no default is provided.

Text fields accept a **string**, a **number** (treated as a string ID and resolved with `GetString`), or a **function**. Functions are called when the header is refreshed.

Each `*Narration` field is optional. When omitted, ZOS uses the matching text field for narration (for example `titleTextNarration` falls back to `titleText`).

The header is displayed in the following order:

**title** (+ subtitle) -> **data pairs 1–4** -> **message** -> optional **control**

| Field | Type | Values / notes |
| --- | --- | --- |
| `titleText` | string / number / function | Override the page title. Default: add-on title on the root page or submenu name. |
| `titleTextAlignment` | number | `TEXT_ALIGN_LEFT`, `TEXT_ALIGN_CENTER`, or `TEXT_ALIGN_RIGHT`. Default: `TEXT_ALIGN_CENTER`. |
| `titleTextNarration` | string / number / function | Narration for the title. Falls back to `titleText`. |
| `subtitleText` | string / number / function | Override the page subtitle. Default: `version` on the root page; hidden on submenus. |
| `subtitleTextNarration` | string / number / function | Narration for the subtitle. Falls back to `subtitleText`. |
| `messageText` | string / number / function | Introductory or status text displayed below the title block. |
| `messageTextAlignment` | number | `TEXT_ALIGN_LEFT`, `TEXT_ALIGN_CENTER`, or `TEXT_ALIGN_RIGHT`. Default: `TEXT_ALIGN_CENTER`. |
| `messageTextNarration` | string / number / function | Narration for the message. Falls back to `messageText`. |
| `control` | table | Optional focusable widget displayed below the message. See [Header Control](#header-control). Not part of `headerData`. |

Alignment fields are numeric constants (`TEXT_ALIGN_*`).

Example:

```lua
header = {
	titleText = "My Add-on Settings",
	subtitleText = "v1.2.0",
	messageText = "Adjust the options below.",
	messageTextAlignment = TEXT_ALIGN_LEFT,
}
```

## Data pairs

Headers support up to four data pairs. Each pair consists of a label and a value, with optional narration text for both.

In the field names below, `N` represents a number from `1` to `4`. For example, `data2Text` sets the value for data pair 2.

| Field | Type | Values / notes |
| --- | --- | --- |
| `dataNHeaderText` | string / number / function | Label for data pair `N`. |
| `dataNText` | string / number / function | Value for data pair `N`. |
| `dataNHeaderTextNarration` | string / number / function | Narration for the data pair `N` label. Falls back to `dataNHeaderText`. |
| `dataNTextNarration` | string / number / function | Narration for the data pair `N` value. Falls back to `dataNText`. |

Example:

```lua
header = {
	data1HeaderText = "FPS",
	data1Text = function() return GetFramerate() end,
	data2HeaderText = "Ping",
	data2Text = function() return GetLatency() end,
}
```

## Header Control

`header.control` adds a focusable dropdown below the header message. Currently, only `type = "dropdown"` is supported.

The control can be focused by pressing **Up** from the first row of the options list.

| Field | Type | Values / notes |
| --- | --- | --- |
| `type`* | string | `"dropdown"` only. |
| `name` | string / number / function | Label displayed above the dropdown. |
| `choices`* | table | Same format as a list [dropdown](Options#dropdown): strings or `{ name, value?, tooltip? }` tables. |
| `getFunc` | function | Returns the currently stored value. |
| `setFunc` | function | Called with the new stored value when the selection is confirmed. |
| `tooltip` | string / number / function | Shown while the header dropdown is focused. If the highlighted choice has no tooltip, this value is used instead. |

Example:

```lua
header = {
	messageText = "Configure currency options.",
	control = {
		type = "dropdown",
		name = "Currency",
		choices = {
			{ name = "Gold", value = "gold" },
			{ name = "Tel Var", value = "telvar" },
		},
		getFunc = function()
			return sv.selectedCurrency
		end,
		setFunc = function(value)
			sv.selectedCurrency = value
			RebuildCurrencyPage()
		end,
	},
}
```

`header.control` does not support `default` or `disabled`. It acts as a context picker rather than a menu option and is not affected by **Defaults**.

## Submenus

Submenus can define `header` using the same structure. The configured header is used while that submenu page is open.

See [Sections & Tooltips](Sections-and-Tooltips) for the distinction between the page header and list section titles.

## Next

Continue with [Behaviour](Behaviour): control defaults, refreshing, and when options are available.

## Related

* [Menu](Menu)
* [Sections & Tooltips](Sections-and-Tooltips)
