

![](img/4f18c322037ed1f8f46837dd6e5e99d0_171_0.png)

每次你捡起一个袋子，得分就会增加 1。

金袋会在网格上的随机位置出现。

使用方向键移动海龟，尽可能多地捡起金币。快！你只有 2 秒钟时间到达袋子处。

背景图片显示了玩家可以移动到的方格。

图 11-8：帮助海龟尽可能多地抓取金袋

> 注意 网格是背景图片的一部分，但我们在图 11-8 中添加了 x 坐标和 y 坐标，以帮助你理解代码中使用的数字。请参考此图来想象海龟和金袋是如何移动的。

打开本章文件夹中的文件 GoldRush_Incomplete.sb。该文件夹中还包含此游戏所需的三张图片。按照接下来的四个步骤，逐步了解应用程序的代码。

### 步骤 1：启动代码

启动文件包含程序的主代码，如清单 11-5 所示。它准备游戏的用户界面，注册事件处理程序，并初始化游戏变量。该文件还包含你将添加的所有子程序的空占位符（未在清单 11-5 中显示）。

```
' GoldRush_Incomplete.sb
GraphicsWindow.Title = "GOLD RUSH"
GraphicsWindow.CanResize = "False"
GraphicsWindow.Width = 480
GraphicsWindow.Height = 360

path = Program.Directory
grid = Shapes.AddImage(path + "\\Grid.png")
player = Shapes.AddImage(path + "\\Turtle.png")
gold = Shapes.AddImage(path + "\\Gold.png")

' Places the player (turtle) near the middle
XP = 4 ' X-position (from 0 to 7)
YP = 3 ' Y-position (from 0 to 5)
Shapes.Move(player, XP * 60, YP * 60)

' Creates the score text shape (over a black rectangle)
GraphicsWindow.BrushColor = "Black"
Shapes.AddRectangle(90, 20)
GraphicsWindow.FontSize = 14
GraphicsWindow.BrushColor = "Red"
scoreID = Shapes.AddText("Score: 0") ' For now

' Registers two event handlers
GraphicsWindow.KeyDown = OnKeyDown
Timer.Tick = OnTick

' Initializes variables
Timer.Interval = 2000 ' Ticks every 2 sec
score = 0 ' Keeps track of player's score
bagCount = 0 ' Counts how many bags so far
```

### 清单 11-5：设置金币冲刺游戏

第 2–5 行将图形窗口的大小设置为与背景图片（grid.png）的大小匹配。第 7–10 行使用 Shapes 对象加载三张图片（背景网格、海龟和金袋），并保存返回的标识符。你稍后需要这些标识符来移动海龟和金袋。第 13–15 行将海龟放置在网格中间附近。请注意，网格上的每个方格为 60×60 像素。

第 18–22 行创建你将用来显示玩家得分的文本形状。屏幕左上角的黑色背景上以红色显示（参见图 11-8）。第 25–26 行注册两个事件处理程序。OnKeyDown 处理程序检查方向键，然后根据玩家的控制移动海龟。OnTick 处理程序处理 Timer 对象的 Tick 事件，以限制玩家到达每个袋子的时间。第 29 行将计时器间隔设置为 2 秒（2,000 毫秒），指示 Timer 对象每 2 秒触发一次 Tick 事件。然后代码将两个变量 score 和 bagCount 初始化为 0：score 用于跟踪玩家的得分（第 30 行），bagCount 用于跟踪到目前为止出现了多少个袋子（第 31 行）。

运行代码；你应该能看到海龟位于网格中间，金袋位于网格左上角的方格中，得分文本显示 0。

### 步骤 2：移动海龟

要在玩家按下方向键时移动海龟，请添加清单 11-6 中的代码：

```
Sub OnKeyDown
  key = GraphicsWindow.LastKey
  If (key = "Up") And (YP > 0) Then
    YP = YP - 1
  ElseIf (key = "Down") And (YP < 5) Then
    YP = YP + 1
  ElseIf (Key = "Left") And (XP > 0) Then
    XP = XP - 1
  ElseIf (Key = "Right") And (XP < 7) Then
    XP = XP + 1
  EndIf
  Shapes.Move(player, XP * 60, YP * 60)
  CheckTouch() ' Checks if the player touched the bag
EndSub
```

### 清单 11-6：玩家按下方向键时移动海龟

网格有八个水平方向和六个垂直方向的方格。水平方向的方格编号为 0 到 7，垂直方向的方格编号为 0 到 5。这意味着 XP 变量（玩家的 x 位置）可以取 0 到 7 之间的任何值，YP 变量（玩家的 y 位置）可以取 0 到 5 之间的任何值。OnKeyDown 子程序使用 If/ElseIf 链来检查按下的键是否是四个方向键之一。如果在海龟位于图形窗口内时按下了其中一个方向键，子程序会根据按下的方向键调整 XP 或 YP。

例如，第 3 行和第 4 行检查玩家是否按下了上方向键，如果海龟尚未到达顶部边缘，海龟就会向上移动一个方格。你可以通过将方格编号乘以 60（因为每个方格为 60 像素）来找到网格上的精确位置（以像素为单位），这就是第 12 行所做的操作。然后代码会调用 CheckTouch() 子程序，以检查玩家是否触碰了金袋。

再次运行应用程序以检查你刚刚添加的代码。你应该能够使用键盘上的方向键在方格网格上移动海龟。它活过来了！

### 步骤 3：移动金袋

现在你将添加 OnTick 处理程序来创建时间限制，以及将金袋移动到新位置的代码。将清单 11-7 中的子程序添加到你的程序中：

```
Sub OnTick ' Timer expires
  NewRound()
EndSub
```

### 清单 11-7：OnTick 子程序

如前所述，金袋会在随机位置出现，并给玩家 2 秒钟时间抓取它。如果计时器过期，玩家就会输掉，因为他们没有及时抓住袋子。在这种情况下，OnTick 处理程序会调用 NewRound() 子程序（第 2 行）来开始另一轮游戏。NewRound() 子程序如清单 11-8 所示。将其添加到你的程序中。

```
Sub NewRound
  bagCount = bagCount + 1
  If (bagCount < 20) Then
    XG = Math.GetRandomNumber(8) - 1   ' From 0 to 7
    YG = Math.GetRandomNumber(6) - 1   ' From 0 to 5
    Shapes.Move(gold, XG * 60, YG * 60)
    CheckTouch()
  Else
    Shapes.Remove(gold)   ' Deletes the gold bag shape
    GraphicsWindow.KeyDown = OnGameOver   ' Do nothing
    Timer.Tick = OnGameOver   ' Do nothing
  EndIf
EndSub
```

### 清单 11-8：计时器过期时开始新一轮

NewRound 子程序首先将 bagCount 增加 1（第 2 行）；bagCount 只是计算到目前为止出现了多少个袋子。计划是向玩家显示总共 20 个袋子。如果尚未显示总共 20 个袋子（第 3 行），子程序会为袋子选择一个随机位置（第 4–5 行），然后将袋子移动到图形窗口中的该位置（第 6 行）。我们在 CheckTouch() 子程序中使用变量 XG 和 YG（用于金袋的 x 位置和 y 位置）。移动袋子后，代码会调用 CheckTouch() 来查看袋子是否正好放在了玩家上方（第 7 行）——多幸运啊！如果 bagCount 超过 20（第 8 行），我们就删除金袋形状（第 9 行），并为 KeyDown 和 Tick 事件注册 OnGameOver 处理程序，这是一个没有语句的子程序，以结束游戏。然后，当玩家按下方向键，或者在第 20 个袋子出现后计时器过期时，什么都不会发生。当然，这可能会让用户感到惊讶。结束游戏还有其他方法，但如果你想稍后更改，我们将此留给你的想象力。

```
Sub OnGameOver
EndSub
```

### 清单 11-9。OnGameOver 子程序

如果此时运行游戏，金袋应该每 2 秒在网格上移动到随机位置。你仍然可以使用方向键移动海龟。在 20 个袋子出现后，金袋会消失，方向键将不再移动海龟。在测试此游戏时，你可能会决定给用户更多时间来捡起袋子，或者删除袋子可能正好出现在玩家上方的幸运功能。随意尝试此代码，直到你觉得你的游戏好玩为止。

