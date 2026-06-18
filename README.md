# PSYCHRONIC_ControlTextMZ

Replaces \i[n] with icons and \c[n] with color coding in menus and descriptions.

## What It Does

This plugin allows you to use \i[n] to display icons and \c[n] to apply color coding in menus and item descriptions. For example, \i[502] will show icon index 502, and \c[1] will change the text color to color index 1.

## Highlights

- Item Description: "Restores 100 HP \i[502] \c[1]Boosts Strength\c[0]"
- MegaSaveMZ and other plugins using MV-style methods
- MenuManagerMZ and other menu plugins
- MegaEquipMZ and equipment plugins
- Plugins that call this.textColor(), this.standardFontSize(), etc.
- Plugins that call this.drawActorFace(), this.drawActorName(), etc.
- textColor(), standardFontSize(), standardFontFace(), textPadding()
- drawActorCharacter(), drawActorClass(), drawActorFace(), drawActorIcons()
- drawActorLevel(), drawActorName(), drawActorNickname(), drawActorSimpleStatus()
- drawActorHp(), drawActorMp(), drawActorTp()

## Basic Usage

1. Place this plugin in your project's js/plugins/ folder.
2. Add it to your project via the Plugin Manager in RPG Maker MZ.
3. Use \i[n] in item descriptions or other database text fields to show icons.
4. Use \c[n] to apply color coding to text.

## Compatibility

- RPG Maker MZ
- JavaScript plugin for `js/plugins/`

## Installation

1. Download `PSYCHRONIC_ControlTextMZ.js`.
2. Place it in your RPG Maker MZ project's `js/plugins/` folder.
3. Enable it from the RPG Maker Plugin Manager.

## Source

This version was exported from the RPG Reactor Complex template source plugin folder.

## Author

Psychronic

https://psychronic.itch.io

## License

MIT. See `LICENSE`.
