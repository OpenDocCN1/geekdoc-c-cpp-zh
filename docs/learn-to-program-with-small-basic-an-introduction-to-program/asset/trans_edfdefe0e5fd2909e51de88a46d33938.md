

ContainsIndex() 方法接受两个参数。第一个参数是数组的名称，第二个参数是你要检查的索引。该方法根据索引是否存在于数组中返回 True 或 False。请注意，第 5 行的语句返回 False，因为 age 不是索引数组。

第 6 行表明，搜索索引不区分大小写，这就是为什么搜索索引 homer 会返回 True。另外，在 score 数组中搜索索引 1（作为字符串）或索引 1（作为数字）都返回了 True。

如果你不确定数组是否包含某个特定索引，可以使用 ContainsIndex() 方法来查明。如果你正在处理非常长的数组，这个方法尤其有用。

## 它是否包含某个特定值？

Array 对象还提供了一种方法，用于检查数组是否包含某个特定值。运行清单 16-7 中的程序，了解 ContainsValue() 方法的工作原理：

```
1 ' ContainsValue.sb
2 age["Homer"] = 18
3 age["Marge"] = 17
4 score[1] = 90
5 ans1 = Array.ContainsValue(age, 18) ' Returns True
6 ans2 = Array.ContainsValue(age, 20) ' Returns False
7 ans3 = Array.ContainsValue(score, 90) ' Returns True
8 TextWindow.WriteLine(ans1 + ", " + ans2 + ", " + ans3)
```

清单 16-7：演示 ContainsValue() 方法

ContainsValue() 方法根据它检查的值是否存在于数组中返回 True 或 False。

注意 与 ContainsIndex() 方法不同，ContainsValue() 方法区分大小写。因此，最好保持大小写一致！

## 给我所有索引

Array 对象的另一个有用方法是 GetAllIndices()。该方法返回一个数组，其中包含给定数组的所有索引。返回数组的第一个元素的索引为 1。要了解此方法的工作原理，请运行清单 16-8 中的程序：

```
1 ' GetAllIndices.sb
2 age["Homer"] = 18
3 age["Marge"] = 17
4 names = Array.GetAllIndices(age)
5 TextWindow.WriteLine("Indices of the age array:")
6 For N = 1 To Array.GetItemCount(names)
7 TextWindow.WriteLine("Index" + N + " = " + names[N])
8 EndFor
```

## 清单 16-8：演示 GetAllIndices() 方法

第 4 行调用 GetAllIndices() 来查找 age 数组的所有索引。该方法返回一个数组，并将其保存在 names 标识符中。然后代码启动一个循环，从 names 的第一个元素运行到最后一个元素。请注意代码如何使用 GetItemCount() 方法来确定此值。以下是此代码的输出：

```
Indices of the age array:
Index1 = Homer
Index2 = Marge
```

现在让我们把你学到的方法派上用场。你觉得你的电脑足够智能，能写诗吗？好吧，让我们看看！

## 尝试一下 16-3

打开本章文件夹中的 AnimalSpeed.sb 文件。这个游戏会测试玩家对不同动物最高时速（每小时多少英里）的了解。程序中有一个关联数组，如下所示：

```
speed["cheetah"] = 70
speed["antelope"] = 60
speed["lion"] = 50
... and so on
```

运行此游戏以了解其工作原理。游戏使用了哪些 Array 对象方法？解释游戏的工作原理，然后提出一些让游戏更有趣的想法。确保完成这项作业的所有部分。别像猎豹一样！

## 你的电脑，这位诗人

现在让我们利用所学的关联数组知识，编写一个生成诗歌的程序。这个人工诗人会从五个列表（冠词、形容词、名词、动词和介词）中随机选择单词，并将它们组合成固定模式。为了让诗歌有一个中心主题，这些列表中的所有单词都与爱和自然相关。当然，我们可能仍然会得到一些荒唐的诗歌，但那也同样有趣！

> 该程序的想法改编自 Daniel Watt 的《Learning with Logo》（McGraw-Hill, 1985）。

图 16-1 显示了该应用程序的用户界面。

![](img/4f18c322037ed1f8f46837dd6e5e99d0_249_0.png)

图 16-1：Poet.sb 应用程序的用户界面

每次单击 **新建** 按钮时，诗人都会朗诵一首新诗。每首诗包含三行，遵循以下模式：

- **第 1 行：** 冠词，形容词，名词
- **第 2 行：** 冠词，名词，动词，介词，冠词，形容词，名词
- **第 3 行：** 形容词，形容词，名词

以下各部分将指导你完成此程序的创建。

## 步骤 1：打开启动文件

打开本章文件夹中的 *Poet_Incomplete.sb* 文件。该文件包含一个名为 *CreateLists()* 的子程序，用于创建本程序所需的五个列表。添加此子程序是为了让你无需输入大量单词。它的样子如下：

```
Sub CreateLists
    article = "1=a;2=the;...;5=every"
    adjective = "1=beautiful;2=blue;...;72=young"
    noun = "1=baby;2=bird;...;100=winter"
    verb = "1=admires;2=amuses;...;92=whispers"
    preps = "1=about;2=above;...;37=without"
End Sub
```

省略号 (...) 占据了缺失数组元素的位置，但打开文件后可以看到所有这些元素。

## 步骤 2：设置图形用户界面

将清单 16-9 中的代码添加到程序文件的开头，以设置图形用户界面 (GUI) 并注册按钮的事件处理程序。

```
1 GraphicsWindow.Title = "The Poet"
2 GraphicsWindow.CanResize = "False"
3 GraphicsWindow.Width = 480
4 GraphicsWindow.Height = 360
5 GraphicsWindow.FontBold = "False"
6 GraphicsWindow.FontItalic = "True"
7 GraphicsWindow.FontSize = 16
8
9 path = Program.Directory
10 GraphicsWindow.DrawImage(path + "\\Background.png", 0, 0)
11 Controls.AddButton("New", 10, 10)
12
13 CreateElements()
14
15 artCount = Array.GetItemCount(article)
16 adjCount = Array.GetItemCount(adjective)
17 nounCount = Array.GetItemCount(noun)
18 verbCount = Array.GetItemCount(verb)
19 prepCount = Array.GetItemCount(prep)
20
21 Controls.ButtonClicked = OnButtonClicked
22 OnButtonClicked()
```

## 清单 16-9：设置 GUI

程序首先初始化图形窗口（第 1–7 行），绘制背景图像（第 9–10 行），并创建 New 按钮（第 11 行）。接下来，它调用 CreateElements() 子程序来初始化五个索引数组（第 13 行）。然后，程序使用 Array 对象获取每个数组中的项目数，并将这些值保存在第 15–19 行中。这样，你就可以在不影响程序其余部分的情况下，将更多元素追加到这些数组的末尾。例如，如果你想添加第 73 个形容词，可以在 CreateElements() 子程序中形容词数组行末尾的引号内添加 73=callipygous;。因为清单 16-9 中的第 16 行获取该数组的元素计数，所以你添加的新元素会自动被计数，并像其他元素一样随机用于诗歌中。

最后，程序为 ButtonClicked 事件注册一个处理程序（第 21 行），并调用该处理程序子程序来显示第一首诗（第 22 行）。

## 步骤 3：响应按钮单击

现在你需要添加 OnButtonClicked() 子程序，如清单 16-10 所示。

```
1 Sub OnButtonClicked
2 GraphicsWindow.DrawImage(path + "\\Background.png", 0, 0)
3
4 MakeLine1() ' Constructs poemLine1
5 MakeLine2() ' Constructs poemLine2
6 MakeLine3() ' Constructs poemLine3
7
8 GraphicsWindow.DrawText(180, 140, poemLine1)
9 GraphicsWindow.DrawText(100, 165, poemLine2)
10 GraphicsWindow.DrawText(180, 190, poemLine3)
11 EndSub
```

## 清单 16-10：OnButtonClicked() 子程序

此子程序重新绘制背景图像以清除图形窗口（第 2 行）。然后，它调用创作诗歌三行的三个子程序（第 4–6 行），并在图形窗口中绘制这些行（第 8–10 行）。接下来，你将添加缺少的三个子程序。

## 步骤 4：编写诗歌的第一行

诗歌的第一行采用以下形式：冠词，形容词，名词。添加清单 16-11 中的子程序，用于创建诗歌的第一行并将其分配给 poemLine1 变量：

```
1 Sub MakeLine1
2   art1 = article[Math.GetRandomNumber(artCount)]
3   adj1 = adjective[Math.GetRandomNumber(adjCount)]
4   noun1 = noun[Math.GetRandomNumber(nounCount)]
5   poemLine1 = art1 + " " + adj1 + " " + noun1
6 EndSub
```

## 清单 16-11：MakeLine1() 子程序

MakeLine1() 子程序从冠词、形容词和名词数组中选择三个随机单词，并将值存储在 art1、adj1 和 noun 中（第 2–4 行）。然后，它通过在这些变量之间插入空格来填充 poemLine1（第 5 行）。

## 步骤 5：编写诗歌的第二行和第三行

MakeLine2() 和 MakeLine3() 子程序与 MakeLine1() 非常相似。第二行采用以下形式：冠词，名词，动词，介词，冠词，形容词，名词。第三行采用以下形式：形容词，形容词，名词，动词。请自己创建这些子程序。如果卡住了，打开 Poet.sb 文件查看我们是如何编写这些子程序的。完成后，向家人或朋友朗诵你最喜欢的诗歌输出，看看他们是否认为是你写的！

Array 对象包含三个创建不同类型数组的其他方法：SetValue()、GetValue() 和 RemoveValue()。虽然这些方法工作良好，但带括号的数组样式在编程语言中更为通用，这也是本书专注于该样式的原因。要了解这三个方法的更多信息，请查看本章在 https://www.nostarch.com/smallbasic/ 上的在线资源和复习指南。

