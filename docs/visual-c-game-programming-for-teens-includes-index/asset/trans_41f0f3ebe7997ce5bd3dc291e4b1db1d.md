

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_335_0.png)

图 12.14
对敌对 NPC 进行攻击掷骰的演示。

而一些玩家可能会对战斗的缓慢节奏感到恼火并放弃
你的游戏。你必须在信息过载（TMI）和简化游戏性之间找到最佳平衡。

## 回合制战斗

当采用回合制战斗系统时，我们需要对输入系统进行一些小修改。在之前的示例中，我们使用空格键来触发名为 attackFlag 的标志，当释放空格键时，该标志设置为 false。这对实时战斗系统有效，但对回合制战斗系统无效。对于回合制战斗，我们需要等到用户释放攻击键。否则，必须使用某种计时机制，这可能会变得混乱。因此，这里是新的键盘代码——请注意 attackFlag 现在的处理方式。

```csharp
private void Form1_KeyDown(object sender, KeyEventArgs e)
{
    switch (e.KeyCode)
    {
        case Keys.Escape: gameover = true; break;
        case Keys.Up:
        case Keys.W: keyState.up = true; break;
        case Keys.Down:
        case Keys.S: keyState.down = true; break;
        case Keys.Left:
        case Keys.A: keyState.left = true; break;
        case Keys.Right:
        case Keys.D: keyState.right = true; break;
    }
}
```

```csharp
private void Form1_KeyUp(object sender, KeyEventArgs e)
{
    switch (e.KeyCode)
    {
        case Keys.Up:
        case Keys.W: keyState.up = false; break;
        case Keys.Down:
        case Keys.S: keyState.down = false; break;
        case Keys.Left:
        case Keys.A: keyState.left = false; break;
        case Keys.Right:
        case Keys.D: keyState.right = false; break;
        case Keys.Space: attackFlag = true; break;
    }
}
```

## 更多对话

我们需要再次使用 Dialogue 类来显示攻击结果。你现在可以看到 Dialogue 除了其原本用于与 NPC 对话的用途之外，还有多么有用！诚然，窗口目前还不够吸引人。我们需要向其添加更多配置选项，以便按钮看起来更好，并且高度会根据使用的按钮数量自动调整。但是，重要的是，我们有了一种与玩家交互的方式。在使用它之前，我们需要向 Dialogue 类添加一些新功能。看，我警告过你这很可能会

发生！但是，我们不可能预见未来需要对代码做哪些新事情，所以这是可以预料的。

如你所记得，Dialogue 类会显示对话窗口，直到点击按钮，然后将 Selection 属性设置为按钮编号。以前，Dialogue 类在做出选择后不会隐藏自身或重置任何属性。我们需要添加的新功能是一个 Visible 属性。

```csharp
private bool p_visible;
public bool Visible
{
    get { return p_visible; }
    set { p_visible = value; }
}
```

Draw() 函数在绘制任何内容之前会检查 p_visible。现在我们将能够持续更新 Dialogue 对象，并向玩家显示我们想要的内容，并根据需要选择性地显示它。

```csharp
public void Draw()
{
    if (!p_visible) return;
    ...
}
```

回到战斗演示 2 的主源代码。这里是新的 doUpdate() 函数，它现在处理滚动、英雄、怪物、攻击和对话。

```csharp
private void doUpdate()
{
    int frameRate = game.FrameRate();
    int ticks = Environment.TickCount;
    if (ticks > drawLast + 16)
    {
        drawLast = ticks;
        doScrolling();
        doHero();
        doMonsters();
        doAttack();
        doDialogue();
    }
}
```

```csharp
game.Print(0, 0, "Monsters in range: " +
monstersInRange.ToString());
game.Print(320, 570, "Press SPACE to Attack");
game.Update();
Application.DoEvents();
}
else Thread.Sleep(1);
}
```

doDialogue() 函数不会自动移动，但如果你愿意，可以使用该功能（有关详细信息，请参见第 15 章）。我希望战斗对话保持在同一位置。

```csharp
private void doDialogue()
{
dialogue.updateMouse(game.MousePos, game.MouseButton);
dialogue.setCorner(Dialogue.Positions.UpperRight);
dialogue.Draw();
if (dialogue.Selection > 0)
{
dialogue.Visible = false;
dialogue.Selection = 0;
}
}
```

doDialogue() 函数从主循环中持续调用，属性决定它应该做什么。要触发对话“弹出”，我们可以调用这个新的 showDialogue() 函数，它会自动使用两个按钮格式化对话：

```csharp
private void showDialogue(string title, string message,
string button1, string button2)
{
dialogue.Title = title;
dialogue.Message = message;
dialogue.NumButtons = 2;
dialogue.setButtonText(1, button1);
dialogue.setButtonText(2, button2);
dialogue.Visible = true;
}
```

## 攻击！

doAttack() 函数处理一回合战斗。嗯，从技术上讲，这只是半回合，因为 NPC 还不会反击。研究此函数中的计算，以了解护甲等级、攻击掷骰和伤害掷骰之间的关系。

```csharp
private void doAttack()
{
    const int DEF_ARMOR = 10;
    const int DEF_SHIELD = 0;
    const int WEAPON_DMG = 5;
    bool hit = false;
    bool critical = false;
    bool fail = false;
    int roll = 0;
    int AC = 0;
    int damage = 0;
    string text="";

    if (lattacking) return;

    //calculate target's AC
    AC = monsters[target].DEX + DEF_ARMOR + DEF_SHIELD;

    //roll a chance to hit for PC
    roll = game.Random(1, 20);
    text += "To-Hit Roll: " + roll.ToString();
    if (roll == 20)
    {
        //critical hit!
        hit = true;
        critical = true;
        text += " (CRITICAL!)\n";
    }
    else if (roll == 1)
    {
        fail = true;
        text += " (EPIC FAIL!)\n";
    }
    else
    {
    //normal hit
    roll += hero.STR;
    if (roll > AC) hit = true;
    text += " STR(" + hero.STR.ToString() + ") = " +
        roll.ToString() + "\n";
    }

    //did attack succeed?
    if (hit)
    {
    //calculate base damage
    damage = game.Random(1, 8);

    //add critical
    if (critical) damage *= 2;
    text += "Damage roll: " + damage.ToString() + "\n";

    //add STR
    damage += hero.STR;
    text += " STR(" + hero.STR.ToString() + ") = " +
        damage.ToString() + "\n";

    //add weapon damage (usually a die roll)
    damage += WEAPON_DMG;
    text += " weapon(" + WEAPON_DMG.ToString() + ") = " +
        damage.ToString() + "\n";

    //subtract AC
    damage -= AC;
    text += " - monster AC(" + AC.ToString() + ") = " +
        damage.ToString() + "\n";

    //minimal hit
    if (damage < 1) damage = 1;

    //show result
    text += "Attack succeeds for " + damage.ToString() +
        " damage.";
    }
    else
    text += "Attack failed.\n";
    showDialogue("Attack", text, "Attack", "Cancel");
}
```

## 面对你的敌人

不言而喻，攻击身后的敌人有点傻。不，这很荒谬。没有人能准确地向身后挥剑，更不用说向后射箭了。所以，游戏也不应该允许这样做！更糟糕的是，我们甚至可以在不朝怪物挥剑的情况下对其造成伤害。计算朝目标方向的代码类似于根据角色方向设置玩家动画的代码。`getTargetDirection()` 函数会将角色从当前角度“指向”目标。这也有助于让 NPC 互相对战，或者在与 NPC 交谈时让它们面对玩家。图 12.15 显示了战斗演示 3 运行新代码，使精灵相互面对。

### 提示

> 注意：这些示例中的代码并非旨在基于对第一个示例的逐步修改，而仅是为了在开发本章示例时显示最相关的代码。你希望打开每个示例的完整项目，并在研究文本时观察其运行。这些项目 _do_ 会朝着最终可用的战斗系统演进，但每个步骤的完整代码并未列出。

### 他往哪个方向走了？

计算从一个点到另一个点的方向的逻辑实际上只是关于蛮力 if 语句。首先，我们查看两个点的 X 位置，以找出目标是在源的左侧、右侧还是正对着源。然后，它检查 Y 位置以找出目标是在源的上方、下方还是正对着源。根据这些条件，我们将源设置为最接近目标位置的方向（在我们动画的 8 向方向限制内）。

```csharp
private int getTargetDirection(PointF source, PointF target)
{
```

