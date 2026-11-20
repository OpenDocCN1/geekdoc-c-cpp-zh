

## 编程挑战

- 1. 编写一个程序，用线段连接以下六个点：(20, 110)、(110, 50)、(10, 50)、(100, 110)、(60, 20)、(20, 110)。你得到了什么形状？

- 2. 以下程序的输出是什么？

```
GraphicsWindow.DrawLine(50, 18, 61, 37)
GraphicsWindow.DrawLine(61, 37, 83, 43)
GraphicsWindow.DrawLine(83, 43, 69, 60)
GraphicsWindow.DrawLine(69, 60, 71, 82)
GraphicsWindow.DrawLine(71, 82, 50, 73)
GraphicsWindow.DrawLine(50, 73, 29, 82)
GraphicsWindow.DrawLine(29, 82, 31, 60)
GraphicsWindow.DrawLine(31, 60, 17, 43)
GraphicsWindow.DrawLine(17, 43, 39, 37)
GraphicsWindow.DrawLine(39, 37, 50, 18)
```

- 3. 以下程序的输出是什么？

```
GraphicsWindow.DrawRectangle(10, 10, 90, 50)
GraphicsWindow.DrawRectangle(15, 60, 75, 4)
GraphicsWindow.DrawRectangle(34, 64, 6, 6)
GraphicsWindow.DrawRectangle(74, 64, 6, 6)
GraphicsWindow.DrawRectangle(30, 70, 75, 10)
GraphicsWindow.DrawRectangle(20, 80, 80, 2)
```

- 4. 你家里最奇怪的东西是什么？使用 DrawLine() 方法绘制它。

以下问题为你展示了一个网格，以便于你绘制图形。每个网格方块的大小为 20 像素。

- 5. 编写一个程序，绘制这颗星星。

![](img/4f18c322037ed1f8f46837dd6e5e99d0_52_0.png)

- 6. 编写一个程序，绘制这座银行，使用你喜欢的任何颜色。

![](img/4f18c322037ed1f8f46837dd6e5e99d0_53_0.png)

- 7. 编写一个程序，绘制一辆像这样的卡车。

![](img/4f18c322037ed1f8f46837dd6e5e99d0_53_1.png)

- 8. 编写一个程序，绘制一个像这样的交通信号灯。

![](img/4f18c322037ed1f8f46837dd6e5e99d0_53_2.png)

- 9. 编写一个程序，绘制一列像这样的火车。

![](img/4f18c322037ed1f8f46837dd6e5e99d0_53_3.png)

- 10. 编写一个程序，绘制以下形状。

![](img/4f18c322037ed1f8f46837dd6e5e99d0_54_0.png)

- 11. 编写一个程序，绘制一个人。

![](img/4f18c322037ed1f8f46837dd6e5e99d0_54_1.png)

- 12. 编写一个程序，绘制一个类似这样的足球场。

![](img/4f18c322037ed1f8f46837dd6e5e99d0_54_2.png)

卡住了？查看 http://www.nostarch.com/smallbasic/ 获取解决方案！参见第 3 章资源与复习指南，了解更多面向教师和学生的资源与复习问题。

## 使用变量

![](img/4f18c322037ed1f8f46837dd6e5e99d0_56_0.png)

你是否曾想成为医生、宇航员、消防员、动画师、市长、植物学家或忍者？如果你可以同时成为他们所有人，但一次只能成为其中一个，那会怎样？变量在你的程序中可以是任何东西，比如字符串或数字，但一次只能是一个东西。例如，一个猜数字游戏可能会要求玩家输入他们的名字（一个字符串），然后使用玩家输入的名字向玩家问好。接下来，程序可能会要求他们输入游戏的第一个猜测（一个数字），然后检查他们是否猜对了。

为了让游戏正常工作，它必须记住或存储玩家输入的数据。它还可能需要跟踪玩家猜出秘密数字用了多少轮。你可以使用变量来完成所有这些！

在本章中，你将学习如何定义变量并使用它们来存储文本或数字。然后，你将在解决实际问题的程序中使用变量。

### 什么是变量？

变量用于存储值，比如数字或文本。你可以把它想象成如果你是海盗，会如何使用宝箱来存放贵重物品。把变量看作一个盒子。你可以把不同的东西放进盒子里，以备后用。你可以改变变量的值，就像你可以往盒子里放新东西，比如你的口香糖收藏一样。变量之所以被称为变量，是因为它们的内容可以变化。

在 Small Basic 中创建变量，请使用如下赋值语句：

```
treasureChest = "My booty!"
```

这条语句创建了变量 treasureChest 并将其赋值为字符串 "My booty!"。等号是赋值运算符。第一次将信息赋值给变量称为初始化变量。

现在让我们探讨如何在程序中使用变量。起锚啦！

### 使用变量的基础

卡伦有 12 只填充熊。她的妹妹琳达只有一半那么多。琳达有多少只熊？你可以在脑海中或用计算器做这道数学题，但让我们按照清单 4-1 来用 Small Basic 的方式解决这个问题！

```
' Variables.sb
' Karen has 12 bears
karenBears = 12
lindaBears = karenBears / 2 ' Linda has half as many bears as Karen

TextWindow.Write("Karen's " + karenBears + " bears aren't as ")
TextWindow.WriteLine("fancy as Linda's " + lindaBears + " bears!")
```

清单 4-1：演示变量

第 2 行的语句 karenBears = 12 创建了一个名为 karenBears 的变量，并将值 12 赋给它。第 3 行将 karenBears 除以 2，然后将结果存储在一个名为 lindaBears 的新变量中。当第 3 行运行时，lindaBears 保存的值是 12 / 2，即 6。

第 5 行输出字符串 "Karen's "，然后加号将 karenBears 的值（即 12）连接在字符串后面。然后它在 12 后面连接 " bears aren't as "。（关于连接的复习，请参阅“连接字符串”在第 18 页。）同样，第 6 行输出字符串 "fancy as Linda's "，然后输出变量 lindaBears 中存储的值。最后，它添加 " bears!"。

现在，让我们运行程序来看看结果。你应该看到：

```
Karen's 12 bears aren't as fancy as Linda's 6 bears!
```

尝试更改 karenBears 中的值并再次运行程序，看看会发生什么。很酷，对吧？更改 karenBears 的值也会更改 lindaBears 的值。变量可以让你的编程生活轻松得多！

让我们来看看一些你在想要使用自己的变量时需要知道的其他重要概念。

### 将表达式赋值给变量

算术表达式是变量、运算符和数字的组合。它们可以是常数（如 6、6.8 或 -10）、算术运算（如 3 + 6 或 10 / 3）或代数表达式（karenBears / 2）。在 Small Basic 中求值算术表达式就像在数学中求值表达式一样。例如，表达式 4 * 3 + 6 / 2 的求值结果为 (4 × 3 + 6) ÷ 2 = 12 + 3 = 15。你也可以在表达式中使用括号来决定运算顺序。

你可以使用赋值语句将变量设置为算术表达式的结果。你的程序获取等号右侧的值，并将该值赋给等号左侧的变量。你在清单 4-1 中已经这样做了；让我们在此基础上编写更多设置为算术表达式的变量！

这里有一个示例：

```
barbies = 5        ' You have 5 Barbies
ponies = barbies + 7   ' You have 7 More My Little Ponies than Barbies
donate = (barbies * ponies) / 10 ' Total toys you need to donate
```

当你运行这个程序时，变量 barbies、ponies 和 donate 分别为 5、12 和 6。是时候捐赠 6 个玩具了！

你需要在赋值运算符左侧设置变量，就像你在迄今看到的每个赋值示例中所做的那样。所以这个语句是不正确的：

```
5 = barbies   ' This is backwards, like the Twilight Zone
```

自己试着运行一下，看看是否会报错！

### 将变量传递给方法

方法的参数可以是常量、变量，甚至是表达式。例如，以下语句中 WriteLine() 的参数是一个算术表达式：

```
TextWindow.WriteLine((3 * x + y) / (x - y))
```

如果 x = 7 且 y = 5，这条语句会在屏幕上显示 13。看看你能否想出如何编写和运行这段代码。记得先设置 x 和 y！

### 更改变量的值

当你在程序中创建一个新变量时，你使用赋值运算符为其赋予初始值。你也可以使用赋值运算符更改现有变量的值，这会覆盖旧值，如下所示：

```
ferrets = 5
ferrets = 15
TextWindow.WriteLine("There are " + ferrets + " ferrets in my bed!")
```

这个示例中的第一行创建了一个名为 ferrets 的新变量并将 5 赋给它，但第二行将其值更改为 15。因此，WriteLine 语句将输出 "There are 15 ferrets in my bed!"！

幕后，变量 ferrets 指向计算机内存中的一个存储区域。当你写 ferrets = 15 时，你告诉 Small Basic 进入为 ferrets 预留的内存空间，并将 5 替换为 15。当你显示 ferrets 的值时，你会获取该时刻存储在该空间中的任何内容。

你也可以通过添加来更改变量的值。想象你正在编写一个游戏，玩家需要射击攻击的飞机。当玩家击中一架飞机时，你想将他们的得分（存储在名为 score 的变量中）增加五分。你该如何更新 score 变量？以下是一种方法：

```
score = 10    ' Assumes the player already has 10 points
temp = score + 5   ' temp = 10 + 5 (= 15)
score = temp   ' Now the player has 15 points
```

第二行使用一个名为 temp 的临时变量来存储将 5 加到 score 当前值的结果。然后将 temp 的值赋给 score。

但你可以用一条语句更快地完成：

```
score = score + 5
```

你看到同一个变量 score 出现在赋值号两边了吗？这条语句将 5 加到变量 score 的当前值，然后将结果存回同一个变量。旧值 10 被新值 15 替换。参见图 4-1。

![](img/4f18c322037ed1f8f46837dd6e5e99d0_59_0.png)

