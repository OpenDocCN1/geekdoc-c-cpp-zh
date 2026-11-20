

要创建这个程序，我们将使用一个名为 ball 的数组来保存 10 个球的编号（ball[1] = 1, ball[2] = 2, ..., ball[10] = 10）。然后程序在 1 到 10 之间选择一个随机数来挑选一个球。例如，如果它选中了数字 2，它会将 ball[2] 设置为 0，以表示第二个球已被选中且不再可用。然后它再选择另一个随机数。假设第二个数字也是 2。首先，程序检查 ball[2]。因为它是 0，所以它知道 ball[2] 已经被选中过了（你不能从袋子里两次拿出同一个球！），于是它再选一个随机数。它会继续这样做，直到选中五个不同的随机数。完整的程序如清单 15-2 所示：

```
' RandomSelect.sb
For N = 1 To 10 ' Puts the 10 balls in an array
    ball[N] = N
EndFor

For N = 1 To 5 ' Loops to select 5 balls
    idx = Math.GetRandomNumber(10) ' Gets random ball number
    While (ball[idx] = 0) ' Ball already selected
        idx = Math.GetRandomNumber(10) ' Gets another number
    EndWhile

    TextWindow.Write(ball[idx] + ", ") ' Displays selected ball
    ball[idx] = 0 ' Marks it out (taken)
EndFor
TextWindow.WriteLine("")
```

### 清单 15-2：随机选取五个不同的球

程序首先在 For 循环中设置 ball[1] = 1, ball[2] = 2, ..., ball[10] = 10（第 2–4 行）。然后它开始一个循环来选取五个球（第 6 行）。在循环的每次迭代中，它在 1 到 10 之间选取一个随机数 idx。只要 ball[idx] 不为 0，while 循环就会持续设置 idx（第 7–10 行）。选取唯一的球号后，程序显示该数字（第 12 行），然后通过将其数组元素设置为 0 将该球标记为已选中（第 13 行），这样它就不会再尝试选取该数字了。以下是该程序的示例运行：

5, 9, 10, 1, 2,

运行程序，看看你会得到哪些数字！

## 一个魔法八球

在本示例中，我们将编写一个模拟魔法八球游戏的程序。用户提出一个是或否的问题，计算机进行回答。当然，这只是为了好玩，所以不要用它来做重要决定，比如选择你的配偶或房子！完整的程序如清单 15-3 所示：

```
1 ' Magic8Ball.sb
2 ans[1] = "It is certain. Like really, really certain."
3 ans[2] = "It is decidedly so. By me. I decided."
4 ans[3] = "Without a doubt. Maybe one doubt."
5 ans[4] = "Yes, definitely. Isn’t it obvious?"
6 ans[5] = "You may rely on it. The doubt is very full."
7 ans[6] = "As I see it, yes."
8 ans[7] = "No. Wait, yes. Wait, no. Yes, it’s no."
9 ans[8] = "Let me consult my Magic 8 Ball...it says yes."
10 ans[9] = "Outlook not so good. Restart Outlook."
11 ans[10] = "Try again. It’s funny when you shake things."
12
13 While ("True")
14     TextWindow.WriteLine("Ask me a yes-no question. Do it!")
15     ques = TextWindow.Read()
16     num = Math.GetRandomNumber(10)
17     TextWindow.WriteLine(ans[num])
18     TextWindow.WriteLine("")
19 EndWhile
```

### 清单 15-3：魔法八球模拟

游戏在 ans 数组中保存了 10 个可能的答案。初始化数组后（第 2–11 行），游戏启动一个无限循环以与用户交互。在每次迭代中，它要求用户输入一个是或否的问题。它读取用户的问题（第 15 行），生成 1 到 10 之间的随机数（第 16 行），并使用该数字显示其中一个答案，即 ans[num]（第 17 行）。显示消息后，我们显示一个空行（第 18 行）。对于不知道诀窍的人来说，计算机可能看起来很聪明！邀请你的朋友来玩这个游戏，看看他们怎么想。

你感觉如何？敏锐如海绵，清新如图钉？太好了，因为是游戏创作时间了！

> **试一试 15-5**
> 
> 修改魔法八球游戏，使每个答案只显示一次。当所有答案都已显示时结束游戏。

## 接苹果

图 15-5 展示了一个游戏，其中苹果会在图形窗口顶部的随机位置、随机时间出现并掉落到地面。玩家需要使用鼠标移动手推车，在苹果落地前接住它们。每个苹果值 1 分。不用担心苹果会碰伤；它们很结实！

![](img/4f18c322037ed1f8f46837dd6e5e99d0_232_0.png)

图 15-5：接苹果游戏

按照以下步骤，逐步组装这个精彩的游戏。

### 步骤 1：打开启动文件

打开本章文件夹中的文件 CatchApples_Incomplete.sb。该文件夹还包含此程序所需的所有图像。启动文件包含主代码（如清单 15-4 所示）以及你将编写的四个子程序的空占位符。让我们从主代码开始：

```
' CatchApples_Incomplete.sb
GraphicsWindow.Title = "Catch Apples"
GraphicsWindow.CanResize = "False"
GraphicsWindow.Width = 480
GraphicsWindow.Height = 360
GraphicsWindow.FontSize = 14
GraphicsWindow.BrushColor = "Black"

path = Program.Directory
GraphicsWindow.DrawImage(path + "\\Background.png", 0, 0)

msgID = Shapes.AddText("")
Shapes.Move(msgID, 240, 0)

MAX_APPLES = 5 ' Change this to have more apples
AddApples() ' Creates the apple array

cartImg = Shapes.AddImage(path + "\\Cart.png") ' 100x80 pixels
20 numMissed = 0 ' Missed apples
21 numCaught = 0 ' Caught apples
22
23 While ("True")
24 Shapes.Move(cartImg, GraphicsWindow.MouseX - 50, 280)
25 MoveApples()
26 Program.Delay(5)
27 EndWhile
```

### 清单 15-4：接苹果游戏的主代码

在第 2–7 行中，我们设置了图形窗口的标题；我们还设置了大小，以匹配背景图像的大小、字体大小和字体颜色。然后我们绘制背景图像（第 10 行）并创建显示接住和掉落的苹果数量的文本形状（第 12–13 行）。第 15 行中的 MAX_APPLES 变量是将出现在图形窗口中的苹果的最大数量。一旦让游戏运行起来，就尝试这个数字，使游戏更容易或更困难。
第 16 行调用 AddApples() 子程序来创建保存落下苹果的数组。第 18 行添加手推车的图像并将其标识符保存在 cartImg 中；我们需要这个标识符来移动手推车。
第 20–21 行将变量 numMissed（未接住的苹果数量）和 numCaught（接住的苹果数量）初始化为 0。然后代码启动游戏的主循环（第 23–27 行）。在每次迭代中，我们移动手推车，使其中心与鼠标的 x 位置对齐（第 24 行）。由于手推车宽度为 100 像素，手推车的左侧位置设置为 MouseX - 50。手推车的 y 位置固定不变。我们调用 MoveApples() 子程序来让苹果落下并检查它们是否接触手推车或地面（第 25 行）；然后等待 5 毫秒再重复这些步骤（第 26 行）。但不要告诉你爸爸等 5 毫秒，否则他可能会觉得你顶嘴！
现在运行游戏并移动鼠标。手推车会跟随鼠标，但还没有苹果出现。接下来你将添加缺失的子程序来完成游戏。

### 步骤 2：添加苹果

在清单 15-5 中添加 AddApples() 子程序：

```
1 Sub AddApples
2 For aplNum = 1 To MAX_APPLES
3 apple[aplNum] = Shapes.AddImage(path + "Apple.png")
4 scale = (3 + Math.GetRandomNumber(5)) / 10
5 Shapes.Zoom(apple[aplNum], scale, scale)
6 SetApplePosition()
7 EndFor
8 EndSub
```

### 清单 15-5：AddApples() 子程序

该子程序使用 For 循环创建五个苹果。在每次迭代中，我们调用 AddImage() 从游戏文件夹加载苹果图像，并将返回的标识符保存在 apple 数组中（第 3 行）。第一个苹果保存在 apple[1]，第二个苹果保存在 apple[2]，依此类推。

为了给苹果游戏增加一些变化，我们将改变苹果的大小。在第 4 行中，我们将 scale 变量设置为集合 {0.4, 0.5, 0.6, 0.7, 0.8} 中的一个随机值，该值由 (3 + Math.GetRandomNumber(5)) / 10 计算得出。在第 6 行中，我们将该值传递给 Zoom() 方法来改变苹果的大小。这将苹果的大小设置为其原始大小的一个分数（介于 40% 到 80% 之间）。

接下来，我们将调用 SetApplePosition() 子程序来定位新苹果。让我们来看看这个子程序的作用。

### 步骤 3：定位苹果

在清单 15-6 中添加 SetApplePosition() 子程序：

```
Sub SetApplePosition
   xPos = Math.GetRandomNumber(420)
   yPos = -Math.GetRandomNumber(500)
   Shapes.Move(apple[aplNum], xPos, yPos)
EndSub
```

### 清单 15-6：SetApplePosition() 子程序

我们将水平位置设置为 1 到 420 之间的随机整数（第 2 行），将垂直位置设置为 –1 到 –500 之间的负值（第 3 行）。第 4 行中对 Move() 的调用使用两个数字 xPos 和 yPos，将苹果（apple 数组中索引为 aplNum 的苹果）放置在图形窗口顶部边缘上方的某个不可见点。这样，当苹果开始落下时，它们会在随机时间出现在屏幕顶部；放置在 yPos = –100 的苹果比放置在 yPos = –500 的苹果出现得更早，因为它落下的距离更短。如你稍后将看到，当玩家接住或错过一个苹果时，我们也会调用这个子程序。

### 步骤 4：移动苹果

现在我们准备让苹果下雨了（让猫狗歇会儿）。将清单 15-7 中的代码添加到程序中 MoveApples() 子程序的占位符处：

```
Sub MoveApples
   For aplNum = 1 To MAX_APPLES
      xPos = Shapes.GetLeft(apple[aplNum])
      yPos = Shapes.GetTop(apple[aplNum])
      Shapes.Move(apple[aplNum], xPos, yPos + 1)
   CheckCatch() ' Checks if the apple landed in the cart
```

