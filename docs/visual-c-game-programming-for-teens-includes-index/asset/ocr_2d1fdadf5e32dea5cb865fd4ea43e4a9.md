```
{
    if (it.Name == name) return it;
}
    return null;
}
}
```

# Character Class

A slightly improved character editor is needed for this chapter. Do you remember the three drop-item fields that have gone unused so far? Now we can finally enable those three drop-down combo list controls and fill them with items from the item database. This is where things start to get very interesting! I’ll show you the results in a bit. Some changes have been made to the Character class to support the three drop-item fields that are now functional. Check Character.cs to see the complete new class. Because of these changes, .char files saved with the old version of the character editor will generate an error. Please use the new character editor to save any characters you have created into the new format. Figure 13.5 shows the new character editor. Well, it’s the same old editor, but with the three item-drop fields now working! Take a look at the item name and quantity: one “Small Shield.”

Take note of this, as I’ll show you this item in the game shortly. Take note also of the gold fields: minimum (5) to maximum (10). This is the random amount of gold that this monster will drop when killed. You can use any amount you want here, but just be sure that dropped gold is consistent with item prices at vendors that will be selling the player gear (and buying their drop items, most likely, as well). If your most awesome epic sword costs 250 gold, and the typical skeleton warrior drops 10–20 gold, then the player will be earning enough to buy the best weapon in the game within just a few minutes! I think many monsters will need to be set to a gold range of 0 to 1, so that only one gold is dropped 25 percent of the time. (In the item-drop code, a random number makes sure that items only drop at this rate—and that might even be too high! This is one of those factors that may need to be adjusted when gameplay testing reveals that monsters are dropping way too much gear, making the player rich very quickly. You want the player to struggle! If the game becomes too easy too fast, your player will become bored with it.)