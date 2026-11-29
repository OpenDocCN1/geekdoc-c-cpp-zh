

```csharp
else if (hero.Y > 600 - 81) hero.Y = 600 - 81;

//orient the player in the right direction
if (keyState.up && keyState.right) heroDir = 1;
else if (keyState.right && keyState.down) heroDir = 3;
else if (keyState.down && keyState.left) heroDir = 5;
else if (keyState.left && keyState.up) heroDir = 7;
else if (keyState.up) heroDir = 0;
else if (keyState.right) heroDir = 2;
else if (keyState.down) heroDir = 4;
else if (keyState.left) heroDir = 6;
else heroDir = -1;
```

```csharp
//get the untimed core frame rate
int frameRate = game.FrameRate();
```

```csharp
//drawing code should be limited to 60 fps
int ticks = Environment.TickCount;
if (ticks > drawLast + 16)
{
    drawLast = ticks;
}
```

```csharp
//draw the tilemap
level.Draw(0, 0, 800, 600);
```

```csharp
//draw the hero
int startFrame = heroDir * 9;
int endFrame = startFrame + 8;
if (hero.Y > -1) hero.Animate(startFrame, endFrame);
hero.Draw();
```

```csharp
//print the stats
game.Print(700, 0, frameRate.ToString());
int y = 0;
game.Print(0, y, "Scroll " + level.ScrollPos.ToString());
y += 20;
game.Print(0, y, "Player " + hero.Position.ToString());
y += 20;

Point feet = HeroFeet();
```

```csharp
int tilex = (int)(level.ScrollPos.X + feet.X) / 32;
int tiley = (int)(level.ScrollPos.Y + feet.Y) / 32;
Level.tilemapStruct ts = level.getTile(tilex, tiley);
game.Print(0, y, "Tile " + tilex.ToString() + "," +
    tiley.ToString() + " = " + ts.tilenum.ToString());
y += 20;
if (ts.collidable)
{
    game.Print(0, y, "Collidable");
    y += 20;
}

if (ts.portal)
{
    game.Print(0, y, "Portal to " + ts.portalx.ToString() +
        "," + ts.portaly.ToString());
    portalFlag = true;
    portalTarget = new Point(ts.portalx - feet.X / 32,
        ts.portaly - feet.Y / 32);
    y += 20;
}
else
    portalFlag = false;

//highlight collision areas around player
game.Device.DrawRectangle(Pens.Blue, hero.Bounds);
game.Device.DrawRectangle(Pens.Red, feet.X + 16 - 1,
    feet.Y + 16 - 1, 2, 2);
game.Device.DrawRectangle(Pens.Red, feet.X, feet.Y, 32, 32);

//refresh window
game.Update();
Application.DoEvents();
}
else
{
    //throttle the cpu
    Thread.Sleep(1);
}
}
```

```csharp
//return bottom center position of hero sprite
//where feet are touching ground
private Point HeroFeet()
{
    return new Point((int)(hero.X + 32), (int)(hero.Y + 32 + 16));
}
}
```

## 升级！

本章对 Level 类和地下城爬行者游戏引擎代码都进行了重大改进，增加了检测可碰撞地块的代码，以及激活传送门的代码，使我们能够将玩家传送到新位置。虽然关卡编辑器提供了"portalfile"字段来实现传送到不同关卡文件中的位置，但我们将把该功能留到以后实现。信不信由你，我们现在已经拥有一个适合作为地下城爬行者游戏环境的游戏世界了！这意味着我们可以将注意力从游戏世界和关卡编辑转移到一个新主题——人类和怪物！

本页故意留空

## 第三部分

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_245_0.png)

## 探索地下城

本书的第三部分侧重于游戏性视角——创建让我们的地下城爬行者游戏栩栩如生的各个部分。到目前为止，我们一直专注于让东西显示在屏幕上并按预期工作，没有太多时间探索游戏性。现在我们拥有了游戏世界以及游戏所需的所有引擎级功能。本部分从创建角色编辑器并在游戏中使用自定义角色文件的章节开始。第11章和第12章接着通过探索对话系统、NPC和游戏的战斗方面来扩展角色内容。第13章和第14章开发了一个物品栏系统，使拾取宝藏和物品成为可能。最后，在最后两章中，开发了代码来填充地下城中的宝藏和怪物。

- 第10章：创建角色和怪物
- 第11章：对话：训练师、商人和NPC
- 第12章：战斗怪物、获得经验和升级
- 第13章：装备装备和拾取宝藏
- 第14章：填充地下城
- 第15章：世界的深处

本页故意留空

## 第10章

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_247_0.png)

## 创建角色和怪物

本章介绍使用自定义编辑器工具进行角色创建，并讨论基于角色种族、职业等的RPG通常关联的属性。你将学习如何获取角色类的设计，并通过将玩家角色的属性应用于战斗系统和任何传统RPG的其他方面（例如获得经验和升级）来在游戏中使用它们。其中一些问题将在即将到来的章节中更详细地处理，而在此处则为使用角色数据奠定了基础。角色编辑器使用与关卡编辑器相同的XML格式，因此我们将能够在新的 `Character` 类中使用类似代码来加载C#中的角色数据文件。

本章将涵盖以下内容：

- 角色类和属性
- 获得经验和升级
- 基础角色类
- 敌人和怪物类
- 在游戏中加载角色文件
- 角色美术

## 角色类和属性

之前的所有章节都专注于让完全动画化的玩家在滚动游戏世界中行走这一艰巨任务。动画和移动都应半现实，地块碰撞检测应防止玩家穿过实心且不可通行的地块（这仍然需要一些工作，但正在进展），以及使用传送门。既然这些基本问题已经解决，我们可以深入游戏设计以及战斗和NPC交互的细微差别。

### 属性

属性决定了角色在游戏中能做什么，无论是挥舞剑、射箭，还是防御他人的攻击。玩家属性是接下来角色创建过程中最重要的部分。

### 力量（STR）

力量代表角色携带重量和使用近战武器造成伤害的能力。它通常对使用近战武器的战士和圣骑士职业有好处。力量用于计算角色在命中成功时的攻击伤害（关于“命中”因素的详细信息，请参见“敏捷（DEX）”）。首先，玩家必须击中目标，然后才能计算伤害。因此，即使力量极高，如果敏捷太低，也很少会发挥作用。因此，这两个属性对近战战斗者都至关重要！STR对祭司（偏好智力）没什么用，对猎人（更依赖敏捷）也只有次要作用。

### 敏捷（DEX）

敏捷代表角色的敏捷性——手部的灵活运用。这影响有效使用近战武器和盾牌来格挡和招架攻击，以及使用弓等远程武器精准命中的能力。低DEX会导致角色有些笨拙，而高DEX意味着角色可以执行复杂动作（也许是双持武器）。敏捷决定战斗中的防御和命中几率因素。有关战斗计算的更多详细信息，请参见第12章“战斗怪物、获得经验和升级”。“命中几率”值会与防御者的防御值进行对抗，以确定攻击是否成功。因此，1级角色攻击20级角色几乎没什么用，因为他无法命中，更不用说造成伤害了。

### 耐力（STA）

耐力代表角色的耐力，即长时间继续进行某项活动的能力，并且直接用于计算生命值（健康）。高STA使角色能够在不休息的情况下进行漫长的战斗，而低STA会导致角色很快疲劳并在战斗中倒下。虽然每个职业都受益于耐力，但对近战角色来说更为重要，因为他们进行的是“近身”战斗。虽然低STA会导致猎人或祭司同样迅速倒下，但由于他们远程攻击，不太可能承受那么多打击。

### 智力（INT）

智力代表角色学习、记忆和解决问题的能力。祭司职业需要非常高的智力，而相对较低的智力在战士中很常见，因为在这些职业中，蛮力比智力更重要。此外，智力会影响击败敌人和完成任务等行为获得的经验量，因此智力高的角色升级会更快。这对远程职业很重要，因为他们通常战斗较少。

### 魅力（CHA）

魅力代表角色的吸引力，影响他人对角色的反应。高CHA吸引人，而低CHA排斥人——尽管在暴力的地下城爬行者世界中，“花美男子”对女士们也没什么用。相反，低CHA也代表不死僵尸等怪物的丑陋。CHA不仅仅代表角色或怪物的恐怖程度，而更多与个性和外貌吸引力相关。换句话说，危险生物（例如龙）也有可能很美丽。

### 生命值

生命值，或HP，代表角色拥有的健康量。HP最初（在1级时）通过将D8掷骰结果加到角色的耐力上来计算。

