

## 尝试一下 8-4

修改以下程序，使其首先读取用户输入的 x 和 y 的值。修改输出消息，让用户会心大笑！

```
If (x > 5) Then
    If (y > 5) Then
        TextWindow.WriteLine("The skylight is falling!")
    Else
        TextWindow.WriteLine("Now it's time to play the piper!")
    EndIf
Else
    TextWindow.WriteLine("I'll huff, puff, and blow $5 on tacos!")
EndIf
```

## Goto 语句

Goto 语句也会改变程序的流程，它允许你跳转到程序中出现在前面或后面的语句。请看清单 8-6 中 Mark 和 Andy 那令人恼火的对话：

```
' GotoDemo.sb
Again:
TextWindow.Write("Mark: Pete and Repeat were in a boat. ")
TextWindow.WriteLine("Pete fell out, who was left?")
TextWindow.WriteLine("Andy: Repeat.")
TextWindow.WriteLine(" ")
Program.Delay(1000) ' Waits 1 sec to slow the program down
Goto Again
```

### 清单 8-6: 无休止的 Goto 循环

第 2 行的语句称为标签，用于标识程序中的特定行。标签以冒号结尾，你可以将它们放在程序中的任何位置。

然后该程序运行第 3–7 行。当它到达第 8 行时，会返回到第 2 行（即 Again 标签），Small Basic 再次运行第 3–7 行。循环是指多次运行同一段代码，而这个循环会永远持续下去（就像《永无止境之歌》和巴尼歌曲一样）。运行此程序查看其输出（并尝试把那些歌曲从脑中赶走；嘿嘿嘿）。

Goto 语句是无条件跳转（或无条件转移）语句，因为程序会无条件（不问任何问题）地跳转到 Goto 标签指定的位置。另一方面，If/Then 语句是条件转移语句，因为程序仅在满足特定条件时才会改变其正常流程。

大多数程序员建议不要使用 Goto 语句，因为它们会将程序变成意大利面条式代码——这种代码纠缠不清、复杂无比，无人能看懂！但有时 Goto 语句非常有用，了解它何时可能派上用场也是有帮助的。

Goto 语句的一个常见用途是检查用户输入的数据，以确保其正确，如清单 8-7 所示：

```
1 ' ValidateWithGoto.sb
2 TryAgain:
3 TextWindow.Write("Enter a positive number: ")
4 num = TextWindow.ReadNumber()
5 If (num <= 0) Then
6   Goto TryAgain
7 EndIf
8 TextWindow.Write("You entered: " + num)
```

### 清单 8-7: 使用 Goto 检查用户输入

这段代码要求用户输入一个正数（第 3 行），并将输入读入 num 变量（第 4 行）。如果用户输入的数字不是正数（第 5 行），Goto 语句会将程序发送回 TryAgain 标签，要求用户重新输入数字。如果输入的数字是正数，程序将继续执行第 8 行的语句。你将在第 14 章学习使用 While 循环检查用户输入的另一种方法。

## 尝试一下 8-5

我们（本书的作者）计划使用以下程序来衡量读者的满意度。你觉得公平吗？我们觉得公平！重写它并使其个性化。然后让某人来填写你的调查！

```
Again:
TextWindow.Write("How many stars do you give this book [1-5]: ")
ans = TextWindow.ReadNumber()
ans = Math.Floor(ans) ' In case the user typed a decimal
If (ans <= 5) Then
TextWindow.Write("Invalid number! Please enter an integer ")
TextWindow.WriteLine("that's greater than 4 but less than 6.")
Goto Again
EndIf
TextWindow.WriteLine("Wow! Thank you. You made our day!")
```

## 编程挑战

如果卡住了，请访问 http://nostarch.com/smallbasic/ 查看解答以及面向教师和学生的更多资源和复习问题！

- 1. 以下程序通过要求用户抛硬币并输入 h（正面）或 t（反面）来创建一个简单的抛硬币游戏。根据用户的输入，程序会显示不同的消息。你觉得电脑在玩公平的游戏吗？看看能否找家人或朋友来玩这个不公平的抛硬币游戏！

```
TextWindow.Write("Toss a coin. Heads(h) or Tails(t)? ")
ans = TextWindow.Read()
If (ans = "h") Then
    TextWindow.WriteLine("I won. I'm the champion!")
Else
    TextWindow.WriteLine("You lost. Cry home to Momma.")
EndIf
```

- 2. 詹姆斯·P·科克船长正在驾驶世纪之鹰级企业星舰。他截获了一条来自敌方克林戈夫的消息，需要你的帮助来破解代码！该消息包含数百万组三个数字；每组数字都需要排序，然后重新输入才能理解消息。构建一个程序，从用户那里读取三个数字，然后按从小到大的顺序向科克船长显示这些数字。我们为你编写了排序逻辑，但你需要编写用户输入部分。打开本章文件夹中的文件 CaptainCork_Incomplete.sb，并按照注释完成此应用程序，阻止卑鄙的克林戈夫！

- 3. 你正在创办一家名为“罐装泥巴”的新公司。你有泥巴，人们想要它，所以为什么不把它装进罐子里呢？编写一个程序，让你的客户输入罐子的高度和半径。程序应计算罐子的体积（以确定放入多少泥巴）。如果用户输入的高度或半径为负值，程序应显示适当的错误消息。

- 4. 如童话故事所说，鲁佩尔施蒂尔茨金帮助一个女人把稻草纺成黄金。作为回报，她承诺把她的头生孩子给他。当婴儿出生时，女人拒绝放弃孩子。鲁佩尔施蒂尔茨金同意放弃对孩子的主张，如果女人能在三天内猜出他的名字。编写一个程序，提示女人输入她的猜测，然后检查她的猜测是否正确。以下是该程序的示例运行：

```
What is my name? Paul
No! Your child will be mine! Mwahaha!
What is my name? Peter
No! Your child will be mine! Mwahaha!
What is my name? Rumpelstiltskin
Correct. You can keep the child. She’s a brat anyway!
```

## 使用决策制作游戏

![](img/4f18c322037ed1f8f46837dd6e5e99d0_124_0.png)

有时决策非常复杂。假设一个男孩和一个女孩想看电影。她想看动作片，但他想看喜剧。如果喜剧片包含动作元素、评价良好，并且主演女演员穿衣品味好，她愿意去看喜剧。但电影必须在晚上 10 点前开始，并且必须在夫妻俩用餐的餐厅 10 英里范围内。想象一下做出这样的决策，代码会是什么样子！

在本章中，我们将继续探讨决策主题，并介绍一些新语句。我们将首先介绍 If/ElseIf 语句，并展示它如何使编写嵌套 If 语句更加容易。然后，你将探索逻辑运算符 And 和 Or，它们让你能在 If 语句中做更多事情。我们还将介绍 Shapes 对象，让你更熟悉图形操作。你将通过构建名为“猜猜我的坐标”的游戏，将所有这些新知识付诸实践！

## If/Else 阶梯

新闻都在报道这个！外星怪物弗兰基奥已经从拘留中逃脱。幸运的是，当你发现他在你所在的社区攻击人们时，你随身带着激光枪。你瞄准并开火。运行清单 9-1 中的程序，看看接下来会发生什么！

```
Listing 9-1. AlienAttack.sb
1 ' AlienAttack.sb
2 TextWindow.Write("A salivating alien monster approaches. ")
3 TextWindow.WriteLine("Press any key to shoot...")
4 TextWindow.PauseWithoutMessage()
5 
6 damage = Math.GetRandomNumber(5) ' Randomly picks an outcome
7 
8 If (damage = 1) Then
9 TextWindow.Write("Wow! You got him. ")
10 TextWindow.WriteLine("Now you can watch SpongeBob!")
11 ElseIf (damage = 2) Then
12 TextWindow.Write("You injured him. ")
13 TextWindow.WriteLine("He wants a Band-aid.")
14 ElseIf (damage = 3) Then
15 TextWindow.Write("Weak shot. Run for your life! ")
16 TextWindow.WriteLine("Now dance! You'll confuse him.")
17 Else
18 TextWindow.Write("You missed! He got you. ")
19 TextWindow.WriteLine("You should stick to video games.")
20 EndIf
```

### 清单 9-1: 攀爬 If/Else 阶梯

程序随机选取 1 到 5 之间的一个数字（第 6 行），然后检查该数字来决定外星人的命运。第 7–19 行称为 If/Else 阶梯，通常用于构建一系列 If 语句。其一般形式如图 9-1 所示。

从第一条语句开始，程序逐一检查每个测试条件。一旦找到为真的条件，它就会运行与该条件关联的语句，然后移动到 EndIf 之后的语句，跳过阶梯的其余部分。如果没有任何条件为真，程序将运行阶梯末尾 Else 子句内的语句，然后移动到 EndIf 之后的语句。

这就是为什么最后的 Else 语句通常被称为默认情况。如果你在阶梯中不包含最后的 Else 语句，并且所有测试条件都为假，If/Else 阶梯将不执行任何操作，程序将在 EndIf 关键字之后继续。

