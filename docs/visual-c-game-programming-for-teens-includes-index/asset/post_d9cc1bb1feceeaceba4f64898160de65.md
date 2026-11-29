
```csharp
private int p_BuffCha;

public Item()
{
    p_name = "new item";
    p_desc = "";
    p_dropfile = "";
    p_infile = "";
    p_category = "";
    p_weight = 0;
    p_value = 0;
    p_attacknumdice = 0;
    p_attackdie = 0;
    p_defense = 0;
    p_buffStr = 0;
    p_buffDex = 0;
    p_buffSta = 0;
    p_buffInt = 0;
    p_buffCha = 0;
}
```

```csharp
public string Name
{
    get { return p_name; }
    set { p_name = value; }
}
```

```csharp
public string Description
{
    get { return p_desc; }
    set { p_desc = value; }
}
```

```csharp
public string DropImageFilename
{
    get { return p_dropfile; }
    set { p_dropfile = value; }
}
```

```csharp
public string InvImageFilename
{
    get { return p_infile; }
    set { p_infile = value; }
}
```

```csharp
public string Category
{
    get { return p_category; }
    set { p_category = value; }
}
```

```csharp
public float Weight
{
    get { return p_weight; }
    set { p_weight = value; }
}
```

```csharp
public float Value
{
    get { return p_value; }
    set { p_value = value; }
}
```

```csharp
public int AttackNumDice
{
    get { return p_attacknumdice; }
    set { p_attacknumdice = value; }
}
```

```csharp
public int AttackDie
{
    get { return p_attackdie; }
    set { p_attackdie = value; }
}
```

```csharp
public int Defense
{
    get { return p_defense; }
    set { p_defense = value; }
}
```

```csharp
public int STR
{
    get { return p_BuffStr; }
    set { p_BuffStr = value; }
}
```

```csharp
public int DEX
{
    get { return p_BuffDex; }
    set { p_BuffDex = value; }
}
```

```csharp
public int STA
{
    get { return p_BuffSta; }
    set { p_BuffSta = value; }
}
```

```csharp
public int INT
{
    get { return p_BuffInt; }
    set { p_BuffInt = value; }
}
```

```csharp
public int CHA
{
    get { return p_BuffCha; }
    set { p_BuffCha = value; }
}
```

```csharp
public string Summary
{
    get
    {
        string text = "This " + p_name + ", ";

        string weight = "";
        if (p_weight > 50) weight = "a very heavy ";
        else if (p_weight > 25) weight = "a heavy ";
        else if (p_weight > 15) weight = "a ";
        else if (p_weight > 7) weight = "a light ";
        else if (p_weight > 0) weight = "a very light ";
        text += weight;

        if (p_category == "Weapon") text += "weapon";
        else if (p_category == "Armor") text += "armor item";
        else if (p_category == "Necklace") text += "necklace";
        else if (p_category == "Ring") text += "ring";
        else text += p_category.ToLower() + " item";

        if (p_attacknumdice != 0)
        {
            text += ", attacks at " + p_attacknumdice.ToString()
                + "D" + p_attackdie.ToString()
                + " (" + p_attacknumdice.ToString() + " - "
                + (p_attackdie * p_attacknumdice).ToString()
                + " damage)";
        }

        if (p_defense != 0)
            text += ", adds " + p_defense.ToString() +
                " armor points";

        string fmt = "+#;-#;";
        if (p_buffStr != 0)
            text += ", " + p_buffStr.ToString(fmt) + " STR";

        if (p_buffDex != 0)
            text += ", " + p_buffDex.ToString(fmt) + " DEX";

        if (p_buffSta != 0)
            text += ", " + p_buffSta.ToString(fmt) + " STA";

        if (p_buffInt != 0)
            text += ", " + p_buffInt.ToString(fmt) + " INT";

        if (p_buffCha != 0)
            text += ", " + p_buffCha.ToString(fmt) + " CHA";

        return text + ".";
    }
}
```

```csharp
}
public override string ToString()
{
    return p_name;
}
}
```

## Item Editor Project

Like the character editor from a few chapters back, the item editor was created with Visual Basic. (The only editor written in C# is the level editor.) The item editor is completely self-contained and it can create new item files from scratch as well as edit existing files. One nice feature is auto-save: while editing items, if you click on a different item in the list or close the editor, the current item is automatically saved. This takes out some of the tedium from editing a large number of items—just point, click, and edit, without concern for saving at every step.

Obviously, there is a form filled with controls that are not listed here, because the user interface is too complex to build from scratch (as in a tutorial-style walkthrough). The complete source code for the item editor is available in the project in the chapter resources.

## LOOTING TREASURE

There are two ways to handle looting: by dropping items directly on the ground, or by opening up a loot window from a dead monster or container (such as a treasure chest). Since we’re already heavily invested in code for the inventory manager (coming up later in the chapter), I will forego the loot window and instead just drop items directly on the ground for pickup. We can treat drop items in the game code like monsters as far as range and targeting are concerned—when an item is in range, we can highlight it with a colored circle. Yes, there is a slight conflict when there are many items on top of each other or when a monster is in the way, but we can assume the player will clear out any bad guys from the immediate vicinity before looting. Both attacking and looting will use the Space key so it’s just a matter of whether a loot item or a monster is closer in range.

For the Looting demo, I have removed all living monsters and just dropped items randomly near the player's start position to speed up the demo a bit. In the finished game coming up two chapters from now, we will use this code to drop random items directly on the ground when a monster dies. The code already does this, but in the interest of speeding up testing of the inventory system, as the monsters are created, they are immediately killed so that the loot can be dropped (which is unfair, I know, but necessary for the sake of this important research!).

## Hint

> There are quite a few reusable functions in the Form1 code of the Looting demo in this chapter that can be moved inside the Game class once we're confident that they're working correctly. It is sometimes better to keep uncertain code close at hand while working on it for quick editing without searching through your project's classes. Remember, we aren't going over every line of code, so consider this chapter an overview, not a tutorial.

### Preparing to Loot

We need four variables to get started. As you can see, the item database is handled by a single class, Items, which we'll go over shortly. DrawableItem is a simple structure that extends Item in order to make it drawable. You could easily make the argument that this should be a class that inherits from Item, and I might agree with you—this is just one of those times where a structure seemed easier, and it works just as well in the end.

```csharp
public struct DrawableItem
{
    public Item item;
    public Sprite sprite;
}
```

```csharp
bool lootFlag = false;
List<DrawableItem> treasure;
int lootTarget = 0;
Items items;
```

The treasure object is created as a linked list of DrawableItem structures. A linked list is an advanced container that we can go through with the ForEach looping statement, and it’s more convenient than an array because we can add as many items to it as we want.

```csharp
treasure = new List<DrawableItem>();
```

The items variable is created and initialized in the main program startup code as well.

```csharp
items = new Items();
if (!Items.Load("items.item"))
{
    MessageBox.Show("Error loading file items.item");
    Application.Exit();
}
```

The Inventory variable is actually found inside Game and is declared with public scope so it’s visible anywhere in the game. We need to access the player’s inventory easily so that is why I put it in the Game class.

```csharp
public Inventory Inven;
```

Despite being found in Game, the Inven variable is initialized in our main program, not in the Game constructor. This is also where default items can be added to the player’s inventory, such as the items listed here. Perhaps in the final game, when the player creates a new character, some items will be added based on their class? Another common approach is to make the player earn gear from the start, and give him basically just a dagger and rags to wear. I gave the player these four items for testing purposes, but it demonstrates the power of the Items class, because sure enough, these four items show up in the inventory screen.

```csharp
game.Inven = new Inventory(ref game, new Point(800 - 532 / 2, 50));
game.Inven.AddItem(items.getItem("Iron Chainmail"));
game.Inven.AddItem(items.getItem("Long Sword"));
game.Inven.AddItem(items.getItem("Small Shield"));
game.Inven.AddItem(items.getItem("Cape of Stamina"));
```

To add sample piles of loot for testing the inventory system, I just use a real .char file with the loot properties set and then immediately kill the monster that would have been visible in the game world (i.e., the dungeon). There are a pair of functions that make this all possible (and fairly automatic too, thanks to the Items class). The number of loot piles is not fairly important, I just used 20 and positioned them all within close range of the player’s starting location.
