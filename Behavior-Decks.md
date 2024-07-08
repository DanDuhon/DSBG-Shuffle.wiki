In this tab you can simulate behavior decks for bosses, invaders, and Explorers mimics.

![image](https://github.com/DanDuhon/DSBG-Shuffle/assets/49920618/105cf8e4-b3c2-47f2-aeda-7e50bee61b45)

# Behavior Decks
Behavior decks are generated automatically and will use variants (from the [Behavior Variants](https://github.com/DanDuhon/DSBG-Shuffle/wiki/Behavior-Variants) tab) in the following order, if they exist:
1. Locked variants
   * When the deck is reset, a set of locked variants will be chosen at random. This set consists of all cards that share the same defensive variant - that is, the health, armor, and resist mods. If you want enemy behavior to remain consistent, keep only one variant in your locked list (per enemy you want modified) at a time when using this feature. If you want more variety, lock more variants.
2. Unlocked variant
3. Default behavior

When variants are generated, locked, or removed on the [Behavior Variants tab](https://github.com/DanDuhon/DSBG-Shuffle/wiki/Behavior-Variants) the deck will be reset, so avoid creating new variants or removing existing ones while using the behavior deck!

The following behavior cards are always visible when their respective boss is selected so they can be referenced when needed:
* Gaping Dragon: Crawling Charge
* Vordt of the Boreal Valley: Frostbreath

Vordt's move behavior is the top left card and his attack behavior is the bottom left card.
![image](https://github.com/DanDuhon/DSBG-Shuffle/assets/49920618/3d76a055-b72e-42dd-94b7-e2e4e095a8d2)

The following enemy special rules are reflected on the behavior and/or cards:
* Armorer Dennis: +1 dodge difficulty on all behavior cards after heat up.
* Maldron the Assassin: Health set to max during heat up.
* Paladin Leeroy: Can use Healing Talisman upon reaching 0 health.
* Old Dragonslayer: Can heat up 3 times but must be triggered manually via the heat up button.
* Dancer of the Boreal Valley: Behavior cards shuffled into a new deck after a heat up card is drawn.
* Great Grey Wolf Sif: All behavior cards become Limping Strike while Sif has 3 health or less.
* Ornstein & Smough: Health modifications are automatically performed during heat up.
* The Pursuer: +1 damage on all behavior cards after heat up.
* Old Iron King: +1 damage and dodge difficulty on Fire Beam cards after heat up.
* The Four Kings: "Royal Summons" will be triggered the first three times you draw a card when the deck is empty.  The next king will become available for health tracking.
* Vordt of the Boreal Valley: The move and attack decks are separate entries in the list.  This is so you know how many cards are left in each deck.  The Draw Card button will draw from both decks regardless of which row is selected.  Heat up works for the appropriate deck regardless of which one is selected.

# Health Tracking
You can also track health using the data card on the right side of the display pane.  You can do the following:
* Left click: -1 health
* Shift left click: -5 health
* Right click: +1 health
* Shift right click: +5 health
* Ctrl left click: +1 health
* Shift Ctrl left click: +5 health

_These bindings have not been tested on Linux or Mac._

You can track the health of up to 8 of each regular enemy.  Only trackers for the selected enemy are displayed.

![image](https://github.com/DanDuhon/DSBG-Shuffle/assets/49920618/10201935-fe32-4e80-8187-2f5f79b6cb4c)

Health tracking for The Four Kings is available below the data card.

![image](https://github.com/DanDuhon/DSBG-Shuffle/assets/49920618/4718a6dd-f9a9-4dd7-91df-711348064ba7)

Health tracking for Vordt of the Boreal Valley will trigger heat up in the proper deck regardless of which one is selected.

# Heat Up
Heat up can be triggered manually via the Heat up button or via health tracking.  When an enemy reaches their heat up point using health tracking, you will be asked if you want to heat up.  This cannot be undone except by resetting the deck, which will change the cards/order.  So be certain you actually want to heat up before clicking yes.

# Buttons
## Draw Card
Draws the next card in the behavior deck.
## Heat Up
Triggers [heat up](https://github.com/DanDuhon/DSBG-Shuffle/wiki/Behavior-Decks/_edit#heat-up).
## Reset Deck
Chooses a variant, if there is one (see [variant choosing](https://github.com/DanDuhon/DSBG-Shuffle/wiki/Behavior-Decks#behavior-decks)).  Resets enemy health to its maximum value and generates a new behavior deck.
## Add Tracker
Adds a health tracker for the selected regular enemy.  Up to 8 trackers can be added for each regular enemy.  Trackers will be removed if:
- a difficulty modifier is applied for the enemy
- a variant is locked for the enemy
- a variant is removed for the enemy
- the deck is reset via the Reset Deck button
## Remove Trackers
Removes all health trackers for the selected enemy.