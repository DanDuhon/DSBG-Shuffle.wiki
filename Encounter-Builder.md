This tab allows you to create encounters without learning a more powerful tool such as Photoshop, Gimp, or Affinity Publisher.  To be clear, any of those tools are better for making encounter cards than this tool (and templates exist for creating DSBG encounter cards), but this tool should be able to do most of what you need in perhaps a simpler format.

Custom encounters will show up in your [settings](https://github.com/DanDuhon/DSBG-Shuffle/wiki/Settings) menu so the set can be toggled on or off.  When toggled on, encounters in that set will be displayed in the [Encounters tab](https://github.com/DanDuhon/DSBG-Shuffle/wiki/Encounters) and can be chosen as a random encounter of the appropriate level.

![image](https://github.com/user-attachments/assets/5e1c1707-d95d-4c4b-8eba-09316a495ad4)

## Legacy Support
This feature has undergone a bunch of changes since it was initially released.  Custom encounters created in earlier versions of the app may not be compatible with the current version.  I'm sorry about that, but the incompatibility was caused by issues in the earlier versions that have since been fixed.  You can try editing the JSON file to get it to import, but you may just have to redo it.  Feel free to contact me about it because some of it may be salvageable.

## Adding Custom Encounters
You can add custom encounters without creating them yourself.  Put them in the lib\dsbg_shuffle_custom_encounters folder.  Custom encounters will be automatically detected when the app opens.  The only thing you have to do is ensure that the file is appropriately named.  The naming convention is [set name]_[encounter name]_[encounter level].jpg.  For example: `My Set_Scary Encounter_3.jpg`.  That file will be read when the app opens.  The set will be added to the settings so you can toggle it on and off.  When the set is enabled in the settings, it will show up in the encounters treeview.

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

![image](https://github.com/user-attachments/assets/5aa04408-e370-4820-9c6c-0a843ca75218)

### New Encounter
Sets all fields back to their default value (usually blank), except for custom icons.  Custom icons will have to be removed manually (I decided this was less of a pain than recreating them).
### Apply Changes
Recreate the encounter card image using all the current entries.  I know this is kind of a pain but I didn't want to recreate the image literally every time you hit a key.
### Load Encounter
Load an encounter file.  This has some validation around it so you likely can't import random files.
### Save Encounter
Saves the current encounter.  Custom encounters are saved in the lib/dsbg_shuffle_custom_encounters folder as the encounter name.  It _does not_ ask if you want to overwrite a duplicate file name so please be careful with your naming.  After saving, the time the save occurred is displayed under the button.  Custom icons that were not saved or do not have a position are not saved with the encounter.  Both the encounter data file (.json) and the card image (.jpg) are saved here.  Only the .jpg file needs to be present for the custom encounter to show up in the [Encounters tab](https://github.com/DanDuhon/DSBG-Shuffle/wiki/Encounters).
### Set Name
This is the name of the set (or expansion, if you prefer) this encounter will be grouped under in the [Encounters tab](https://github.com/DanDuhon/DSBG-Shuffle/wiki/Encounters).
### Empty Set Icon
This checkbox determines whether an empty set icon is placed in the upper left of the card, in case you only want your custom icon to be the inside part and not the whole circle.
### Encounter Name
The name of this encounter.  This will be what appears in the encounter list and the name used to save the encounter files.  
### Encounter Level
The level of the encounter.  Possible values are 1-4.
### Number of Tiles
The number of tiles in this encounter.  Possible values are 1-3.
### Flavor Text
The description of the encounter that can be read to provide some setting for the encounter.
### Objective
How to successfully complete the encounter.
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
### Tile Layout
This is a dropdown menu that will show the tiles in the chosen configuration.  The configurations listed depends on the Encounter Level and Number of Tiles chosen.  This menu is searchable so you can type something in and the list will filter to items that contain what you typed in.

## Middle Section - Tile and row-specific settings
This covers everything between the first horizontal line and the second horizontal line.  Fields are specific to a tile and row.  Which items are shown are determined by the Number of Tiles selected, as well as the Encounter Level and Tile Layout for the larger level 4 encounter tiles.

![image](https://github.com/user-attachments/assets/ac2396db-7775-4e81-b099-f1aa4287e557)

### Traps
Whether this current tile has traps.
### Starting Tile
Whether the current tile is the starting tile.
### Starting Nodes
Which set of nodes are the starting nodes.  Only takes effect if the current tile is marked as the starting tile.
### Enemies Row
Three dropdown menus, one for each enemy in the row.  These menus are searchable so you can type something in and the list will filter to items that contain what you typed in.
### Terrain
One dropdown menu for which terrain element is in this space.  This menu are searchable so you can type something in and the list will filter to items that contain what you typed in.

## Bottom Section - Custom Icons
This covers everything below the second horizontal line.  This section is for importing custom icons.  Custom icons can be imported for display in custom encounters.  Custom icons that are enabled are saved with the encounter.  Icons that are imported are saved in lib/dsbg_shuffle_custom_icon_images.  So if you want to share the editable encounter with people, you'll need to provide the custom icons too.  They are saved as [Icon Name]_[Icon size code].png.

It is up to you to provide an image that doesn't have a background if that's what you want.  An easy and free way to do that is to use [GIMP](https://www.gimp.org/), just google how to do it.

Icons used elsewhere in the app (e.g. conditions) can be found in the lib\dsbg_shuffle_images\icons folder.

![image](https://github.com/user-attachments/assets/64cc118d-3e3b-4847-9aad-97583f1104e6)

### Custom Icons
A dropdown menu of saved icons associated with this encounter.  The selected icon's data will be displayed.

### Delete Icon
Deletes the current icon from the list of saved icons.  Does not delete the image in lib/dsbg_shuffle_custom_icon_images.
### Icon Name
The name of the icon.
### Save Icon
This saves the icon's data, adds it to the Custom Icons dropdown menu, and associates it with this encounter.  Icons that are saved and have position data are saved as part of the encounter.  The time the icon was saved is displayed to the right of the button after it has been saved.  Saving a custom icon also applies all other changes to the encounter.
### Icon Size
A dropdown menu listing the size options:
* Enemy/Terrain - Used in the section of enemy and terrain icons.
* Text - Good for using symbols instead of words, like Push or Bleed, in text fields.
* Set Icon - Larger size that could be used for a set icon.
### Choose Image
This will ask you to pick an image to use for the icon and shrink it down to the appropriate size.
### Position
There are two boxes here, x and y.  Enter the coordinates for where the upper left corner of the icon will be placed.  As it says to the right of the text boxes, x is an integer between 0 and 400 and y is an integer between 0 and 685.  Both numbers will have to be entered and the icon will have to be saved to be associated with the encounter (and thus saved along with it).