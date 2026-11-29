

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

## 意外发现战利品

Looting 演示项目中的 doTreasure() 函数应该非常眼熟！它基本上与上一章中的 doMonsters() 函数相同！当然，有一些区别，因为我们并不真的与宝藏战斗，而是拾取它。因此，我们没有名为 fightRadius 的变量，而是有 lootRadius，也没有 monsterCenter，而是有 itemCenter。不过，逻辑有些复杂。我不想让它过于复杂，但结果就是这样，主要是因为对话框的工作方式。我们通常不能只说“向玩家显示这条消息”然后就不管了——我们必须等待玩家点击按钮，然后隐藏对话框窗口。图 13.2 显示地面上有一堆金币，玩家脚下有一个被高亮显示。这段代码的一个有趣副作用是，你可以拾取许多物品而无需关闭窗口（使用 OK 按钮），它只会显示下一个被拾取物品的名称。

图 13.3 是玩家拾取金币时显示的消息（通过 Dialogue 类）。金币是一种特殊情况，必须与普通物品不同地处理，因为它不会添加到背包中，只是添加到 Player.Gold 属性。

doTreasure() 中的第二种情况发生在玩家站在可拾取的真实物品上方时。如果是这种情况（而不是金币），将显示一条关于物品的消息。你还记得第 12 章中的 Item.Summary 属性吗？我们使用它来显示关于物品的简要信息，包括它为玩家提供的任何增益以及任何攻击或防御值。这个方便的属性在这里也非常有用，可以让玩家一眼看出物品能为他做什么。图 13.4 显示拾取物品后的消息。请注意，这是角色编辑器文件中显示的掉落物品！

以下是 doTreasure() 函数。幸运的是，代码中有很多注释，所以你应该能看懂每个代码部分的作用。请记住，此函数会查看宝藏容器中 *所有* 的物品（有趣的变量名，你不觉得吗？）。这段代码的另一个有趣之处是，如果背包已满，它会阻止玩家拾取更多物品！这多酷啊？而且我们的背包系统仍处于原型阶段。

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

图 13.2
当玩家走过掉落的物品时，它们会被高亮显示。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_373_0.png)

图 13.3
拾取的金币数量在角色编辑器中指定。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_374_0.png)

图 13.4
这个掉落物品对应角色编辑器中选中的“小型盾牌”。

## Items 类

Items 类是一个用于处理物品数据库的辅助类。Items 类会读取整个 .item 文件，用于在怪物被杀死时掉落物品，以及在玩家背包中显示物品。因此，这个类非常重要——它通过提供一个名为 getItem() 的非常有用的辅助函数，使我们的主代码保持整洁。在程序初始化期间使用此类创建对象时，请务必使用 Load() 加载游戏所需的 .item 文件。这应该是你在角色编辑器中用来指定掉落物品的同一个 .item 文件。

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

## Character 类

本章需要一个稍作改进的角色编辑器。你还记得目前为止一直未使用的三个掉落物品字段吗？现在我们终于可以启用这三个下拉组合框控件，并用物品数据库中的物品填充它们了。事情开始变得非常有趣了！我稍后会向你展示结果。Character 类已做一些更改，以支持现在可用的三个掉落物品字段。查看 Character.cs 以了解完整的新类。由于这些更改，使用旧版角色编辑器保存的 .char 文件会生成错误。请使用新角色编辑器将你创建的任何角色保存为新格式。图 13.5 显示了新角色编辑器。嗯，它还是那个老编辑器，但现在三个物品掉落字段可以正常工作了！看看物品名称和数量：一个“小型盾牌。”

请记住这一点，因为我稍后会在游戏中向你展示这个物品。还要注意金币字段：最小值（5）到最大值（10）。这是怪物被杀死时会掉落的随机金币数量。你可以在这里使用任何你想要的数量，但请确保掉落的金币与出售玩家装备（并且很可能也会购买他们掉落物品）的商人处的物品价格保持一致。如果你最棒的史诗之剑售价 250 金币，而典型的骷髅战士掉落 10–20 金币，那么玩家将在几分钟内赚到足够购买游戏中最佳武器的钱！我认为许多怪物需要设置为 0 到 1 的金币范围，这样只有 25% 的时间会掉落一个金币。（在掉落物品代码中，随机数确保物品只以这个比例掉落——这甚至可能太高了！当游戏测试显示怪物掉落的装备远远过多，导致玩家很快变得非常富有时，这是可能需要调整的因素之一。你希望玩家感到吃力！如果游戏太快变得太简单，你的玩家会对它感到厌倦。）

