In this tab you can generate behavior variants for enemies, invaders, and bosses.

![image](https://github.com/DanDuhon/DSBG-Shuffle/assets/49920618/cbb81927-b29c-4016-aca0-cd00cd7dc595)

Variants can have higher health, armor, resist, damage, dodge difficulty, repeat, cause up to 2 conditions, and can do magic or physical damage.

There are some things that don't change:
* Threat level
* Range
* Movement (with the sort-of exception of repeat)
* Target

I felt that it was important for those aspects of enemy behavior to stay the same so you can have reasonable expectations about how an enemy acts.

The original idea behind this was to be able to do a build-your-own NG+ (and beyond).  Here are some other ways you could use this:
* Buff some weaker enemies/bosses for regular games (looking at you, Pursuer).
* Build mini behavior decks for regular enemies.
* Instead of a full NG+, you could build max level characters with any gear you want and do a boss rush, seeing how high you can push boss difficulty and still win.

This is going to take some experimentation.  This is all based on my calculations for enemy difficulty and while I like how it works I'm not going to pretend like my numbers perfectly represent how difficult an enemy, invader, or boss is.  +100% should effectively be twice as hard, and that does mean that the calculated difficulty is double the original, but it may not feel like that at the table.  But you can use the numbers as a starting point and make adjustments from there.

# Variant List (top pane)
This is where variants are generated.  They are organized by type: Enemies, Invaders & Explorers Mimics, Mini Bosses, Main Bosses, and Mega bosses.  Only enemies that are from enabled expansions/sets in the settings will be shown here.  Selecting an enemy will display the data or behavior card that was selected in the area to the right of the pane.  Much like with encounters, you can click on the card or the selected row again to see a different variant, if one exists for the difficulty modifier that's been applied.  The second column shows the current modifier value applied, and the last column shows the maximum modifier value that exists.

## Difficulty Modifier text box
In the box you can enter a number (maximum of 5 digits).  This represents how much more difficult the behavior will be if it is applied, as a percent.  If you enter 50 and apply it, the selected behavior(s) will be changed to be 50% more difficult than the base behavior(s).  These numbers are based on the same calculations I use to score regular enemies and swap them out in encounters.

## Buttons (top pane)
### Apply Modifier
This takes the modifier value in the Difficulty Modifier box and applies it to the selected item in the list and all child items.  The modifier is rounded up to the nearest 10% that has at least one variant.  If the number in the current modifier column ends up being lower than the number you entered, that means the current modifier is the maximum for that behavior.
### Lock Variant
This button saves the current variant in the bottom pane.  This is similar to adding an encounter to a campaign in the sense that the variant in the bottom pane won't be able to be changed.  Which variants are saved depends on what is selected.  All child items to the selection will also be saved, if there are any, so you can save all enemies at once if you want.

# Locked Variants (bottom pane)
This is where variants that have been locked are stored.  They are organized the same way as the Variant List but these entries are frozen so they won't change, similar to the Campaign tab for encounters.

## Buttons
### Remove Variant(s)
Removes the selected variant (and all child items) in the bottom pane.
### Save Variants
Saves all locked variants to a JSON file that can be loaded later.
### Load Variants
Loads variants from a saved JSON file.
### Images to PDF
This will save all locked variants to a PDF file so you can print them out.  The layout is fairly efficient and should work for both US Letter and A4 size paper.  The data cards for Ornstein & Smough will always appear on its own page.
### Summary to File
Writes a text summary of what all locked variants are so if you don't want to print the card images, you could reference the summary instead.

# FAQ
### Why does [boss] only go up to [max difficulty]?
There are two types of modifications for a behavior: ones that go on the data card and ones that go on the behavior card.  On the data card you have things like health, armor, and resist.  The rest go on the behavior card.  In order to avoid having health/armor/resist changing based on the behavior, variants are grouped by those modifications, then put into their 10% difficulty increase buckets.  That's the primary reason.

### The Pursuer's 0 dodge cards have 1 dodge instead, why?
The way I calculate enemy difficulty uses v2 rules so those 0 dodge attacks are basically not attacks since you don't even have to use stamina to dodge in v2 unless you move a node.  The difficulty of a 0 dodge attack would be.. 0, meaning I'd have no baseline with which to compare the variants.  Yes, there are items out there that prevent you from dodging at all, but the math just doesn't make sense (going from 0 dodge to 1 dodge would be an enormous damage increase).  I assume that if SFG ever rereleases The Pursuer using v2 rules, he either won't have 0 dodge attacks or they'll force you to use stamina to dodge.  If that happens I'll make the change, but for now nobody is going to have 0 dodge attacks.

# Difficulty Reference
This section is intended to help you out in figuring out what the numbers mean.

## Reference Tables
These tables tell you for each enemy what modifier it needs to be roughly equivalent to other enemies.  The numbers are what modifier to apply to the enemy in the row to be roughly equivalent in difficulty to the enemy in the column.  For example, if you want Hollow Soldiers to be the difficulty of a Silver Knight Swordsman, enter 640, 700, 760, or 840 for 1, 2, 3, or 4 characters, respectively, into the Difficulty Modifier box.  The numbers are split by a slash and represent the number of characters (1 character/2/3/4) since enemies that do node attacks have higher damage potential with more characters.  Blank cells mean the enemy in that row is stronger than the enemy in the column.  A spreadsheet that contains all enemies can be found [on Google Docs](https://docs.google.com/spreadsheets/d/13ttdxkfifLajoO3FrBB6Pnyq6TgsQ3gRh_4o7mbTphY/edit?usp=sharing) (it's just too big to nicely use here).

### The Sunless City & Dark Souls The Board Game (v1 core set)
|  | Crossbow Hollow | Hollow Soldier | Large Hollow Soldier | Mimic | Sentinel | Silver Knight Greatbowman | Silver Knight Swordsman |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Crossbow Hollow |  | 40/40/40/40 | 660/720/770/850 | 3050/3050/3050/3050 | 3700/3990/4280/4660 | 150/170/190/210 | 870/940/1020/1110 | 
| Hollow Soldier |  |  | 480/530/570/620 | 2320/2320/2320/2320 | 2810/3030/3260/3530 | 90/110/120/140 | 640/700/760/830 | 
| Large Hollow Soldier |  |  |  | 320/290/260/230 | 400/400/400/400 |  | 30/30/30/30 | 
| Mimic |  |  |  |  | 20/30/40/50 |  |  | 
| Sentinel |  |  |  |  |  |  |  | 
| Silver Knight Greatbowman |  |  | 210/210/210/210 | 1170/1080/1000/910 | 1430/1430/1430/1430 |  | 290/290/290/290 | 
| Silver Knight Swordsman |  |  |  | 230/200/180/160 | 290/290/290/290 |  |  | 

### Painted World of Ariamis
|  | Bonewheel Skeleton | Crow Demon | Engorged Zombie | Phalanx Hollow | Phalanx | Snow Rat |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Bonewheel Skeleton |  | 300/300/300/300 |  |  |  |  | 
| Crow Demon |  |  |  |  |  |  | 
| Engorged Zombie | 550/600/650/710 | 2490/2700/2890/3140 |  | 430/460/480/510 |  | 140/140/140/140 | 
| Phalanx Hollow | 820/890/970/1050 | 3590/3880/4160/4520 | 40/40/40/40 | 660/690/730/770 |  | 240/240/240/240 | 
| Phalanx | 100/100/100/100 | 710/710/710/710 |  |  |  |  | 
| Snow Rat | 170/190/210/240 | 990/1070/1160/1260 |  | 120/130/140/160 |  |  | 

### Tomb of Giants
|  | Giant Skeleton Archer | Giant Skeleton Soldier | Necromancer | Skeleton Archer | Skeleton Beast | Skeleton Soldier |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Giant Skeleton Archer |  |  |  |  | 170/190/210/230 |  | 
| Giant Skeleton Soldier | 130/130/130/130 |  | 30/40/40/50 |  | 530/580/620/670 |  | 
| Necromancer | 720/660/620/570 |  |  |  | 2130/2130/2130/2130 |  | 
| Skeleton Archer | 1040/1040/1050/1060 | 390/390/400/400 | 500/550/590/650 |  | 3010/3240/3510/3780 | 50/70/80/90 | 
| Skeleton Beast |  |  |  |  |  |  | 
| Skeleton Soldier | 640/590/550/500 | 220/200/180/160 | 290/290/290/290 |  | 1910/1910/1910/1910 |  | 

### Darkroot
|  | Demonic Foliage | Mushroom Child | Mushroom Parent | Plow Scarecrow | Shears Scarecrow | Stone Guardian | Stone Knight |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Demonic Foliage |  | 60/60/60/60 | 640/690/750/820 | 10/10/10/10 |  | 610/670/720/790 | 380/380/380/380 | 
| Mushroom Child |  |  | 380/410/450/500 |  |  | 360/400/430/480 | 210/210/210/210 | 
| Mushroom Parent |  |  |  |  |  |  |  | 
| Plow Scarecrow |  | 40/40/40/40 | 560/610/660/720 |  |  | 530/580/630/690 | 330/330/330/330 | 
| Shears Scarecrow | 20/10/10 | 80/70/60/50 | 770/770/770/770 | 30/20/20/10 |  | 740/740/740/740 | 470/430/390/360 | 
| Stone Guardian |  |  | 10/10/10/10 |  |  |  |  | 
| Stone Knight |  |  | 50/70/80/90 |  |  | 50/60/70/90 |  | 

### Iron Keep
|  | Alonne Bow Knight | Alonne Knight Captain | Alonne Sword Knight | Ironclad Soldier |
| :---: | :---: | :---: | :---: | :---: |
| Alonne Bow Knight |  | 260/260/260/260 | 10/10/10/10 | 1520/1650/1780/1930 | 
| Alonne Knight Captain |  |  |  | 350/390/420/470 | 
| Alonne Sword Knight |  | 260/260/260/260 |  | 1510/1640/1760/1920 | 
| Ironclad Soldier |  |  |  |  | 