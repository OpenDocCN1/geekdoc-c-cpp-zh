# Looking Up Items

I wanted to use an auto-increment identifier for each item in the item editor database and then use the ID in quests and in the player's inventory. But, though an identifier-based database is required for a professional project, it's not the best choice for an amateur game with multi-purpose tools like what we have for the Dungeon Crawler game. Instead of using an ID, the `Item.Name` property will be used to look up the data for an item. All that is required to make this work effectively is to ensure that your items each have a unique name. If you want to have three rings called “Magic Ring,” be sure to add a qualifier to the name like “Magic Ring +1” or something to uniquely identify each item. Since the name is the lookup field, the first item matching the name will be used in a lookup.

# Item Class

As with the previous level editor and character editor, the new item editor includes a class (called `Item`) that makes the data available to our game. The `Item` class is meant to handle a single item from the editor database (which is stored in an XML file). In our game code, we will need to load the .item file with additional code and then use the `Item` class for each item that is loaded. In other words, there is no overall “Items” class that loads an entire .item file, saved by the editor, and makes those items available to the game. Perhaps there should be?

```
public class Item
{
    private string p_name;
    private string p_desc;
    private string p_dropfile;
    private string p_infile;
    private string p_category;
    private float p_weight;
    private float p_value;
    private int p_attacknumdice;
    private int p_attackdie;
    private int p_defense;
    private int p_buffstr;
    private int p_buffdex;
    private int p_buffsta;
    private int p_buffint;
}
```