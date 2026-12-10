## Unreleased

- **Updated**
  - Fixed bonus type of `Xinsala` ~~`circumstance`~~ -> `status` (🐛 @Supe)

## 1.5.4

- Runes with traditions don't ask to select tradition (🐛 @CaliCat1)

## 1.5.3

- **Updated**
  - Modified the REs for some runes so they apply the proper level effect on targets when it's auto added `Cruonign`, `Feikris`, `Kojastri`, `Ledria`, `Sertum`

## 1.5.2

- Added french translation (🌐 @rectulo)

## 1.5.1

- **Updated**
  - Added a carveout in runesmith dedication for `Engraving Strike` to allow it to Trace (🐛 @Thermocirque)
    - Added carve outs for `Edifying Trace`, `Engraving Maneuver`, `Pattern Flight`, and `Swiping Trace` as well
  - Some CSS updates to hopefully improve things (💡 @Supe)
  - Fixed longstanding bug causing the invoke menu to scale weirdly with empty slots

## 1.5.0

- **New**
  - Added support for setting magical traditions on runes with the magical trait
  - Added support for localized effect adding (IE it splits on localized invocation text)
- **Updated**
  - Sorted Magical traditions to the front of the rune listing
  - Added coloring for Magical traditions traits in the rune menu
  - Fixed localization of etching rune in some cases
  - Fixed spacing on etch message

## 1.4.10

- Actually fixed the issue `1.4.9` attempted to patch with _Diacritics_ specifically an unawaited promise

## 1.4.9

- Added quick patch to fix possible errors when invoking

## 1.4.8

- **Updated**
  - Loosened restrictions on showing party members by default
  - Loosened restrictions on name being visible if the token belongs to the party

## 1.4.7

- **Updated**
  - Modified rune effects to better work with versatile damage types (💡 @heckogeck0)
  - Updated regex that replaces damage types from specific rune implementations to also work for persistent damage (🐛 @twales3)

## 1.4.6

- Fixed issue with the etch menu caused by `1.4.3`

## 1.4.5

- Fixed actor permission check

## 1.4.4

- Fixed issue with `1.4.3` release

## 1.4.3

- **New**
  - QoL Feature, automatically will add party member tokens on the scene to the target options (💡 @Supe)
- **Updated**
  - Improved localization of some weird localization choices made when this module was a house game module
  - Fixed up some bad coding in the original character sheet hook
  - Fixed data entry issue with Feikris rune effect description (🐛 @heckogeck0)
  - Fixed data entry issue with Remote Detonation & Elemental Revision effects (🐛 @Cuingamehtar)

## 1.4.2

- Added french translation (🌐 @rectulo)

## 1.4.1

- **Updated**
  - Added a fallback for nonexistent target causing errors (🐛 @GameCrazed)
  - Fixed scaling on etch/trace effects on `Atryl` and `Ranshu` (🐛 @trlipp)
  - Added a fallback for tokens without IDs
  - Added some styling fixes (💡 @Supe)

## 1.4.0

- **New**
  - Added bespoke support for **Diacritic Runes**
    - Currently the support is solely that it will apply it to a rune as opposed to applying it to a targets
  - Added automation for `Atryl` fire resistance reduction
  - Added automation for `Thullax` physical resistance reduction
  - Added Rune traits to tooltips in module
    - Filtered out `Rune` and `Runesmith` from traits visualized
  - Added handling for `Ti-`
  - Added handling for `Eck-`
  - Dynamically hide `Trace Runes` for **Runesmith Dedication** based on whether they have the followup feat
  - Will automatically try and grab the active token for etch and trace menus called from the character sheet
- **Updated**
  - Fixed damage on `Ranshu` non moving (🐛 @mechamaya)
  - Fixed `Holtrik` RE to use release version (🐛 @mechamaya)
  - Updated all RE ruleSelection flags to properly work with SF2e (🐛 @mechamaya)
  - Fixed missing save on `Thullax`
  - Fixed bad link to source on `Kojastri` (@Kromko)
  - Fixed errors with highlight target info
  - Fixed bug causing effects added on `invocation` failing
  - Adjusted `Etched Rune Slots` for **Runesmith Dedication** (🐛 @Wizard-Level-1)
  - Actually included the triggers
  - Fixed issue with free rune etching not working
  - Fixed `Felkris - Gravity` giving the `item` bonus instead of `status` (🐛 @Mirvyr-byte)
  - Fixed scaling on `Sertum`, `Tilus`, and `Ledria` (🐛 @Niskraya)
  - Fixed `Pluna` not giving penalty to stealth

## 1.3.0

- **New**
  - Updated sockets so that they now will add effects as the user that owns the token (with the active GM as a backup) (@Supe asked again)
    - _overall this should help when your runesmith traces Kojastri x 6_
  - Added `Trigger Engine` recommendation (as well as included some useful trigger)
    - `Camonica` - Taking damage when concentrating
    - `Germantria` - When the Runebearer takes damage, heal themselves for half and damage the runesmith for half
    - `Lyskel` - Apply Clumsy 1 if a move action is taken
    - `Ranshu` - End of Turn damage if no move action taken

- **Updated**
  - Added some more localization
  - Code maintenance + Fixing up
  - Fixed damage scaling on `Atryl` (🐛 @mechamaya)
  - Cleaned up broken links in data entry
  - Fixed bad slugs in data entry

## 1.2.0

- **New**
  - Added better support for `PF2e Toolbelt` on damage rolls
- **Updated**
  - Reduced module size by excluding compendium source from release
  - Fixed issue with using actor rollData as opposed to item rollData in `Invoke` message causing Toolbelt's Target Damage to fail
  - Removed some warnings from some code

## 1.1.2

- **New**
  - Added autogenerated SF2e Compendium (@MechaMaya)
- **Updated**
  - Fixed `Holtrick` data entry
  - Updated remaining uuids to the playtest module

## 1.1.1

- Fixed issue with previous release

## 1.1.0

- **New**
  - Added data entry for all runes released in `Impossible Magic`
    - _Note_ I did the data entry solo, so there are likely to be some errors, please make github issues for these and I'll address them
    - _Additional Note_ While there is data entry automation for runes is definitely not complete, feel free to leave an issue to request automation of runes or of actions
  - Added Traits for `Diacritic`, `Rune`, and `Runesmith` to equipment in the meantime
- **Updated**
  - Migrated all references to the playtest to instead reference `Impossible Magic` and or `Runesmith Assistant`
  - General Refactoring + Code Cleanup
  - Fixed styling errors

## 1.0.1

- Fixed `Trace` and `Invoke` not having `Target` or `Item` data
- Removed `Chain of Words` animation as its bugged

## 1.0.0

- **Official Release**
  - Fixed up a ton of misc issues in the code that were placeholders
  - Actually correctly fixed styling
  - Reworked the entire targetting menu
    - Added a preview of currently selected rune to make the target selection easier

## 0.7.1

- `Updated`
  - Fixed formatting on `Dispel` and `Invoke`

## 0.7.0

- Added special handling for Trolistri

## 0.6.1

- Fix toolbelt integration for v13

## 0.6.0

- Add Support for multiple targets in one trace
- Updated target dialog to AppV2
- Added better support for Pf2e Toolbelt when invoking runes with saves
  - Now will either
    - **Have Targets** - Add the Rolls for all targetted tokens
    - **Not Targets** - Add Roll for the original target

## 0.5.1

- Actually included the changes from `0.5.0`

## 0.5.0

- `Fixed`
  - `Dispel` & `Invoke` now remove the rune effects
  - Removing a rune effect now removes it from the `runesmith's` runes
  - Fixed areas with weird styling for text etc.

## 0.4.0

- `Updated`
  - V13 Support
  - Fvtt appV2 `Dialog`
  - Fixed new fvtt styling issues
  - Fixed instances where `chain of words` macro was called on every roll with it in it

## 0.3.3

- `Fixed`
  - Fixed duration issue where rune effects would expire at the end of the target's turn not of the runesmith's

## 0.3.2

- `Added`
  - Added specific handling for invoking the `Zohk` rune and `Chain of Words`
- `Updates`
  - Fixed effect slugs to be more compatible with `Pf2e Graphics`
  - Fixed hover bug on `Invoke Runes` dialog

## 0.3.1

- `Updates`
  - Speed up `Target Menu` automatically select either first target if you have targets, or self if there are no targets
  - Filters out duplicates from `Target Menu`
  - Always includes your User's Character in the `targetMenu`

## 0.3.0

- `Features`
  - `Specific Rune Handling`
    - Added specific handling for invoking the `Holtrick` rune
  - `Free Etched Runes`
    - When etching you can now right click the rune to etch it for free, it shows up at the end of the rune list and is highlighted in purple
    - This is mostly the start of the workflow to handle `Runic Tattoo` feat
- `Fixes`
  - A rune expiring no longer clears out your runes
  - Commented out most of the console logs

## 0.2.3

- Allow Invoking / Dispelling multiple runes at once
- Set default of targetting UI to start on `token selection`
- Targetting Dialog color for selection fixed a bit

## 0.2.2

- Start of localization
- Fixed error with applying and deleting effects when not testing as GM
- Make effect icons appear on tokens
- Handled case where as a rune is removed from a character's repertoire (inventory) while they still have it etched

## 0.2.1

- Updated manifest to not ask for the `css` file

## 0.2.0 - Beta

- `Features`
  - `Character Sheet, Rune Management`
    - Allows you to see applied runes in your character sheet on the `Actions -> Encounter` tab
    - Allows for easy management of runes
      - Left Click - Invoke
      - Right Click - Dispel
    - Adds easy access to the `Invoke Runes` Menu and the `Etch & Trace Menu` as buttons
  - `Hover Highlighting`
    - Adds token Highlighting when hovering applied `Etched` or `Traced` runes
    - This works both in the character sheet rune management, but also in the `Invoke Runes` menu

## 0.1.0 - Alpha

- Alpha release cause I figured it is in a usable enough state atm
- `Features`
  - `Etch & Trace Runes`
    - Use the `Etch and Trace Runes` macro to etch and trace runes
    - You must have runesmith runes in your character's inventory
    - Options for applying them to characters are based on who you have targeted
    - The text boxes for `object` and `item` are entirely flavor to just keep track of things
    - Note this will apply a dynamically generated effect to the appropriate actor as well as apply an interior effects of this item to that actor using `grantedItem` rule elements
    - Doing either action sends the appropriate action to chat
  - `Invoke Runes`
    - Use the `Invoke Runes` runes macro to invoke and dispel runes
    - You must have runes that have been `etched` or `traced`
    - `Dispel` - Just an option in the settings to get rid of a rune without invoking it for debug purposes
      - Removes any relevant rune effects
    - `Invoke`
      - Will send a message to chat marking invocation (it grabs the part of the text after Invocation an grabs any relevant traits)
      - Removes any relevant rune effects
  - `Rune Effect Removal`
    - Removing any rune effects will also remove them from the applied runes list (IE the Etched and Traced runes)
  - `Rune Repertoire`
    - Added a container called `Rune Repertoire` to compendium, it only exists just so it's easier to sort runes out of the way
  - `Known Broken`
    - Some of the styling for the dialog affects chat messsages
    - The `Character Sheet` action UI section is just placeholders borrowed from `PF2e Exploit Vulnerability`
