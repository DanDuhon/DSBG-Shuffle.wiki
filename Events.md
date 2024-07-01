In this tab you can build and manage an event card deck.  It works like a digital deck of cards.

![image](https://github.com/DanDuhon/DSBG-Shuffle/assets/49920618/2e61fb15-9359-4b92-9182-ff7985098a8e)

I edited the Lost Envoy event slightly.  The original's last sentence reads, "When the timer token reaches the indicated value on the die, the remaining character is placed on [node attack icon]."  The use of the node attack icon doesn't make sense here, so until there is clarification from SFG I've changed the last sentence to make more sense.

# Event List (top pane)
This is where event cards are listed.  They are organized under their respective set/expansion and list how many of those cards are found in that set/expansion.  Clicking an event card in the list will display the card in the area to the right of the pane.

## Buttons (top pane)
### Add Event
Use the "Add Event" button on top of the pane to add the selected card(s) to the event deck.  You can also select one or more set/expansion and all cards contained will be added to the event deck.  Events in the deck are limited to the number of those cards found in a single set.  For example, Painted World of Ariamis, The Sunless City, and Tomb of Giants all contain two Firekeeper's Boon cards, but the event deck itself cannot contain more than two Firekeeper's Boon cards.  However, you can add as many duplicate events as you want to a campaign.

# Event Deck (bottom pane)
This is where cards in the event deck are listed.  Clicking on a card in the list will display it in the right pane.  They are listed alphabetically unless cards have been drawn.  Drawn cards are assigned a number which is the order in which they were drawn (1 is first card drawn, 2 is the second card drawn, etc.).  Drawn cards are listed first, and ordered by how recently they were drawn (most recent on top).  In the screenshot above, the cards were drawn in this order:
1. Fleeting Glory
2. Obscured Knowledge
3. Alluring Skull
4. Repair Powder
5. Lifegem

The actual order of events that haven't been drawn is hidden from the user, just like a real deck of face-down cards.

## Buttons (bottom pane)
### Remove Event
Removes the selected event from the event deck.
### Reset Event Deck
This is functionally equivalent to shuffling the drawn/discarded events into the event deck.
### Load Event Deck
Load an event deck that had previously been saved.  This will replace any current event deck.  These are JSON files.  There's some validation around it.  It should be pretty stable but I won't guarantee that a saved event deck will work between versions of the program.
### Save Event Deck
Saves the event deck to a JSON file that can be loaded later.  The drawn status and order of cards is maintained, as well as the order of the events in the deck.
### Draw Event Card
Draws the next card from the event deck, displaying it in the right pane and assigning it a Drawn Order number.
### Shuffle Into Deck
Returns the selected card to the deck and shuffles the deck.  This means that any cards previously put on the top or bottom of the deck may no longer be in that position.
### Return to Bottom
Returns the selected card to the bottom of the deck and does not shuffle the deck.
### Return to Top
Returns the selected card to the top of the deck and does not shuffle the deck.