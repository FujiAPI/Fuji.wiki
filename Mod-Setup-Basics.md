This page explains how to set up a mod for Celeste 64 using Fuji.

Mods are stored in the game's `Mods` directory.

To set up a new mod, create a folder in the Mods folder. Name it something unique. Generally, something like `YourName_YourModName` works best. From here on out, "your mod folder" will refer to the folder you've created

Fuji allows you to load custom assets, as long as they're in the correct place. The following folders are supported:
- `Audio`
- `Faces` for character expressions
- `Fonts`
- `Maps` for your map files
- `Models` for custom models
- `Shaders`
- `Sprites`
- `Textures`

Additionally, Fuji will take care of importing custom dialogue and levels via the `Dialog.json` and `Levels.json` files. These are explained in their respective wiki pages.

# Preparing your mod for release
You may zip your mod in order to send it to others. To do this, go to your mod folder, select everything inside, right click, select "Send to", and click "Zip folder".

You can then upload the resulting zip folder. Users will put this folder in their game's `Mods` directory to install your mod.

> [!WARNING]
> Ensure your mod zip is structured properly. It should be `mod.zip/textures`, `mod.zip/maps` etc. Not `mod.zip/mod/maps`.