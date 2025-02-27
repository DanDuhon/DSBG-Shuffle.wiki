Here you'll find information about the settings for this program, which will change how it works.

Where to find settings:

![image](https://github.com/DanDuhon/DSBG-Shuffle/assets/49920618/3bc594db-462e-4f63-95f5-73b3a543c14d)


# Enabled Expansions
![image](https://github.com/user-attachments/assets/b095397e-acb1-4650-a906-30f8cdb856f0)

This is a list of sets and expansions.  Enabled expansions determine which enemies are available for DSBG-Shuffle to use.  In general, you should enable the expansions you own but it's up to you.  You need at least one "core set" enabled.  This list interacts with the Enabled Enemies tab to keep them in sync - changes that happen in one tab will be reflected in the other.  Note that an expansion with any enemies enabled in the Enabled Enemies tab will show as enabled here.


# Enabled Enemies
![image](https://github.com/user-attachments/assets/00ef3363-4e6f-4c77-a363-f250c39bc45f)

This is a list of enemies under their respective set/expansion.  You can enable or disable specific enemies here.  Disabled enemies will not show up in encounters.  This is useful for creating thematic groupings of enemies (for example, adding the Bonewheel Skeleton from Painted World of Ariamis to the rest of the enemies in Tomb of Giants).  This list is kept in sync with the Enabled Expansions, so you only have to make the change in one tab.  Note that an expansion with any enemies enabled will show as enabled on the Enabled Expansions tab.

You can put yourself in a position in which a custom set of enemies results in no encounters being shown in the main encounters tab.  This means that you've been too restrictive and will need to enable some more enemies.

# Boss Options
![image](https://github.com/user-attachments/assets/8a71e919-755e-44b6-ac2f-262f55e5caaa)

These are options relevant to a boss's AoE cards.  When enabled, a consistent deck (same size as the physical game) generated each time the deck in the Behavior Decks tab is reset.  When disabled, the AoE pattern will be generated on the fly each time one of those cards is drawn.  Behavior variants can add up to 6 additional nodes.

# Characters Being Played
![image](https://github.com/user-attachments/assets/023ea94e-550f-4899-80e3-289c33f52053)

In this section, you select which characters are playing the campaign.  This does actually get used.
* The number of characters (between 1 and 4) is used in determining which enemies are added to encounters.  This is because enemies with node attacks are more dangerous when there are more characters.
* Which specific characters can also be used when swapping out treasure rewards.  See the Treasure Swap Options section below for more details.

You cannot select more than four characters at a time and must select at least one.


# Include Invaders
![image](https://github.com/user-attachments/assets/e224f5ab-6f78-4cfa-800d-b18e6ac24f17)

This is the maximum number of invaders that can be present in an encounter.  Each encounter level can have a different setting.


# Treasure Swap Options
![image](https://github.com/user-attachments/assets/4350709f-fc82-459a-9f42-82294192f772)

Some V2 encounters provide specific items as rewards.  Since someone may not have that item available, the program provides options for swapping them out:
* Similar Soul Cost: Items from Enabled Expansions have an average soul cost to equip calculated based on the characters selected in the Characters Being Played section.  This option will display a random available treasure of the same type (armor, hand item, or upgrade) with a similar soul cost (usually within 10%) of the original treasure.
* Tier Based: Items from Enabled Expansions have an average soul cost to equip calculated based on the characters selected in the Characters Being Played section and groups treasure into 3 even tiers.  This option will display a random available treasure of the same type (armor, hand item, or upgrade) from the same tier as the original treasure.
* Generic Treasure: Instead of displaying a specific treasure, this option will display "[encounter level]x Treasure" instead.
* Original: Only displays the original treasure.


# Encounters Shown
![image](https://github.com/user-attachments/assets/b61f5927-406d-4b4f-9984-412ba155bbee)

This section allows you to enable or disable categories of encounters.  "V1 Encounters" are Dark Souls The Board Game, Darkroot, Iron Keep, and Executioner Chariot.  "V2 Encounters" cover all of the "new" sets, including Painted World of Ariamis, Tomb of Giants, and The Sunless City.  "Level 4 Encounters" are just that, level 4 encounters.  Note that the level 4 encounters from Executioner Chariot are under the Level 4 Encounters, whereas the level 1-3 encounters from Executioner Chariot are under V1 Encounters.

# Enable Variants Tab
![image](https://github.com/user-attachments/assets/585ebf85-bcf7-4c94-8f4e-9567ac45860e)

This will completely disable the Behavior Variants tab.  Loading this tab accounts for roughly half the time when you start the app.  So for folks that don't care about this feature, you can now simply disable it and enjoy faster loading times.

# Check For Updates
![image](https://github.com/user-attachments/assets/31361e44-f239-48da-b04e-9b7181ac0e62)

This will make a call to the Github API once a month when the program is opened to check for a new release.  If a new release is found, it will notify you with a popup.