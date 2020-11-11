# Mods Screen
![Mods screen](https://i.imgur.com/yyOmVM2.png)

The Mods screen is the the single function of the mod. The screen displays a list of mods on the left side of the screen, and a description of the selected mod on the right side of the screen. Above the list of mods is a count of how many mods are listed at any given time, and above that is a search bar and filter options toggle button (see [Filtering](https://github.com/TerraformersMC/ModMenu/wiki/Mods-Screen#filtering)).

Each mod entry in the list displays the mod's icon, name, and a trimmed description of the mod. When an entry is selected, the right panel shows a more detailed view of the mod. In addition to icon and name, the mod version and authors are listed, as well as a complete, scrollable, description. Below the authors are two buttons, one for the mod's website home page link, and another for the mod's issue tracker. If a mod supports configuration via Mod Menu, an additional Configuration button is visible to the right of the mod name, on the right side of the screen. 

At the bottom of the screen is a button "Open Mods Folder" which opens the mods folder 

## Opening
To open the Mods screen, navigate to either the game's [title screen](https://minecraft.gamepedia.com/Menu_screen#Java_Edition) or [pause menu](https://minecraft.gamepedia.com/Menu_screen#Java_Edition_4) and click on the button labeled "Mods (X Loaded)" where X is the number of mods (excluding libraries and child mods) you have loaded.

The button appears as such on the Title screen:
![Mods button on the title screen](https://i.imgur.com/DgXKuav.png)

## Filtering
![Filtering options](https://i.imgur.com/bE8pGRF.png)

Mod Menu supports a few methods for filtering and sorting the mods list. You can filter the list by the name of the mod, by typing in the search bar. By clicking on the button to the right of the search box, you can sort mods A-Z or Z-A (ascending or descending) and choose whether you want to show or hide library mods, such as [Fabric API](https://www.curseforge.com/minecraft/mc-mods/fabric-api).

## Configuration
![Configuration button](https://i.imgur.com/65ulYJj.png)

Mod Menu has an API for developers to enable a Configuration button inside their entry in the Mods screen.

> Tip: To quickly view which mods are configurable, type "config" in the search bar!

If you are a developer and are looking to add Mod Menu configuration support, [check out the API documentation](https://github.com/TerraformersMC/ModMenu/wiki/API).

## Drag-n-drop mod installation

Much like the Resource and Data Pack screens, the Mods screen also supports drag-n-drop installation. Drag a .jar file on your cursor into the Minecraft window while the Mods screen is open, and the mod will automatically be installed in your mods folder. **Do note, that you will need to restart your game in order for the mods to be loaded, since mod loading only occurs on launch.**