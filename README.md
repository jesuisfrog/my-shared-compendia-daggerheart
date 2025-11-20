# My Shared Compendia

A Foundry VTT module to share Data between worlds via compendia.

## Installation

1. Go to the Add-on Modules tab within the FoundryVTT Configuration and Setup page.
2. Click the `Install Module` button.
3. Paste the Module's [Manifest URL](https://github.com/jesuisfrog/my-shared-compendia-daggerheart/releases/download/v1.0.0/module.json)
   into the `Manifest URL` field.
4. Click the `Install` button.

| WARNING: If you update this module, FoundryVTT will erase your compendia. |
| ------------------------------------------------------------------------- |

### Preventing Module Update

- Option 1 (easier): Locking your module:
  1. Go to the Add-on Modules tab within the FoundryVTT Configuration and Setup page.
  2. Find this module (My Shared Compendia) in the list, and click the padlock icon.
     - Unlocked:  
       ![unlocked-module](resources/images/unlocked-module.webp)
     - Locked:  
       ![locked-module](resources/images/locked-module.webp)
- Option 2: Updating your `module.json` file:
  1. Go to the Module's installation folder within foundry (`~/Data/modules/my-shared-compendia-daggerheart`) and update the `module.json` file.
  2. Remove lines 151-152 (`download` and `manifest`) and save the file.
  3. Restart Foundry to reload the module.

### Unlock your Compendia!

_Remember_ that you need to unlock your compendia to be able to add things to them.

## Default Setup

This module comes with 9 Default compendia:

- Actors
- Adversaries
- Character Options
- Environments
- Items
- Journal Entries
- Macros
- Roll Tables
- Scenes

## Customize

To change the default setup, edit the `module.json` file. All compendia are defined within the "packs" attribute beginning with line 15. Update the `packFolders` section starting at line 134 to keep your new additions within the pre-made Compendium folder.

For example:

```json
{
  "packs": [
    {
      "name": "actors",
      "system": "daggerheart",
      "label": "Actors (shared)",
      "path": "./packs/actors.db",
      "module": "my-shared-compendia-daggerheart",
      "type": "Actor",
      "ownership": {
        "PLAYER": "OBSERVER",
        "ASSISTANT": "OWNER"
      },
      "flags": {}
    },
    {
      "name": "my-custom-items",
      "system": "daggerheart",
      "label": "My Custom Items",
      "path": "./packs/mycustomitems.db",
      "module": "my-shared-compendia-daggerheart",
      "type": "Item",
      "ownership": {
        "PLAYER": "OBSERVER",
        "ASSISTANT": "OWNER"
      },
      "flags": {}
    }
  ]
}
```

## Dependencies

- [Daggerheart System by Foundryborne](https://github.com/Foundryborne/daggerheart) is required.
