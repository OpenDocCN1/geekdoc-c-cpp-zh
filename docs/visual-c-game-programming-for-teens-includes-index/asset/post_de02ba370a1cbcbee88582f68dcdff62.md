
## TREASURE CACHES

The same code to position the player will be used to add treasure to the level. But, there is one major difference: while there was just one player starting location, there will be many treasure tiles (which is entirely dependent on the level designer, of course).

The character editor has item drop fields that were used in the previous chapter to show how monsters can drop loot when killed. One interesting benefit of this fact is that we could use a character file to drop random loot in the dungeon. Instead of manually adding specific loot items to specific tiles in the dungeon, you could instead simulate a monster dropping loot at that location (as if it has been killed during combat). That would add some randomness to the regular treasure drops in the dungeon because loot items have a percent chance of being dropped—this would add some variability, increasing replay value of a level, and hence, the replay value of the game.

## Creating Treasure

The global treasure list has been moved to the Game class in an attempt to further strengthen it as a true RPG engine. Here is the new Treasure variable:

```
public List<DrawableItem> Treasure;
```

Although defined here, we must create the object still in Form_Load as usual, and in the proper order relative to other objects:

```
game.Treasure = new List<DrawableItem>();
```

First, let's see how to just add an item to the dungeon with a straightforward function called DropTreasureItem. You will pass the item object and X,Y position of the tile where the item will go. Given the two fairly large functions, I believe Treasure might need to be handled in a whole new class. I'm thinking about creating a new Combat class to handle these things. We'll see that in the next and final chapter.

```
public void DropTreasureItem(ref Item itm, int x, int y)
{
    Game.DrawableItem drit;
    drit.item = itm;
    drit.sprite = new Sprite(ref game);
    drit.sprite.Position = new Point(x, y);
    if (drit.item.DropImageFilename == "")
    {
        MessageBox.Show("Error: Item " + drit.item.Name +
            "' image file is invalid.");
        Application.Exit();
    }

    drit.sprite.Image = game.LoadBitmap(drit.item.DropImageFilename);
    drit.sprite.Size = drit.sprite.Image.Size;
    game.Treasure.Add(drit);
}
```

This function, of course, is dependent on the item database, so we have to load an item file before trying to drop any items into the dungeon. (I know, this is fundamental, but I'm just being thorough!). The items database has been moved into Game as well, under the variable name items.

```
game.Items = new Items();
if (!game.Items.Load("*.items"))
{
    MessageBox.Show("Error loading items");
    Application.Exit();
}
```

Now, open up items.item in the item editor tool and find an item you want to drop for the player, like this Small Shield shown in Figure 14.4. I know it's not as great as, say, a bar of gold. Okay, fine, then go ahead and get some artwork of a gold bar and add it to the items database and give a million of them to your players if you want!

This item is called “Small Shield,” so that is how we’ll grab it out of the database to add to the global Treasure list. I’m going to be a bit inconsistent with error handling here by just showing the basic code to do it. You’ll want to add error handling to make sure the item exists before trying to drop it into the dungeon.

```
Item item = game.Items.getItem("Small Shield");
DropTreasureItem(ref item, 10*32, 1*32);
```

Figure 14.5 shows the shield in the dungeon at exactly the location we expected to find it! (Note the player’s tile position.) Picking up the shield (with the Space key) adds it to the inventory, which can be brought up with the I key. None of this code has changed since it was developed in Chapter 13. (See Figure 14.6.) Isn’t it amazing how synergistic source code can be at a certain point? When

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_418_0.png)

Figure 14.4 Let's find a good item to drop inside the dungeon.

these features start to seriously come together and the game engine starts to take shape, we will spend less time on difficult source code and more time on designing the gameplay.

## Dropping Loot-Style Treasure

We have this really great function from Chapter 13 available, called DropLoot(), so let's give it a try without actually adding a monster to the level (we'll give the player sprite a short break). First, a review of the function is in order:

```
public void DropLoot(ref Character srcMonster)
{
    int count = 0;
    int rad = 64;
```

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_419_0.png)

Figure 14.5 The shield magically appears in the dungeon at tile 10,1.

```
// any gold to drop?
Item itm = new Item();
int gold = game.Random(srcMonster.DropGoldMin, srcMonster.DropGoldMax);
itm.Name = "gold";
itm.DropImageFilename = "gold.png";
itm.InvImageFilename = "gold.png";
itm.Value = gold;
Point p = new Point(0, 0);
p.X = (int)srcMonster.X + game.Random(rad) - rad / 2;
p.Y = (int)srcMonster.Y + game.Random(rad) - rad / 2;
DropTreasureItem(ref itm, p.X, p.Y);

// any items to drop?
if (srcMonster.DropNum1 > 0 && srcMonster.DropItem1 != "")
{
```

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_420_0.png)

Figure 14.6 The item has been added to the player's inventory.

```
    count = game.Random(1, srcMonster.DropNum1);
    for (int n = 1; n < count; n++)
    {
        //25% chance for drop
        if (game.Random(100) < 25)
        {
            itm = game.Items.getItem(srcMonster.DropItem1);
            p.X = (int)srcMonster.X + game.Random(rad) - rad / 2;
            p.Y = (int)srcMonster.Y + game.Random(rad) - rad / 2;
            DropTreasureItem(ref itm, p.X, p.Y);
        }
    }

    if (srcMonster.DropNum2 > 0 && srcMonster.DropItem2 != "")
    {
        count = game.Random(1, srcMonster.DropNum2);
        for (int n = 1; n < count; n++)
        {
            //25% chance for drop
            if (game.Random(100) < 25)
            {
                itm = game.Items.getItem(srcMonster.DropItem2);
                p.X = (int)srcMonster.X + game.Random(rad) - rad / 2;
                p.Y = (int)srcMonster.Y + game.Random(rad) - rad / 2;
                DropTreasureItem(ref itm, p.X, p.Y);
            }
        }

        if (srcMonster.DropNum3 > 0 && srcMonster.DropItem3 != "")
        {
            count = game.Random(1, srcMonster.DropNum3);
            for (int n = 1; n < count; n++)
            {
                //25% chance for drop
                if (game.Random(100) < 25)
                {
                    itm = game.Items.getItem(srcMonster.DropItem3);
                    p.X = (int)srcMonster.X + game.Random(rad) - rad / 2;
                    p.Y = (int)srcMonster.Y + game.Random(rad) - rad / 2;
                    DropTreasureItem(ref itm, p.X, p.Y);
                }
            }
        }
    }
}
```

Fire up the character editor tool and create a new fake monster to be used just for item drop. You can create as many custom item drops as you want using this tool. I have created one called “Dummy Drop 1,” shown in Figure 14.7. The animations don’t matter for our purposes here, but they still must be filled in with valid images because the .char file loader requires it.

```
Character loot = new Character(ref game);
if (!loot.Load("dummydrop1.char"))
{
    MessageBox.Show("Error loading loot file");
    Application.Exit();
}
```

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_422_0.png)

Figure 14.7 A dummy character used to drop loot.

```
loot.Position = new Point(8*32,2*32);
DropLoot(ref loot);
```

Figure 14.8 shows the game running, with the gold drop in the location as expected (tile 8,2). What did not show up is the “Hatchet” item, but that is to be expected because the items are only dropped by random chance while gold is always dropped.

## Designing Treasure Drops

The last way to add treasure items to the dungeon is from right inside the level editor itself—or, more specifically, using the tile property fields. We have already seen how to use the Data1 field to set the player’s spawn tile. Similar code can be written to look for an item drop code. In this case, there are some decisions that
