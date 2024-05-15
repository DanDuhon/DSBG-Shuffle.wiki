Work In Progress!

In this tab you can generate behavior variants for enemies, invaders, and bosses.

![image](https://github.com/DanDuhon/DSBG-Shuffle/assets/49920618/0a9dec9d-c635-4dee-b857-d224cafc08e3)

Difficulty modifier

# Variant List (top pane)
This is where variants are generated.  They are organized by type: Enemies, Invaders & Explorers Mimics, Mini Bosses, Main Bosses, and Mega bosses.  Only enemies that are from enabled expansions/sets in the settings will be shown here.  Selecting an enemy will display the data or behavior card that was selected in the area to the right of the pane.  Much like with encounters, you can click on the card or the selected row again to see a different variant, if one exists for the difficulty modifier that's been applied.  The second column shows the current modifier value applied, and the last column shows the maximum modifier value that exists.

## Buttons (top pane)
### Difficulty Modifier
In the box you can enter a number (maximum of 5 digits).  This represents how much more difficult the behavior will be if it is applied, as a percent.  If you enter 50 and apply it, the selected behavior(s) will be changed to be 50% more difficult than the base behavior(s).  These numbers are based on the same calculations I use to score regular enemies and swap them out in encounters.
### Apply Modifier
This takes the modifier value in the Difficulty Modifier box and applies it to the selected item in the list and all child items.  The modifier is rounded up to the nearest 20% that has at least one variant.  If the current modifier ends up being lower than the number you entered, that means the current modifier is the maximum for that behavior.

# Locked Variants (bottom pane)
This is where variants that have been locked are stored.  They are organized the same way as the Variant List but these entries are frozen so they won't change, similar to the Campaign tab for encounters.

## Buttons

# Difficulty Reference
This section is intended to help you out in figuring out what the numbers mean.

## Reference Tables
These tables tell you for each enemy what modifier it needs to be roughly equivalent to other enemies.  For example, if you want Hollow Soldiers to be the difficulty of a Silver Knight Swordsman, enter 640, 700, 760, or 840 for 1, 2, 3, or 4 characters, respectively, into the Difficulty Modifier box.  The numbers are split by a slash and represent the number of characters (1 character difficulty mod/2/3/4) since enemies that do node attacks have higher damage potential with more characters.  Blank cells mean the enemy in that column is stronger than the enemy in the row.  There's also one giant table at the bottom in case you want to compare across everything (I just think it's too large to navigate nicely).

### The Sunless City & Dark Souls The Board Game (v1 core set)
|| Crossbow Hollow | Hollow Soldier | Large Hollow Soldier | Mimic | Sentinel | Silver Knight Greatbowman | Silver Knight Swordsman |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Crossbow Hollow |  | 40/40/40/40 | 660/720/780/860 | 3060/3060/3060/3060 | 3700/4000/4280/4660 | 160/180/200/220 | 880/940/1020/1120 |
| Hollow Soldier |  |  | 480/540/580/620 | 2320/2320/2320/2320 | 2820/3040/3260/3540 | 100/120/120/140 | 640/700/760/840 |
| Large Hollow Soldier |  |  |  | 320/300/260/240 | 400/400/400/400 |  | 40/40/40/40 |
| Sentinel |  |  |  |  |  |  |  |
| Silver Knight Greatbowman |  |  | 220/220/220/220 | 1180/1080/1000/920 | 1440/1440/1440/1440 |  | 300/300/300/300 |
| Silver Knight Swordsman |  |  |  | 240/200/180/160 | 300/300/300/300 |  |  |
| Mimic |  |  |  |  | 20/40/40/60 |  |  |

### All enemies
|  | Alonne Bow Knight | Alonne Knight Captain | Alonne Sword Knight | Black Hollow Mage | Bonewheel Skeleton | Crossbow Hollow | Crow Demon | Demonic Foliage | Engorged Zombie | Falchion Skeleton | Firebomb Hollow | Giant Skeleton Archer | Giant Skeleton Soldier | Hollow Soldier | Ironclad Soldier | Large Hollow Soldier | Mushroom Child | Mushroom Parent | Necromancer | Phalanx | Phalanx Hollow | Plow Scarecrow | Sentinel | Shears Scarecrow | Silver Knight Greatbowman | Silver Knight Spearman | Silver Knight Swordsman | Skeleton Archer | Skeleton Beast | Skeleton Soldier | Snow Rat | Stone Guardian | Stone Knight | Mimic |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Alonne Bow Knight |  | 260/260/260/260 | 20/20/20/20 | 480/480/480/480 | 180/200/220/260 |  | 1020/1100/1200/1300 |  |  |  |  | 380/380/400/400 | 120/120/120/120 |  | 1520/1660/1780/1940 | 60/80/80/100 | 40/40/40/40 | 560/600/660/720 | 160/180/200/220 | 140/140/160/160 | 560/600/660/720 | 160/180/200/220 | 140/140/160/160 |  |  | 680/740/820/880 |  |  | 140/140/140/140 | 100/120/140/160 |  | 1220/1320/1420/1540 |  | 20/20/20/20 | 540/580/620/680 | 320/320/320/320 | 560/560/560/560 |
| Alonne Knight Captain |  |  |  | 60/60/60/60 |  |  | 220/240/260/300 |  |  |  |  | 40/40/40/40 |  |  | 360/400/420/480 |  |  | 80/100/120/140 |  |  |  |  |  | 120/140/160/180 |  |  |  |  |  | 280/300/320/360 |  |  | 80/100/100/120 | 120/120/120/120 |
| Alonne Sword Knight |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Black Hollow Mage |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Bonewheel Skeleton |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Crossbow Hollow |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Crow Demon |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Demonic Foliage |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Engorged Zombie |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Falchion Skeleton |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Firebomb Hollow |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Giant Skeleton Archer |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Giant Skeleton Soldier |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Hollow Soldier |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Ironclad Soldier |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Large Hollow Soldier |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Mimic |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Mushroom Child |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Mushroom Parent |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Necromancer |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Phalanx |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Phalanx Hollow |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Plow Scarecrow |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Sentinel |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Shears Scarecrow |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Silver Knight Greatbowman |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Silver Knight Spearman |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Silver Knight Swordsman |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Skeleton Archer |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Skeleton Beast |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Skeleton Soldier |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Snow Rat |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Stone Guardian |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Stone Knight |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |