

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_342_0.png)

图 12.15
此演示展示了如何让精灵相互面对以进行战斗。

```csharp
int direction = 0;
if (source.X < target.X - 16)
{
    //facing eastward
    if (source.Y < target.Y - 8)
        direction = 3; //south east
    else if (source.Y > target.Y + 8)
        direction = 1; //north east
    else
        direction = 2; //east
}
else if (source.X > target.X + 16)
{
    //facing westward
    if (source.Y < target.Y - 8)
        direction = 5; //south west
    else if (source.Y > target.Y + 8)
        direction = 7; //north west
    else
        direction = 6; //west
}
else
{
    //facing north or south
    if (source.Y < target.Y - 8)
        direction = 4; //south
    else if (source.Y > target.Y + 8)
        direction = 0; //north
}
return direction;
}
```

使用此函数，我们可以修改 doMonsters()，使当玩家触发攻击时，PC 和 NPC 相互面对！效果比之前的示例有了很大改进。

```csharp
//is player trying to attack this monster?
if (dist < ATTACK_RADIUS)
{
    game.Device.DrawEllipse(new Pen(Brushes.Blue, 2.0f),
        monsterCenter.X - 24, monsterCenter.Y, 48, 48);
    if (attackFlag)
    {
        attacking = true;
        target = n;
        attackFlag = false;
    }

    //make PC and NPC face each other
    int dir = getTargetDirection(monsterCenter, hero.CenterPos);
    monsters[target].Direction = dir;
    monsters[target].Draw();

    dir = getTargetDirection(hero.CenterPos, monsterCenter);
    hero.Direction = dir;
    hero.Draw();

    break;
}
```

## 角色变更

Character 类需要进行一项小更改，以支持强制精灵相互面对的功能。原先的单个 Character.Draw() 函数被以下三个版本取代：

```csharp
public void Draw()
{
    Draw((int)p_position.X, (int)p_position.Y);
}
public void Draw(PointF pos)
{
    Draw((int)pos.X, (int)pos.Y);
}
public void Draw(int x, int y)
{
    int startFrame, endFrame;
    switch (p_state)
    {
    case AnimationStates.Walking:
        p_walkSprite.Position = p_position;
        if (p_direction > -1)
        {
            startFrame = p_direction * p_walkColumns;
            endFrame = startFrame + p_walkColumns - 1;
            p_walkSprite.AnimationRate = 30;
            p_walkSprite.Animate(startFrame, endFrame);
        }
        p_walkSprite.Draw(x,y);
        break;
    case AnimationStates.Attacking:
        p_attackSprite.Position = p_position;
        if (p_direction > -1)
        {
            startFrame = p_direction * p_attackColumns;
            endFrame = startFrame + p_attackColumns - 1;
            p_attackSprite.AnimationRate = 30;
            p_attackSprite.Animate(startFrame, endFrame);
        }
        p_attackSprite.Draw(x,y);
        break;
    case AnimationStates.Dying:
        p_dieSprite.Position = p_position;
        if (p_direction > -1)
        {
            startFrame = p_direction * p_dieColumns;
            endFrame = startFrame + p_dieColumns - 1;
            p_dieSprite.AnimationRate = 30;
            p_dieSprite.Animate(startFrame, endFrame);
        }
        p_dieSprite.Draw(x,y);
        break;
    }
}
```

## 基于状态的战斗

战斗系统现在已足够复杂，需要一个状态变量。之前，一个名为 attacking 的 bool 变量仅跟踪战斗是否应发生。现在，战斗需要涉及几个步骤：

- 1. 玩家触发攻击
- 2. 攻击引入
- 3. 攻击开始
- 4. 报告攻击结果

此枚举将处理战斗系统中的四个状态：

```csharp
public enum AttackStates
{
    ATTACK_NONE,
    ATTACK_TRIGGER,
    ATTACK_ATTACK,
    ATTACK_RESULT,
}
```

这是我们将用来跟踪战斗系统当前状态的变量：

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_346_0.png)

图 12.16
新的基于状态的战斗系统放慢了节奏并改善了游戏体验。

```csharp
AttackStates attackState = AttackStates.ATTACK_NONE;
```

在为这个 Combat demo 4 项目的战斗引擎添加状态完成后（如图 12.16 所示），游戏将允许你通过点击攻击按钮，对敌人发起独立的单次攻击。

## 对话改进

既然我们为战斗使用了基于状态的系统，就需要修改游戏代码的其他部分以使其也能正确工作：即，Dialogue 类。

之前，我们只需查找鼠标点击来触发按钮选择事件。

现在，这行不通了，因为对话框会被反复更新，因此在按住按钮时，一次鼠标点击会被视为多次点击。

无论你按下和释放鼠标按钮有多快，它都会捕获多个事件，因为循环以 60 fps 运行。

我们需要做的是查找按钮释放事件，而不是点击事件。

需要一个新变量：

```csharp
private MouseButtons p_oldMouseBtn;
```

在更新鼠标时，我们还需要跟踪之前的点击状态：

```csharp
public void updateMouse(Point mousePos, MouseButtons mouseBtn)
{
    p_mousePos = mousePos;
    p_oldMouseBtn = p_mouseBtn;
    p_mouseBtn = mouseBtn;
}
```

并且已对 Dialogue.Draw() 函数做出了此更改：

```csharp
//clicked on this button?
if (p_mouseBtn == MouseButtons.None && p_oldMouseBtn == MouseButtons.Left)
    p_selection = n;
else
    p_selection = 0;
```

## 接入攻击状态

我不会逐行讲解下一个示例，但可以肯定的是，为了将战斗系统迁移到基于状态的系统，进行了大量更改。

最重要的更改是对 doMonsters() 和 doCombat() 进行的，主要涉及检查当前状态并适当采取行动。

例如，在 doMonsters() 中，代码不再简单地将目标设置为玩家靠近的任何怪物而不顾之前选定的怪物，而是现在会检查玩家是否已经在战斗中。

```csharp
if (attackState == AttackStates.ATTACK_NONE)
{
    if (attackFlag)
    {
        attackState = AttackStates.ATTACK_TRIGGER;
        target = n;
        attackFlag = false;
        dialogue.Visible = true;
    }

    //make PC and NPC face each other
    int dir = getTargetDirection(monsterCenter, hero.CenterPos);
    monsters[target].Direction = dir;
    monsters[target].Draw();

    dir = getTargetDirection(hero.CenterPos, monsterCenter);
    hero.Direction = dir;
    hero.Draw();

    break;
}
}
```

另外，在循环处理完所有怪物后，如果玩家走开了或取消了战斗，我们需要重置战斗。

新的 attackText 变量在 Form1 中定义为字符串。

```csharp
if (monstersInRange == 0)
{
    target = 0;
    attackText = "";
    dialogue.Visible = false;
    attackState = AttackStates.ATTACK_NONE;
}
```

同样，对 doAttack() 也做了一些重大更改，以支持新的基于状态的战斗系统。

以下是该函数的新代码。doAttack() 中之前的所有代码现在仅包含在 ATTACK_ATTACK 状态条件内。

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

    if (dialogue.Selection == 2)
    {
        attackState = AttackStates.ATTACK_NONE;
        return;
    }
}

switch (attackState)
{
    case AttackStates.ATTACK_NONE:
        break;

    case AttackStates.ATTACK_TRIGGER:
        if (target > 0)
        {
            text = "You are facing a " + monsters[target].Name +
                ". " + monsters[target].Description;
            showDialogue("Prepare to Attack", text, "ATTACK",
                "CANCEL");
        }

        if (dialogue.Selection == 1)
        {
            attackState = AttackStates.ATTACK_ATTACK;
            break;
        }

    case AttackStates.ATTACK_ATTACK:
        //calculate target's AC
        AC = monsters[target].DEX + DEF_ARMOR + DEF_SHIELD;

        //calculate chance to hit for PC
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
```

