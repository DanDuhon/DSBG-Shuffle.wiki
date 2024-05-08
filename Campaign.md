In the Campaign tab, you can build custom campaigns.

![image](https://github.com/DanDuhon/DSBG-Shuffle/assets/49920618/2ce12540-46ea-4c52-af12-381266a36ce9)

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
Removes the selected card in the campaign list from the campaign list.

### Export to PDF
Exports all encounter cards to a PDF that can be printed (so no bosses, no events).  The layout is reasonably efficient, but different types won't be mixed in the PDF (e.g. v2 encounters won't appear on the same page as v1 encounters).  The layout should fit both US Letter and A4 size paper, but I haven't personally tested A4.

### Move Up
Moves the selected card up one space in the campaign list.

### Move Down
Moves the selected card down one space in the campaign list.

### Load Campaign
Loads a DSBG-Shuffle campaign file.  These are JSON files and there is validation around them so loading will fail if the data is not what is expected.  This should be stable but I won't guarantee that campaign files will work between versions of DSBG-Shuffle.

### Save Campaign
Saves the current campaign to a file.  It gets saved as a JSON file that is mostly human readable, but it uses IDs for enemies rather than names.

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