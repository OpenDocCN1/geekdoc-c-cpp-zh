

在这本书中，我们将子程序的名称以大写字母开头。我们还会将所有子程序写在每个主程序的底部。我们建议你在自己的程序中遵循同样的做法：这将帮助你保持条理！

## 子程序输入和输出

你可以把子程序看作是一个为主程序提供服务的小程序。当主程序需要该服务时，它会准备子程序所需的输入，然后调用子程序开始工作。子程序运行，将其输出保存在一些变量中，然后返回到主程序。当主程序继续时，它会查看来自子程序的任何新信息，然后使用这些数据来决定下一步该做什么。

Small Basic 不允许你在括号之间向子程序传递参数（就像你对对象方法所做的那样，例如 GraphicsWindow 的 DrawLine() 方法）。它也不定义直接返回值的子程序（就像 Math.Round() 方法所做的那样）。因此，你需要使用变量在主程序和子程序之间传递数据。让我们看看它是如何工作的。

好消息！你从 Moneybags 叔叔那里继承了一块土地（图 10-3）。但在你出售之前，你需要知道土地的面积。该图还展示了海伦公式，它根据三角形三边的长度计算三角形的面积。如果你不熟悉这个公式，不要担心；你不需要完全理解某样东西才能使用它（否则大多数人都不被允许使用厕所了）。

![](img/4f18c322037ed1f8f46837dd6e5e99d0_146_0.png)

图 10-3：计算你继承的那块土地的面积

因为土地由两个三角形组成，你可以计算这些三角形的面积，然后将它们相加。按照清单 10-3 进行操作，并注意我们如何将计算三角形面积（海伦公式）的代码放在一个子程序中。

```
1 ' LandArea.sb
2 ' Calculates the area of the first triangle
3 side1 = 7
4 side2 = 20.6
5 side3 = 25
6 TriangleArea()
7 totalArea = area ' Saves the result from the subroutine call
8
9 ' Calculates the area of the second triangle
10 side1 = 30
11 side2 = 14
12 side3 = 22.3
13 TriangleArea()
14 totalArea = totalArea + area ' Adds the new area
15
16 totalArea = Math.Round(totalArea * 100) / 100 ' Rounds the answer
17 TextWindow.WriteLine("Area = " + totalArea + " square meters")
18
19 ' Subroutine: computes the area of a triangle given its three sides
20 ' Inputs: side1, side2, and side3; the length of the three sides
21 ' Outputs: area; the area of the triangle
22 ' Temporary variables: s; the semiperimeter
23 Sub TriangleArea
24   s = 0.5 * (side1 + side2 + side3)
25   area = Math.SquareRoot(s * (s - side1) * (s - side2) * (s - side3))
26 EndSub
```

## 清单 10-3：多次调用子程序

此程序的输出如下：

```
Area = 208.63 square meters
```

主程序设置第一个三角形三边的长度（第 3–5 行），然后调用 TriangleArea() 子程序（第 6 行）。子程序（第 23–26 行）将计算出的面积保存在名为 area 的变量中。子程序调用后，主程序将第一个面积存储在 totalArea 变量中（第 17 行）。然后主程序设置用于计算第二个三角形面积的值（第 10–12 行）并再次调用子程序（第 13 行）。当子程序结束时，主程序将新面积添加到 totalArea（第 14 行）。主程序随后对答案进行四舍五入（第 16 行）并显示它（第 17 行）。

TriangleArea() 子程序使用一个名为 s 的临时变量来存储半周长，即当前图形的周长（第 24 行）。注意此变量如何在第 25 行用于计算面积。此变量不打算由主程序使用，主程序只关心 area 变量。但主程序知道它（例如，它可以显示该变量）。因为你的子程序可以更改属于主程序的变量，所以请务必仔细且清晰地命名你的变量。例如，如果 s 变量看起来令人困惑，请将其重命名为 semiperimeter，这样你就会记得它的作用。

## 试一试 10-2

Moneybags 叔叔又给你留了一块土地（图 10-4）！更新清单 10-3 中的程序以计算其面积（所有尺寸均以米为单位）。

![](img/4f18c322037ed1f8f46837dd6e5e99d0_148_0.png)

图 10-4：你的新土地

## 嵌套子程序

如果你的家务是打扫房子，你可以通过与妹妹达成协议让她擦窗户，并让你的狗清理桌子下的地板来获得帮助。同样，子程序可能会调用其他子程序来帮助它完成较大工作的一部分。在图 10-5 中，主程序调用一个子程序 SubA()，然后它又调用另一个子程序 SubC()。从其他子程序调用的子程序称为嵌套子程序。

![](img/4f18c322037ed1f8f46837dd6e5e99d0_148_1.png)

图 10-5：说明嵌套子程序

> 注意 如果你的程序包含许多子程序，你可以按任何喜欢的顺序将这些子程序放在程序的末尾。例如，将 SubA() 的代码放在 SubB() 之前或之后都无关紧要。重要的是你调用这些子程序的顺序，而不是你在代码中放置它们的位置！

要尝试这个概念，你将在 Pepper Dare（一个刺激的运气游戏）中与电脑对战。当游戏开始时，玩家会拿到 10 张面朝下的想象中的卡片。其中一张卡片上有一个墨西哥辣椒；其余的是空白的。玩家选一张卡，希望是空白的。如果玩家选到有墨西哥辣椒的卡片，玩家就得吃一个辣椒，电脑获胜！如果玩家没有拿到辣椒卡，电脑就轮到它了。当玩家或电脑吃掉辣椒并跑去喝水时，游戏结束。将清单 10-4 中的主程序输入到 Small Basic 中。你稍后会添加子程序。

```
' PepperDare.sb
player = 1 ' 1 for player, 2 for computer
pepper = Math.GetRandomNumber(10) ' Which card has the pepper

Again:
' Pick() ' Updates the two variables: card and name
If (card = pepper) Then
TextWindow.WriteLine("Hot tamale, it's a pepper! ")
TextWindow.WriteLine(name + " wins!")
Goto Again
Else
TextWindow.WriteLine("The card is blank. ")
TextWindow.WriteLine("You put it back in and shuffle the deck. ")
TextWindow.WriteLine("")
player = 3 - player ' Switches the player
Goto Again
EndIf
```

## 清单 10-4：设置 Pepper Dare

游戏首先将 player 变量设置为 1 以让你先手（第 2 行）。然后它随机从 10 张卡片中选出 1 张作为带有墨西哥辣椒的卡片（第 3 行）。然后它开始一个循环（第 5–17 行）来轮流进行。在每一轮中，游戏通过调用 Pick() 子程序为玩家（或电脑）随机选一张卡片（第 6 行）。如果选中的卡片上有辣椒（第 7 行），游戏会显示获胜者的名字（第 9 行）。否则，它会显示 "卡片是空白的。你把它放回去并洗牌。"（第 12–13 行）以表明玩家（或电脑）选了一张空白卡片。然后游戏切换到下一位玩家（第 15 行）并返回开始新一轮（第 16 行）。第 12 行的语句是这样工作的：如果 player 是 1（你，用户），那么 3 – 1 就是 2（切换到电脑的回合）；如果 player 是 2（电脑），那么 3 – 2 就是 1（切换回用户的回合）。接下来，你将把清单 10-5 中的 Pick() 子程序添加到程序的底部：

```
1 Sub Pick
2 If (player = 1) Then
3 name = "The computer"
4 TextWindow.WriteLine("Your turn. Pick a card.")
5 Else
6 name = "The player"
7 TextWindow.WriteLine("The computer picks a card.")
8 TextWindow.WriteLine("")
9 EndIf
10 TextWindow.Write("Press any key...")
11 TextWindow.PauseWithoutMessage()
12 TextWindow.WriteLine("")
13
14 card = Math.GetRandomNumber(10) ' Picks a random card
15 Animate() ' Animates the delay in picking a card
16 EndSub
```

## 清单 10-5：Pepper Dare 的 Pick() 子程序

子程序首先检查当前玩家（你或电脑），然后设置 name 变量（第 5 和 6 行）。接下来，它要求你按任意键让你或电脑选一张卡片（第 10–12 行）。然后它随机选一张卡片（第 14 行）并调用嵌套的 Animate() 子程序来在文本窗口中动画显示一个箭头。

现在将清单 10-6 中的 Animate() 子程序添加到程序的底部：

```
1 Sub Animate
2 For N = 1 To card
3 TextWindow.Write("")
4 Program.Delay(100)
5 EndFor
6 TextWindow.Write("-> ")
7 EndSub
```

## 清单 10-6：用于动画显示延迟的子程序

这里不用担心 For 循环。你将在第 13 章中深入了解它。目前，这段代码只是缓慢打印一个可变长度的箭头。以下是完成的 Pepper Dare 程序的示例运行：

```
Your turn. Pick a card.
Press any key...
----> The card is blank. You put it back in and shuffle the deck.

The computer picks a card.
[Press any key...]
-------> The card is blank. You put it back in and shuffle the deck.

Your turn. Pick a card.
[Press any key...]
--------> Hot tamale, it's a pepper! The computer wins!
```

> 注意 子程序不仅可以调用其他子程序，还可以调用自身（这称为递归）！请参阅在线资源以了解更多信息。

