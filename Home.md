Welcome to the [MCM Extender](https://www.nexusmods.com/newvegas/mods/93642) wiki!

The [Mod Configuration Menu](https://www.nexusmods.com/newvegas/mods/42507) (MCM) is a popular framework that provides a central control panel for mods in Fallout: New Vegas. Traditionally, creating these menus required complex scripting and was limited to plugin-based mods (ESM/ESP).

These menus were limited to plugin based mods (ESM/ESP) and required the author to set up a complex script to build and enable interaction with their menu. 

MCM Extender solves these issues by introducing a powerful JSON framework that streamlines menu creation, enabling any mod type to include a feature-rich MCM without writing a single script.

The framework supports the full MCM feature set, and can automatically manage:
* Saving settings to INIs
* Updating in-game variables (Quest, Aux, etc.)
* Running script functions
* Sending events to your mod

The documentation and project itself are heavily inspired by the great work done on [Fallout 4 MCM](https://github.com/Neanka/MCM_0.1_AS3/wiki) and [MCM Helper](https://github.com/Exit-9B/MCM-Helper/wiki).

# Folder Structure

All MCM Extender menus are defined in the `Data\MCM\` directory.

```
Data/
└── MCM/
    ├── YourCustomMenu.json        (Required) Menu Layout
    ├── SomeOtherMod.json
    └── Translations/
        └── YourCustomMenu.ini     (Optional) Menu Translations for YourCustomMenu
```

# Getting Started
To learn how to create a menu, see the  [JSON Structure Guide](https://github.com/Stentorious/MCMExtender/wiki/JSON-Structure-Guide).