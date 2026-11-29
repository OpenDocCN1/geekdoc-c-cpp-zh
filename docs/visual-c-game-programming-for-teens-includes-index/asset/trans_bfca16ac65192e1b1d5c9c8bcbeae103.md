

## 宝藏缓存

用于定位玩家的相同代码将用于向关卡添加宝藏。但是，有一个主要区别：虽然只有一个玩家起始位置，但会有许多宝藏方块（当然，这完全取决于关卡设计师）。

角色编辑器具有物品掉落字段，在上一章中用于展示怪物被杀死时如何掉落战利品。这一事实的一个有趣好处是，我们可以使用角色文件在地牢中掉落随机战利品。你不需要手动将特定战利品物品添加到地牢中的特定方块，而是可以模拟怪物在该位置掉落战利品（仿佛它在战斗中被杀死）。这将为地牢中的常规宝藏掉落增加一些随机性，因为战利品物品有百分比几率被掉落——这将增加一些变化性，提高关卡的可重玩性，进而提高游戏的可重玩性。

## 创建宝藏

全局宝藏列表已移至Game类，以进一步增强其作为真正RPG引擎的地位。以下是新的Treasure变量：

```
public List<DrawableItem> Treasure;
```

虽然在此处定义，但我们仍必须像往常一样在Form_Load中创建该对象，并按照与其他对象的正确顺序：

```
game.Treasure = new List<DrawableItem>();
```

首先，让我们看看如何使用名为DropTreasureItem的简单函数将物品添加到地牢中。你将传递物品对象以及物品将放置的方块的X,Y位置。考虑到这两个相当大的函数，我认为Treasure可能需要在一个全新的类中处理。我正在考虑创建一个新的战斗类来处理这些事情。我们将在下一章（也是最后一章）中看到这一点。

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

当然，此函数依赖于物品数据库，因此在尝试将任何物品掉落到地牢之前，我们必须先加载物品文件。（我知道，这是基础知识，但我只是想做得周全！）物品数据库也已移至Game中，变量名为items。

```
game.Items = new Items();
if (!game.Items.Load("*.items"))
{
    MessageBox.Show("Error loading items");
    Application.Exit();
}
```

现在，在物品编辑器工具中打开items.item，找到你想要为玩家掉落的物品，例如图14.4所示的小盾牌。我知道它不如，比如说，一根金条那么棒。好吧，没问题，那么请随意去弄一些金条的美术资源，将其添加到物品数据库中，如果你愿意，可以给你的玩家发一百万个！

这个物品被称为“小盾牌”，所以我们将从数据库中获取它并添加到全局宝藏列表中。在这里，我将在错误处理上稍微不一致，只展示基本代码来完成此操作。你会希望添加错误处理，以确保在尝试将物品掉落到地牢之前该物品存在。

```
Item item = game.Items.getItem("Small Shield");
DropTreasureItem(ref item, 10*32, 1*32);
```

图14.5显示盾牌出现在我们预期的地牢位置！（注意玩家的方块位置。）拾取盾牌（使用空格键）会将其添加到背包中，可以使用I键打开背包。这些代码自第13章开发以来没有任何更改。（参见图14.6。）源代码在某个时刻能如此协同工作，难道不神奇吗？当

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_418_0.png)

图14.4 让我们找到一个好的物品在地牢中掉落。

当这些功能开始严肃地结合在一起，游戏引擎开始成形时，我们将花费更少的时间在困难的源代码上，而花更多的时间在设计游戏性上。

## 掉落战利品式宝藏

我们有来自第13章的一个非常棒的函数可用，名为DropLoot()，所以让我们尝试一下，而不需要实际向关卡添加怪物（我们会让玩家精灵短暂休息一下）。首先，有必要回顾一下该函数：

```
public void DropLoot(ref Character srcMonster)
{
    int count = 0;
    int rad = 64;
```

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_419_0.png)

图14.5 盾牌神奇地出现在地牢的方块10,1处。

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

图14.6 物品已添加到玩家的背包中。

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

启动角色编辑器工具，创建一个仅用于物品掉落的新假怪物。你可以使用此工具创建任意数量的自定义物品掉落。我创建了一个名为“虚拟掉落1”的，如图14.7所示。动画在这里对我们来说无关紧要，但仍必须填入有效图像，因为.char文件加载器需要它。

```
Character loot = new Character(ref game);
if (!loot.Load("dummydrop1.char"))
{
    MessageBox.Show("Error loading loot file");
    Application.Exit();
}
```

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_422_0.png)

图14.7 用于掉落战利品的虚拟角色。

```
loot.Position = new Point(8*32,2*32);
DropLoot(ref loot);
```

图14.8显示游戏正在运行，金币掉落在预期的位置（方块8,2）。没有出现的是“手斧”物品，但这是可以预料的，因为物品仅随机掉落，而金币总是会掉落。

## 设计宝藏掉落

将宝藏物品添加到地牢的最后一种方法是直接在关卡编辑器中完成——或者更具体地说，使用方块属性字段。我们已经看到如何使用Data1字段设置玩家的生成方块。可以编写类似的代码来查找物品掉落代码。在这种情况下，有一些决定需要做出

