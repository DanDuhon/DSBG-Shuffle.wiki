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
These tables tell you for each enemy what modifier it needs to be roughly equivalent to other enemies.  The numbers are what modifier to apply to the enemy in the row to be roughly equivalent in difficulty to the enemy in the column.  For example, if you want Hollow Soldiers to be the difficulty of a Silver Knight Swordsman, enter 640, 700, 760, or 840 for 1, 2, 3, or 4 characters, respectively, into the Difficulty Modifier box.  The numbers are split by a slash and represent the number of characters (1 character/2/3/4) since enemies that do node attacks have higher damage potential with more characters.  Blank cells mean the enemy in that row is stronger than the enemy in the column.  There's one giant table at the bottom in case you want to compare across everything (I just think it's too large to navigate nicely).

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
| Demonic Foliage |  | 60/60/60/60 | 640/690/750/820 | 10/10/10/10 | /10 | 610/670/720/790 | 380/380/380/380 | 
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

### All enemies
|  | Alonne Bow Knight | Alonne Knight Captain | Alonne Sword Knight | Black Hollow Mage | Bonewheel Skeleton | Crossbow Hollow | Crow Demon | Demonic Foliage | Engorged Zombie | Falchion Skeleton | Firebomb Hollow | Giant Skeleton Archer | Giant Skeleton Soldier | Hollow Soldier | Ironclad Soldier | Large Hollow Soldier | Mimic | Mushroom Child | Mushroom Parent | Necromancer | Phalanx Hollow | Phalanx | Plow Scarecrow | Sentinel | Shears Scarecrow | Silver Knight Greatbowman | Silver Knight Spearman | Silver Knight Swordsman | Skeleton Archer | Skeleton Beast | Skeleton Soldier | Snow Rat | Stone Guardian | Stone Knight |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Alonne Bow Knight |  | 260/260/260/260 | 10/10/10/10 | 480/480/480/480 | 180/200/220/250 |  | 1010/1100/1190/1290 |  |  |  |  | 380/380/390/390 | 110/110/110/110 |  | 1520/1650/1780/1930 | 60/70/80/100 | 550/550/550/550 | 40/40/40/40 | 550/600/650/710 | 160/170/190/220 | 130/140/150/160 |  |  | 680/740/810/880 |  |  | 130/130/130/130 | 100/120/130/150 |  | 1210/1310/1410/1540 |  | 10/10/10/10 | 530/570/620/680 | 320/320/320/320 | 
| Alonne Knight Captain |  |  |  | 60/60/60/60 |  |  | 210/240/260/290 |  |  |  |  | 30/40/40/40 |  |  | 350/390/420/470 |  | 80/80/80/80 |  | 80/100/110/130 |  |  |  |  | 120/140/150/170 |  |  |  |  |  | 270/290/320/360 |  |  | 80/90/100/120 | 20/20/20/20 | 
| Alonne Sword Knight |  | 260/260/260/260 |  | 480/480/480/480 | 180/200/220/250 |  | 1010/1090/1180/1280 |  |  |  |  | 380/380/380/390 | 110/110/110/110 |  | 1510/1640/1760/1920 | 60/70/80/90 | 550/550/550/550 | 40/40/40/40 | 540/590/640/710 | 150/170/190/220 | 130/140/150/160 |  |  | 680/740/800/870 |  |  | 130/130/130/130 | 100/120/130/150 |  | 1210/1300/1400/1530 |  | 10/10/10/10 | 520/570/620/680 | 320/320/320/320 | 
| Black Hollow Mage |  |  |  |  |  |  | 90/110/120/140 |  |  |  |  |  |  |  | 180/200/220/250 |  | 10/10/10/10 |  | 10/20/30/40 |  |  |  |  | 30/40/60/70 |  |  |  |  |  | 120/140/160/180 |  |  | 10/20/30/30 |  | 
| Bonewheel Skeleton |  | 30/20/20/10 |  | 110/100/80/70 |  |  | 300/300/300/300 |  |  |  |  | 70/60/50/40 |  |  | 480/480/480/480 |  | 130/120/100/90 |  | 130/130/130/130 |  |  |  |  | 180/180/180/180 |  |  |  |  |  | 370/370/370/370 |  |  | 120/120/120/120 | 50/40/40/20 | 
| Crossbow Hollow | 390/390/390/390 | 1630/1630/1630/1630 | 390/390/390/390 | 2740/2740/2740/2740 | 1250/1360/1460/1590 |  | 5320/5730/6190/6650 | 330/330/330/330 | 110/110/110/110 | 210/210/210/210 | 10/10/20/30 | 2230/2250/2260/2280 | 910/910/920/920 | 40/40/40/40 | 7780/8630/9000/10210 | 660/720/770/850 | 3050/3050/3050/3050 | 560/560/560/560 | 3040/3280/3520/3820 | 1130/1230/1320/1440 | 1010/1060/1110/1180 | 50/50/50/50 | 380/380/380/380 | 3700/3990/4280/4660 | 260/290/320/350 | 150/170/190/210 | 1030/1030/1030/1030 | 870/940/1020/1110 | 110/110/110/110 | 6280/6750/7240/7850 | 220/240/260/290 | 400/400/400/400 | 2930/3170/3400/3690 | 1940/1940/1940/1940 | 
| Crow Demon |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 50/50/50/50 |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 20/20/20/20 |  |  |  |  | 
| Demonic Foliage | 10/10/10/10 | 310/310/310/310 | 10/10/10/10 | 560/560/560/560 | 220/240/270/300 |  | 1170/1260/1360/1480 |  |  |  |  | 450/450/450/460 | 140/140/140/140 |  | 1740/1890/2030/2200 | 80/90/100/120 | 640/640/640/640 | 60/60/60/60 | 640/690/750/820 | 190/210/230/260 | 160/170/180/200 |  | 10/10/10/10 | 790/860/930/1010 | /10 |  | 170/170/170/170 | 130/150/160/180 |  | 1390/1500/1620/1760 |  | 20/20/20/20 | 610/670/720/790 | 380/380/380/380 | 
| Engorged Zombie | 130/130/130/130 | 730/730/730/730 | 140/140/140/140 | 1260/1260/1260/1260 | 550/600/650/710 |  | 2490/2700/2890/3140 | 110/110/110/110 |  | 50/50/50/50 |  | 1020/1020/1030/1040 | 380/390/390/390 |  | 3670/3960/4260/4620 | 260/290/320/350 | 1410/1410/1410/1410 | 220/220/220/220 | 1400/1520/1640/1780 | 490/540/580/640 | 430/460/480/510 |  | 130/130/130/130 | 1720/1860/2000/2170 | 80/90/100/120 | 20/30/40/50 | 440/440/440/440 | 360/400/440/480 |  | 2940/3180/3420/3700 | 50/60/80/90 | 140/140/140/140 | 1350/1470/1580/1720 | 880/880/880/880 | 
| Falchion Skeleton | 60/60/60/60 | 450/450/450/450 | 60/60/60/60 | 810/810/810/810 | 330/370/400/440 |  | 1630/1760/1890/2060 | 40/40/40/40 |  |  |  | 640/650/650/660 | 220/220/230/230 |  | 2420/2610/2810/3060 | 140/160/180/200 | 910/910/910/910 | 110/110/110/110 | 900/980/1060/1150 | 290/330/350/390 | 260/270/290/310 |  | 60/60/60/60 | 1120/1210/1300/1410 | 20/20/30/50 |  | 260/260/260/260 | 210/230/260/290 |  | 1930/2090/2240/2440 | 10/10/20/30 | 60/60/60/60 | 870/950/1020/1110 | 550/550/550/550 | 
| Firebomb Hollow | 380/340/310/280 | 1610/1490/1380/1270 | 380/350/320/290 | 2690/2490/2320/2140 | 1230/1230/1230/1230 |  | 5230/5230/5230/5230 | 320/290/260/240 | 110/90/80/60 | 210/190/170/150 |  | 2190/2040/1920/1780 | 890/820/770/710 | 40/20/20/10 | 7660/7660/7660/7660 | 650/650/650/650 | 3000/2780/2590/2390 | 550/500/460/420 | 3000/3000/2990/3000 | 1110/1110/1110/1110 | 990/960/940/910 | 50/40/30/20 | 370/340/310/280 | 3640/3640/3640/3640 | 260/260/260/260 | 150/150/150/150 | 1020/940/870/790 | 850/850/850/850 | 100/90/80/60 | 6160/6160/6160/6160 | 210/210/210/210 | 390/360/330/290 | 2890/2890/2890/2890 | 1910/1770/1640/1510 | 
| Giant Skeleton Archer |  |  |  | 20/20/20/20 |  |  | 130/150/170/180 |  |  |  |  |  |  |  | 240/260/290/310 |  | 40/30/30/30 |  | 40/50/50/70 |  |  |  |  | 60/70/90/100 |  |  |  |  |  | 170/190/210/230 |  |  | 30/40/50/60 |  | 
| Giant Skeleton Soldier |  | 80/70/70/70 |  | 180/180/180/180 | 40/50/60/60 |  | 440/480/510/560 |  |  |  |  | 130/130/130/130 |  |  | 680/740/790/860 |  | 210/210/210/210 |  | 210/240/260/280 | 30/40/40/50 | 20/20/20/30 |  |  | 280/300/330/360 |  |  | 20/20/20/20 | /10/10/20 |  | 530/580/620/670 |  |  | 200/220/250/270 | 100/100/100/100 | 
| Hollow Soldier | 270/270/270/270 | 1230/1230/1230/1230 | 270/270/270/270 | 2070/2070/2070/2070 | 940/1010/1090/1190 |  | 4080/4420/4700/5080 | 230/230/230/230 | 60/60/60/60 | 140/140/140/140 |  | 1690/1700/1710/1720 | 670/670/680/680 |  | 6100/6400/6950/7640 | 480/530/570/620 | 2320/2320/2320/2320 | 400/400/400/400 | 2320/2490/2680/2900 | 840/920/990/1080 | 750/790/830/880 | 20/20/20/20 | 270/270/270/270 | 2810/3030/3260/3530 | 180/200/220/250 | 90/110/120/140 | 770/770/770/770 | 640/700/760/830 | 60/60/60/60 | 4790/5280/5540/6100 | 140/160/180/200 | 280/280/280/280 | 2220/2410/2580/2800 | 1460/1460/1460/1460 | 
| Ironclad Soldier |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 
| Large Hollow Soldier |  | 130/110/100/80 |  | 280/250/220/200 | 80/80/80/80 |  | 610/610/610/610 |  |  |  |  | 210/190/170/150 | 30/20/20/10 |  | 940/940/940/940 |  | 320/290/260/230 |  | 310/310/310/310 | 60/60/60/60 | 50/50/40/40 |  |  | 400/400/400/400 |  |  | 50/50/30/20 | 30/30/30/30 |  | 740/740/740/740 |  |  | 300/300/300/300 | 170/150/130/120 | 
| Mimic |  |  |  |  |  |  | 70/80/100/110 |  |  |  |  |  |  |  | 150/170/190/210 |  |  |  | /10/20/30 |  |  |  |  | 20/30/40/50 |  |  |  |  |  | 100/120/130/150 |  |  | /10/20/20 |  | 
| Mushroom Child |  | 160/160/160/160 |  | 330/330/330/330 | 110/120/140/160 |  | 720/780/850/920 |  |  |  |  | 250/260/260/260 | 50/50/60/60 |  | 1100/1190/1280/1390 | 20/30/30/40 | 380/380/380/380 |  | 380/410/450/500 | 90/100/120/130 | 70/80/80/90 |  |  | 480/520/560/620 |  |  | 70/70/70/70 | 50/60/70/80 |  | 870/940/1010/1100 |  |  | 360/400/430/480 | 210/210/210/210 | 
| Mushroom Parent |  |  |  |  |  |  | 70/70/70/70 |  |  |  |  |  |  |  | 150/150/150/150 |  | 10 |  |  |  |  |  |  | 20/20/20/20 |  |  |  |  |  | 100/100/100/100 |  |  |  |  | 
| Necromancer |  | 510/470/430/390 |  | 900/820/760/700 | 380/380/380/380 |  | 1800/1800/1800/1800 |  |  |  |  | 720/660/620/570 |  |  | 2670/2670/2670/2670 |  | 1010/930/860/790 |  | 1000/1000/1000/1000 |  |  |  |  | 1230/1230/1230/1230 |  |  |  |  |  | 2130/2130/2130/2130 |  |  | 970/970/970/970 | 620/570/520/470 | 
| Phalanx Hollow | 230/230/230/230 | 1090/1090/1090/1090 | 230/230/230/230 | 1840/1840/1840/1840 | 820/890/970/1050 |  | 3590/3880/4160/4520 | 190/190/190/190 | 40/40/40/40 | 110/110/110/110 |  | 1490/1500/1510/1530 | 590/590/600/600 |  | 5280/5740/6210/6910 | 420/460/500/550 | 2050/2050/2050/2050 | 350/350/350/350 | 2050/2210/2380/2590 | 740/810/870/950 | 660/690/730/770 |  | 230/230/230/230 | 2500/2690/2900/3140 | 150/170/190/210 | 70/80/100/110 | 680/680/680/680 | 560/610/660/730 | 40/40/40/40 | 4280/4620/4910/5420 | 120/130/150/170 | 240/240/240/240 | 1980/2140/2300/2500 | 1300/1300/1300/1300 | 
| Phalanx |  | 160/140/120/110 |  | 320/290/270/240 | 100/100/100/100 |  | 710/710/710/710 |  |  |  |  | 250/230/210/180 |  |  | 1070/1070/1070/1070 |  | 370/340/310/280 |  | 370/370/370/370 | 80/80/80/80 |  |  |  | 470/470/470/470 |  |  | 70 |  |  | 850/850/850/850 |  |  | 350/350/350/350 | 200/180/160/140 | 
| Plow Scarecrow | 10/10/10/10 | 260/260/260/260 | 10/10/10/10 | 490/490/490/490 | 180/210/230/250 |  | 1030/1120/1200/1310 |  |  |  |  | 390/390/390/400 | 110/110/110/110 |  | 1540/1670/1800/1950 | 60/70/80/100 | 560/560/560/560 | 40/40/40/40 | 560/610/660/720 | 160/180/200/220 | 130/140/150/170 |  |  | 690/750/810/890 |  |  | 140/140/140/140 | 100/120/130/150 |  | 1230/1330/1430/1560 |  | 10/10/10/10 | 530/580/630/690 | 330/330/330/330 | 
| Sentinel |  |  |  |  |  |  | 40/40/40/40 |  |  |  |  |  |  |  | 110/110/110/110 |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 70/70/70/70 |  |  |  |  | 
| Shears Scarecrow | 40/20/20/10 | 380/350/320/290 | 40/30/20/10 | 690/630/580/530 | 270/270/270/270 |  | 1400/1400/1400/1400 | 20/10/10 |  |  |  | 550/500/470/430 | 180/160/140/130 |  | 2080/2080/2080/2080 | 110/110/110/110 | 770/710/660/600 | 80/70/60/50 | 770/770/770/770 | 240/240/240/240 | 210/200/190/180 |  | 30/20/20/10 | 950/950/950/950 |  |  | 210/190/170/150 | 170/170/170/170 |  | 1670/1670/1670/1670 |  | 40/30/20/10 | 740/740/740/740 | 470/430/390/360 | 
| Silver Knight Greatbowman | 100/80/70/60 | 600/550/510/460 | 100/80/70/60 | 1040/960/890/810 | 440/440/440/440 |  | 2070/2070/2070/2070 | 70/60/50/40 |  | 30/20/10/10 |  | 840/780/720/670 | 310/280/250/230 |  | 3070/3070/3070/3070 | 210/210/210/210 | 1170/1080/1000/910 | 170/150/130/120 | 1160/1160/1160/1160 | 400/400/400/400 | 350/340/320/310 |  | 90/80/70/60 | 1430/1430/1430/1430 | 50/50/50/50 |  | 360/320/300/270 | 290/290/290/290 |  | 2450/2450/2450/2450 | 30/30/30/30 | 100/90/70/60 | 1120/1120/1120/1120 | 720/660/610/560 | 
| Silver Knight Spearman |  | 50/50/50/50 |  | 150/150/150/150 | 20/30/40/50 |  | 380/410/450/500 |  |  |  |  | 110/110/110/110 |  |  | 590/650/700/770 |  | 180/180/180/180 |  | 180/200/220/250 | 10/20/30/40 | /10/10/10 |  |  | 230/260/290/320 |  |  |  | /10 |  | 460/500/550/600 |  |  | 170/190/210/230 | 80/80/80/80 | 
| Silver Knight Swordsman |  | 80/70/60/40 |  | 190/170/150/130 | 40/40/40/40 |  | 460/460/460/460 |  |  |  |  | 140/120/110/100 | 10 |  | 710/710/710/710 |  | 230/200/180/160 |  | 220/220/220/220 | 30/30/30/30 | 20/10/10/10 |  |  | 290/290/290/290 |  |  | 20/10/10 |  |  | 560/560/560/560 |  |  | 210/210/210/210 | 110/100/80/70 | 
| Skeleton Archer | 140/140/140/140 | 750/750/750/750 | 140/140/140/140 | 1280/1280/1280/1280 | 560/610/660/720 |  | 2530/2750/2940/3200 | 110/110/110/110 | 10/10/10/10 | 50/50/50/50 |  | 1040/1040/1050/1060 | 390/390/400/400 |  | 3740/4050/4340/4700 | 270/300/330/360 | 1440/1440/1440/1440 | 220/220/220/220 | 1430/1550/1670/1810 | 500/550/590/650 | 440/470/490/520 |  | 130/130/130/130 | 1750/1890/2030/2210 | 80/90/110/120 | 20/40/40/50 | 450/450/450/450 | 370/410/440/490 |  | 3010/3240/3510/3780 | 50/70/80/90 | 140/140/140/140 | 1380/1490/1610/1750 | 900/900/900/900 | 
| Skeleton Beast |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 30/30/30/30 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 
| Skeleton Soldier | 60/40/30/30 | 450/410/380/340 | 60/40/30/30 | 800/730/680/620 | 330/330/330/330 |  | 1610/1610/1610/1610 | 40/30/20/10 |  |  |  | 640/590/550/500 | 220/200/180/160 |  | 2400/2400/2400/2400 | 140/140/140/140 | 900/830/770/700 | 110/90/80/70 | 900/900/900/900 | 290/290/290/290 | 250/240/230/220 |  | 50/40/30/20 | 1100/1100/1100/1100 | 20/20/20/20 |  | 260/230/220/190 | 210/210/210/210 |  | 1910/1910/1910/1910 |  | 60/50/40/30 | 860/860/860/860 | 550/500/460/420 | 
| Snow Rat |  | 250/250/250/250 |  | 470/470/470/470 | 170/190/210/240 |  | 990/1070/1160/1260 |  |  |  |  | 370/370/370/380 | 100/100/100/110 |  | 1480/1610/1770/1960 | 50/60/80/90 | 530/530/530/530 | 30/30/30/30 | 530/580/630/690 | 150/170/190/210 | 120/130/140/160 |  |  | 660/720/780/850 |  |  | 130/130/130/130 | 90/110/130/140 |  | 1180/1270/1370/1490 |  |  | 510/560/600/660 | 310/310/310/310 | 
| Stone Guardian |  |  |  |  |  |  | 80/80/80/80 |  |  |  |  |  |  |  | 160/160/160/160 |  | 10 |  | 10/10/10/10 |  |  |  |  | 30/30/30/30 |  |  |  |  |  | 110/110/110/110 |  |  |  |  | 
| Stone Knight |  |  |  | 40/40/40/40 |  |  | 160/190/210/230 |  |  |  |  | 10/20/20/20 |  |  | 290/320/350/380 |  | 50/50/50/50 |  | 50/70/80/90 |  |  |  |  | 90/100/110/130 |  |  |  |  |  | 210/230/260/290 |  |  | 50/60/70/90 |  | 