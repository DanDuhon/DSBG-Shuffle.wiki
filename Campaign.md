In the Campaign tab, you can build custom campaigns.

![image](https://github.com/DanDuhon/DSBG-Shuffle/assets/49920618/9ea715e9-7f24-4f25-bcd8-19fd32d9506d)

# Things to note
* Encounters in a campaign are frozen so the enemies and treasure will not change.
* Events can also be added, but this is mostly as another way of knowing what was drawn when.
* There is no limit on the length of the campaign nor the number of duplicate cards that can be added, though I haven't tested with extremely large campaigns.

# Buttons
### Add to Campaign
Adds the selected encounter, event, or boss to the campaign list.  This button is contextual in the sense that the selected item must match the item that is displayed in the right pane in order to be added to the campaign.  For example, if you select an encounter, then navigate to the events tab (where an event card may or may not be selected), then click Add to Campaign, nothing will happen.  There are two contexts in which a card will be added to the campaign:
* The right pane is displaying a card and you are in that card's tab (e.g. you have to be on the encounter tab to add the displayed encounter to the campaign).
* The right pane is displaying a card and you are in the Campaign tab.

### Remove Card
Removes the selected card in the campaign list from the campaign list.  You can remove multiple cards this way by selecting more (shift click or Ctrl-A).

### Move Up
Moves the selected card up one space in the campaign list.

### Move Down
Moves the selected card down one space in the campaign list.

### Load Campaign
Loads a DSBG-Shuffle campaign file.  These are JSON files and there is validation around them so loading will fail if the data is not what is expected.  This should be stable but I won't guarantee that campaign files will work between versions of DSBG-Shuffle.

### Save Campaign
Saves the current campaign to a file.  It gets saved as a JSON file that is mostly human readable, but it uses IDs for enemies rather than names.

### Export to PDF
Exports all encounter cards to a PDF that can be printed (so no bosses, no events).  The layout is reasonably efficient, but different types won't be mixed in the PDF (e.g. v2 encounters won't appear on the same page as v1 encounters).  The layout should fit both US Letter and A4 size paper, but I haven't personally tested A4.

### Add Mini Boss
Adds a random mini boss to the campaign.  This is limited to the bosses presents in the sets enabled in settings.

### Add Main Boss
Adds a random main boss to the campaign.  This is limited to the bosses presents in the sets enabled in settings.

### Add Mega Boss
Adds a random mega boss to the campaign.  This is limited to the bosses presents in the sets enabled in settings.

### Select Boss
This is a dropdown menu of bosses, sorted by boss type (mini, main, mega) and then sorted alphabetically.

### Add Boss
Adds the selected boss data card in the Select Boss dropdown to the campaign.

### V1 Campaign
This button will automatically generate a full V1 campaign, including a mega boss if you have any active in the settings.  The campaign must have nothing in it for this to work.

### V2 Campaign
![image](https://github.com/DanDuhon/DSBG-Shuffle/assets/49920618/5bdfef69-4aaa-4ba3-917f-5b1d88ee45d1)

This button will generate the next encounter in a V2 campaign, including a mega boss if you have any active in the settings.  For regular encounters, you will be given a choice between two encounters.  In other words, it simulates drawing encounters from the deck as needed.  Click the button again to generate the next encounter.
Things to note about the V2 campaign generator:
* You can manually add V1 encounters, additional encounters/bosses, and have encounter levels in the wrong order.  I don't feel the need to prevent that from happening.  The button is smart enough that it will simply add whatever you still need, if anything, but it will add what you need to the end of the list.  If you don't need anything, it won't add anything.
* There is no implementation for the event card Scout Ahead since the app doesn't track which encounter you're currently doing.  Here are my recommendations on how to resolve Scout Ahead:
   * If the next encounter space would be blank on the dashboard, add three random encounters of the appropriate level to the campaign.  Choose one to keep and remove the other two.
   * If the next encounter space would already have a card there, add a random encounter of the appropriate level to the campaign.  Choose whether to keep the new encounter or the existing one and remove the other (don't forget to move the newly added encounter to the right place in the list if you choose to keep it).

### V2 Gravestone
![image](https://github.com/DanDuhon/DSBG-Shuffle/assets/49920618/b3fbc788-fa7c-4816-a11d-4fba439d5014)

This button will simulate using a gravestone on the encounter deck.  If you still need at least one encounter added to the campaign, you'll be shown the next encounter card that would be drawn and you can either discard it or return it to the top of the deck.