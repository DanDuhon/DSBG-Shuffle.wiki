Here you'll find information about the settings for this program, which will change how it works.

Where to find settings:

![image](https://github.com/DanDuhon/DSBG-Shuffle/assets/49920618/3bc594db-462e-4f63-95f5-73b3a543c14d)


# Characters Being Played
![image](https://github.com/user-attachments/assets/5c1f17b9-3fef-4372-b56c-babc111fb635)

In this tab, you select which characters are playing the campaign.  This does actually get used, so you should set it appropriately!
* The number of characters (between 1 and 4) is used in determining which enemies are added to encounters.  This is because enemies with node attacks are more dangerous when there are more characters.
* Which specific characters can also be used when swapping out treasure rewards.  See the Treasure Swap Options section below for more details.

You cannot select more than four characters at a time and must select at least one.

# Enabled Expansions
![image](https://github.com/user-attachments/assets/67c3a89a-55a6-46f5-9443-e8c3520030e4)

This is a list of sets and expansions.  Enabled expansions determine which enemies are available for DSBG-Shuffle to use.  In general, you should enable the expansions you own but it's up to you.  You need at least one "core set" enabled.  This list interacts with the Enabled Enemies tab to keep them in sync - changes that happen in one tab will be reflected in the other.  Note that an expansion with any enemies enabled in the Enabled Enemies tab will show as enabled here.


# Enabled Enemies
![image](https://github.com/user-attachments/assets/96efc7d9-9b6e-4927-af98-3aff65c0193b)

This is a list of enemies under their respective set/expansion.  You can enable or disable specific enemies here.  Disabled enemies will not show up in encounters.  This is useful for creating thematic groupings of enemies (for example, adding the Bonewheel Skeleton from Painted World of Ariamis to the rest of the enemies in Tomb of Giants).  This list is kept in sync with the Enabled Expansions, so you only have to make the change in one tab.  Note that an expansion with any enemies enabled will show as enabled on the Enabled Expansions tab.

You can put yourself in a position in which a custom set of enemies results in no encounters being shown in the main encounters tab.  This means that you've been too restrictive and will need to enable some more enemies.

# Boss Options
![image](https://github.com/user-attachments/assets/35340c7e-8b60-4cbd-855d-97b97ce62081)

These are options relevant to a boss's AoE cards.  When enabled, a consistent deck (same size as the physical game) generated each time the deck in the Behavior Decks tab is reset.  When disabled, the AoE pattern will be generated on the fly each time one of those cards is drawn.  Behavior variants can add up to 6 additional nodes.


# Invaders
![image](https://github.com/user-attachments/assets/17bf0aa7-017f-402b-9c36-06e87d0a989a)

This is the maximum number of invaders that can be present in an encounter.  Each encounter level can have a different setting.


# Treasure
![image](https://github.com/user-attachments/assets/e2a0b9fa-e008-4ede-9f7d-cd1bfda076fb)

Some V2 encounters provide specific items as rewards.  Since someone may not have that item available (what treasure is available is determined by the Enabled Expansions tab), the program provides options for swapping them out:
* Similar Soul Cost: Items from the Enabled Expansions tab have an average soul cost to equip calculated based on the characters selected in the Characters tab.  This option will display a random available treasure of the same type (armor, hand item, or upgrade) with a similar soul cost (usually within 10%) of the original treasure.
* Tier Based: Items from Enabled Expansions tab have an average soul cost to equip calculated based on the characters selected in the Characters tab and groups treasure into 3 even tiers.  This option will display a random available treasure of the same type (armor, hand item, or upgrade) from the same tier as the original treasure.
* Generic Treasure: Instead of displaying a specific treasure, this option will display "[encounter level]x Treasure" instead.
* Original: Only displays the original treasure.


# Encounters
![image](https://github.com/user-attachments/assets/17f42ac0-81fb-4711-99e3-5e2a84ed044f)

This section allows you to enable or disable categories of encounters.  "V1 Encounters" are Dark Souls The Board Game, Darkroot, Iron Keep, and Executioner Chariot.  "V2 Encounters" cover all of the "new" sets, including Painted World of Ariamis, Tomb of Giants, and The Sunless City.  "Level 4 Encounters" are just that, level 4 encounters.  Note that the level 4 encounters from Executioner Chariot are under the Level 4 Encounters, whereas the level 1-3 encounters from Executioner Chariot are under V1 Encounters.

# Variants
![image](https://github.com/user-attachments/assets/531a5841-e19a-4f85-96a1-c6294a6fceb6)

This will completely disable the Behavior Variants tab.  Loading this tab accounts for roughly half the time when you start the app.  So for folks that don't care about this feature, you can now simply disable it and enjoy faster loading times.

# Check For Updates
![image](https://github.com/user-attachments/assets/47e79962-d45b-4a21-8784-39a3a674cead)

This will make a call to the Github API once a month when the program is opened to check for a new release.  If a new release is found, it will notify you with a popup.