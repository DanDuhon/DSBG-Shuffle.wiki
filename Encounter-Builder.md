This tab allows you to create encounters without learning a more powerful tool such as Photoshop, Gimp, or Affinity Publisher.  To be clear, any of those tools are better for making encounter cards than this tool (and templates exist for creating DSBG encounter cards), but this tool should be able to do most of what you need in perhaps a simpler format.

Custom encounters will show up in your [settings](https://github.com/DanDuhon/DSBG-Shuffle/wiki/Settings) menu so the set can be toggled on or off.  When toggled on, encounters in that set will be displayed in the [Encounters tab](https://github.com/DanDuhon/DSBG-Shuffle/wiki/Encounters) and can be chosen as a random encounter of the appropriate level.

![image](https://github.com/user-attachments/assets/73b88e12-9593-471b-9712-30853638aac6)

## Legacy Support
This feature has undergone a bunch of changes since it was initially released.  Custom encounters created in earlier versions of the app may not be compatible with the current version.  I'm sorry about that, but the incompatibility was caused by issues in the earlier versions that have since been fixed.

## Known Issues
An issue I've experienced is with custom icons.  Positions being wrong, coordinates and names not showing up, that sort of thing.  Thus far I've only seen this issue trying to load encounters created in previous versions of the app.  The cleanest way to fix it is to just recreate the encounter from scratch.

## Adding Custom Encounters
You can add custom encounters without creating them yourself.  Put them in the lib\dsbg_shuffle_custom_encounters folder.  Custom encounters will be automatically detected when the app opens.  The only thing you have to do is ensure that the file is appropriately named.  The naming convention is [set name]_[encounter name]_[encounter level].png.  For example: `My Set_Scary Encounter_3.png`.  That file will be read when the app opens.  The set will be added to the settings so you can toggle it on and off.  When the set is enabled in the settings, it will show up in the encounters treeview.

## Things To Be Aware Of
There is not much validation being done here.  Below is an incomplete list of potential problems.
* You can make text that is too long for the space it goes into.
* You can have a mismatch between the selected number of tiles and the selected tile layout if you try.
* There's nothing stopping you from putting too many of any enemy in the encounter.  Six Sentinels on one tile?  It'll let you do that.
* Enemies cannot be shuffled in custom encounters.  The process that generates those alternative enemies is run outside of this app and can take hours depending on the size of the encounter so it will never be part of this app.
* Custom encounters completely disregard settings for disabled sets/enemies.
* There are no tool tips for keywords or icons in custom encounters.
* You can load a campaign that contains a custom encounter whose set has been disabled in the settings.
* Multiple tiles can be marked as the starting tile, and starting nodes can be specified on multiple tiles if they are marked as starting tiles.

## Top Section
This covers anything up to the first horizontal line.

![image](https://github.com/user-attachments/assets/d96ec20f-ab3a-4819-90d5-16aa0ed555b3)

### New Encounter
Sets all fields back to their default value (usually blank), except for custom icons.  Custom icons will have to be removed manually (I decided this was less of a pain than recreating them).
### Delete Encounter
Deletes the selected encounter.  If the item you deleted was the last in its category, the category will be deleted as well.
### Save Encounter
Saves the current encounter.  Custom encounters are saved in the lib/dsbg_shuffle_custom_encounters folder as the encounter name.  It _does not_ ask if you want to overwrite a duplicate file name so please be careful with your naming.  After saving, the time the save occurred is displayed under the button.  Custom icons that were not saved or do not have a position are not saved with the encounter.  Both the encounter data file (.json) and the card image (.png) are saved here.  Only the .pngfile needs to be present for the custom encounter to show up in the [Encounters tab](https://github.com/DanDuhon/DSBG-Shuffle/wiki/Encounters).

## Encounter Data Section
### Set Name
This is the name of the set (or expansion, if you prefer) this encounter will be grouped under in the [Encounters tab](https://github.com/DanDuhon/DSBG-Shuffle/wiki/Encounters).
### Empty Set Icon
This checkbox determines whether an empty set icon is placed in the upper left of the card, in case you only want your custom icon to be the inside part and not the whole circle.
### Encounter Name
The name of this encounter.  This will be what appears in the encounter list and the name used to save the encounter files.  
### Encounter Level
The level of the encounter.
### Flavor Text
The description of the encounter that can be read to provide some setting for the encounter.
### Objective
How to successfully complete the encounter.

## Rewards/Special Rules
### Souls Reward Per Player
This adds the "per player" icon to the rewards section (if there is text in the Souls Reward box) and shifts the text over to accommodate it.
### Shortcut Reward
Adds the "**Shortcut**" reward (in bold) to the rewards.
### Souls Reward
Adds "**Souls:**" (in bold) and whatever text is entered to the rewards section.
### Search Reward
Adds "**Search:**" (in bold) and whatever text is entered to the rewards section.
### Draw Reward
Adds "**Draw:**" (in bold) and whatever text is entered to the rewards section.
### Trial Reward
Adds "**Trial:**" (in bold) and whatever text is entered to the rewards section.
### Keywords
Adds text entered here in bold and italics to the Special Rules section.
### Special Rules
Adds text entered here to the Special Rules section (offset as needed for Keywords).

## Number of Tiles and Tile Layout

![image](https://github.com/user-attachments/assets/9de767fd-70ee-4f75-83a0-b56a91ca9ca4)

### Number of Tiles
The number of tiles in this encounter.
### Tile Layout
This is a dropdown menu that will show the tiles in the chosen configuration.  The configurations listed depends on the Encounter Level and Number of Tiles chosen.

## Tiles 1-3

![image](https://github.com/user-attachments/assets/cde05f9a-3338-43e0-be75-03f1b43395d3)

### Enemies
Three dropdown menus, one for each enemy in the row.  These menus are searchable so you can type something in and the list will filter to items that contain what you typed in.
### Terrain
One dropdown menu for which terrain element is in this space.  This menu are searchable so you can type something in and the list will filter to items that contain what you typed in.
### Traps
Whether this current tile has traps.
### Starting Tile
Whether the current tile is the starting tile.
### Starting Nodes
Which set of nodes are the starting nodes.  Only visible if the current tile is marked as the starting tile.

## Custom Icons
This section is for using custom icons.  Custom icons can be imported for display in custom encounters.  Custom icons that are enabled are saved with the encounter.  Icons that are imported are saved in lib/dsbg_shuffle_custom_icon_images.

![image](https://github.com/user-attachments/assets/573f3f1f-df43-4537-8d52-abf038e9d3c1)

![image](https://github.com/user-attachments/assets/6bdd2cab-7fce-47a2-aa1c-3b71741caf2e)

It is up to you to provide an image that doesn't have a background if that's what you want.  An easy and free way to do that is to use [GIMP](https://www.gimp.org/), just google how to do it.

The treeview lists icons that are always available, as well as icons you've saved.

### Add to Encounter
Adds the currently selected icon to this encounter.
### Delete Icon
Deletes the current icon from the list of saved icons.
### Icon Name
The name of the icon.
### Choose Image
This will ask you to pick an image to use for the icon and shrink it down to the appropriate size.
### Save Icon
This saves the icon's data, adds it to the Custom Icons dropdown menu, and associates it with this encounter.  Icons that are saved and have position data are saved as part of the encounter.  The time the icon was saved is displayed to the right of the button after it has been saved.  Saving a custom icon also applies all other changes to the encounter.
### Icon Size
Icon size options:
* Text - Good for using symbols instead of words, like Push or Bleed, in text fields.
* Enemy/Terrain - Used in the section of enemy and terrain icons.
* Set Icon - Larger size that could be used for a set icon.

## Icons added to the encounter

![image](https://github.com/user-attachments/assets/3ad9bd22-f834-44c1-b944-fc177273aa34)

Each icon has its own section, with an area where you can see the icon.  Icons that are missing either the x or y coordinate will not be saved with the encounter.

### Untitled text box
This is a note for your purposes, defaulting to the icon name.  Perhaps useful for reminding yourself of the position of this icon or something.
### x and y
These are the coordinates of the upper left corner of the icon image.
### Click Position
Flip this switch on if you want to position this icon with a click.  Remember that it will put the top left corner of the image where you click.
### Remove Icon
Removes the icon from the encounter.