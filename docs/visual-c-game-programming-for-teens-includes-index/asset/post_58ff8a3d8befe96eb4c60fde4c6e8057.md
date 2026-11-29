
```csharp
for (int n=1; n<21; n++)
{
    Character monster = new Character(ref game);
    monster.Load("skeleton sword shield.char");
    monster.Position = new Point(game.Random(100,1200),
        game.Random(100,1200));
    monster.AnimationState = Character.AnimationStates.Dead;
    monster.Alive = false;
    //add some loot
    DropLoot(ref monster);
}
```

## Stumbling Upon Loot

The doTreasure() function in the Looting demo project should look very familiar! It’s essentially the same as the doMonsters() function from the previous chapter! There are a few differences, of course, because we don’t actually fight with treasure, we pick it up. So, instead of a variable called fightRadius, we have lootRadius, and instead of monsterCenter, we have itemCenter. The logic is somewhat complex, though. I didn’t want to make it overly complex, but it just turned out that way, mainly because of the way in which dialogue works. We usually can’t just say, “Show this message to the player” and then forget about it—we have to wait for the player to click a button and then hide the dialogue window. Figure 13.2 shows a bunch of gold on the ground with one highlighted under the player’s feet. An interesting side effect of this code is that you can loot many items without having to close the window (with the OK button), and it will just display the name of the next item looted.

Figure 13.3 is the message displayed (via the Dialogue class) when the player picks up gold. Gold is a special case that must be handled differently than regular items because it is not added to inventory, just to the Player.Gold property.

The second condition in doTreasure() occurs when the player is standing over a real item that can be picked up. When that is the case (rather than gold), a message displays information about the item. Do you recall the Item.Summary property from Chapter 12? We use it to display a quick tidbit of information about the item with any buffs it provides the player and any attack or defense values. This handy property works great here as well, telling the player at a glance what the item can do for him. Figure 13.4 shows the message after picking up an item. Note that this is the item shown in the character editor file as a drop item!

Here is the doTreasure() function. Fortunately, there are a lot of code comments so you should be able to make out what each section of code does. Just remember that this function looks at *all* of the items in the treasure container (funny variable names, don't you think?). Another interesting aspect of this code is that it prevents the player from picking up any more items if inventory is full! How cool is that? And we're still at the prototype stage for this inventory thing.

```csharp
private void doTreasure()
{
    PointF relativePos = new PointF(0,0);
    const int lootRadius = 40;
    PointF heroCenter = game.Hero.CenterPos;
    PointF itemCenter = new PointF(0,0);
    double dist;

    foreach (DrawableItem it in treasure)
    {
        //is item in view?
        if (it.sprite.X > level.ScrollPos.X - 64
            && it.sprite.X < level.ScrollPos.X + 23 * 32 + 64
            && it.sprite.Y > level.ScrollPos.Y - 64
            && it.sprite.Y < level.ScrollPos.Y + 17 * 32 + 64)
        {
            //get relative position of item on screen
            relativePos.X = it.sprite.X - level.ScrollPos.X;
            relativePos.Y = it.sprite.Y - level.ScrollPos.Y;

            //get center of item
            itemCenter = relativePos;
            itemCenter.X += it.sprite.Width / 2;
            itemCenter.Y += it.sprite.Height / 2;

            //get distance to the item
            dist = game.Hero.CenterDistance(itemCenter);

            //is player trying to pick up this loot?
            if (dist < lootRadius)
            {
                game.Device.DrawEllipse(new Pen(Color.Magenta, 2),
                    itemCenter.X - it.sprite.Width / 2,
                    itemCenter.Y - it.sprite.Height / 2,
                    it.sprite.Width, it.sprite.Height);
                if (lootFlag)
                {
                    //collect gold or item
                    if (it.item.Name == "gold" && it.item.Value > 0)
                    {
                        game.Hero.Gold += (int)it.item.Value;
                        treasure.Remove(it);
                        showDialogue("LOOT", it.item.Value.ToString() +
                            " GOLD", "OK");
                    }
                    else
                    {
                        if (game.Inven.AddItem(it.item))
                        {
                            treasure.Remove(it);
                            showDialogue("LOOT", it.item.Summary, "OK");
                        }
                        else
                            showDialogue("OVERLOADED!", "You are overloaded" +
                                " with too much stuff!", "OK");
                    }
                    //wait for user
                    if (dialogue.Selection == 1)
                    {
                        lootFlag = false;
                        dialogue.Selection = 0;
                        break;
                    }
                }
            }
            //draw the monster sprite
            it.sprite.Draw((int)relativePos.X, (int)relativePos.Y);
        }
    }
}
```

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_372_0.png)

Figure 13.2
Dropped items are highlighted as the player walks over them.

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_373_0.png)

Figure 13.3
The amount of gold looted is specified in the character editor.

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_374_0.png)

Figure 13.4
This dropped item corresponds to the “Small Shield” selected in the character editor.

## Items Class

The Items class is a helper class to handle the items database. The Items class reads in the entire .item file and is used to drop items when a monster is killed, as well as to show items in the player’s inventory. So, this class is very important—it keeps our main code tidy by providing a very useful helper function called getItem(). When creating an object using this class during program initialization, be sure to use Load() to load the .item file needed by the game. This should be the same .item file you used to specify drop items in the character editor.

```csharp
public class Items
{
    //keep public for easy access
    public List<Item> items;

    public Items()
    {
        items = new List<Item>();
    }

    private string getElement(string field, ref XmlElement element)
    {
        string value = "";
        try
        {
            value = element.GetElementsByTagName(field)[0].InnerText;
        }
        catch (Exception){}
        return value;
    }

    public bool Load(string filename)
    {
        try
        {
            //open the xml file
            XmlDocument doc = new XmlDocument();
            doc.Load(filename);
            XmlNodeList list = doc.GetElementsByTagName("item");
            foreach (XmlNode node in list)
            {
                //get next item in table
                XmlElement element = (XmlElement)node;
                Item item = new Item();

                //store fields in new Item
                item.Name = getElement("name", ref element);
                item.Description = getElement("description", ref element);
                item.DropImageFilename = getElement("dropimagefilename", ref element);
                item.InvImageFilename = getElement("invimagefilename", ref element);
                item.Category = getElement("category", ref element);
                item.Weight = Convert.ToSingle(getElement("weight", ref element));
                item.Value = Convert.ToSingle(getElement("value", ref element));
                item.AttackNumDice = Convert.ToInt32(getElement("attacknumdice", ref element));
                item.AttackDie = Convert.ToInt32(getElement("attackdie", ref element));
                item.Defense = Convert.ToInt32(getElement("defense", ref element));
                item.STR = Convert.ToInt32(getElement("STR", ref element));
                item.DEX = Convert.ToInt32(getElement("DEX", ref element));
                item.STA = Convert.ToInt32(getElement("STA", ref element));
                item.INT = Convert.ToInt32(getElement("INT", ref element));
                item.CHA = Convert.ToInt32(getElement("CHA", ref element));

                //add new item to list
                items.Add(item);
            }
        }
        catch (Exception) { return false; }
        return true;
    }

    public Item getItem(string name)
    {
        foreach (Item it in items)
        {
            if (it.Name == name) return it;
        }
        return null;
    }
}
```

## Character Class

A slightly improved character editor is needed for this chapter. Do you remember the three drop-item fields that have gone unused so far? Now we can finally enable those three drop-down combo list controls and fill them with items from the item database. This is where things start to get very interesting! I’ll show you the results in a bit. Some changes have been made to the Character class to support the three drop-item fields that are now functional. Check Character.cs to see the complete new class. Because of these changes, .char files saved with the old version of the character editor will generate an error. Please use the new character editor to save any characters you have created into the new format. Figure 13.5 shows the new character editor. Well, it’s the same old editor, but with the three item-drop fields now working! Take a look at the item name and quantity: one “Small Shield.”

Take note of this, as I’ll show you this item in the game shortly. Take note also of the gold fields: minimum (5) to maximum (10). This is the random amount of gold that this monster will drop when killed. You can use any amount you want here, but just be sure that dropped gold is consistent with item prices at vendors that will be selling the player gear (and buying their drop items, most likely, as well). If your most awesome epic sword costs 250 gold, and the typical skeleton warrior drops 10–20 gold, then the player will be earning enough to buy the best weapon in the game within just a few minutes! I think many monsters will need to be set to a gold range of 0 to 1, so that only one gold is dropped 25 percent of the time. (In the item-drop code, a random number makes sure that items only drop at this rate—and that might even be too high! This is one of those factors that may need to be adjusted when gameplay testing reveals that monsters are dropping way too much gear, making the player rich very quickly. You want the player to struggle! If the game becomes too easy too fast, your player will become bored with it.)
