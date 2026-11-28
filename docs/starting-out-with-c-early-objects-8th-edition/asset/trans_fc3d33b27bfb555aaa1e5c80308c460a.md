

## 14.7 汉诺塔

**概念：** 有些问题有简单的递归解法，但用其他方法却非常难以求解。

汉诺塔是一款常用于计算机科学教材中以说明递归威力的游戏。该游戏使用三根柱子和一组不同尺寸、中心带孔的圆盘。游戏开始时，所有圆盘都堆叠在三根柱子中的第一根上，如图 14-5 所示。

**图 14-5** 汉诺塔游戏中的柱子和圆盘

![](img/34e6087a6b084e502c9233c5b61bc3ee_943_0.png)

游戏目标是将所有圆盘从第一根柱子移到第三根柱子，同时遵守以下规则：

- 除移动时外，所有圆盘必须放在柱子上。
- 每次只能移动一个圆盘。
- 不能将较大的圆盘放在较小的圆盘上方。

让我们来看几个游戏示例。最简单的情况是只有一个圆盘：在这种情况下，只需一步即可解决游戏，即将圆盘从柱子 1 移到柱子 3。

如果有两个圆盘，可以用三步解决游戏：

- 1. 将一个圆盘从柱子 1 移到柱子 2（必须是最上面的那个。）
- 2. 将一个圆盘从柱子 1 移到柱子 3。
- 3. 将一个圆盘从柱子 2 移到柱子 3。

请注意，尽管游戏目标是将圆盘从柱子 1 移到柱子 3，但有必要将柱子 2 用作某些圆盘的临时存放位置。随着需要移动的圆盘数量增加，解决方案的复杂度会迅速增加。移动三个圆盘需要七步，如图 14-6 所示。

## 图 14-6

![](img/34e6087a6b084e502c9233c5b61bc3ee_944_0.png)

![](img/34e6087a6b084e502c9233c5b61bc3ee_944_1.png)

![](img/34e6087a6b084e502c9233c5b61bc3ee_944_2.png)

![](img/34e6087a6b084e502c9233c5b61bc3ee_944_3.png)

![](img/34e6087a6b084e502c9233c5b61bc3ee_944_4.png)

![](img/34e6087a6b084e502c9233c5b61bc3ee_944_5.png)

![](img/34e6087a6b084e502c9233c5b61bc3ee_944_6.png)

![](img/34e6087a6b084e502c9233c5b61bc3ee_944_7.png)

与这个游戏相关有一个迷人的传说。根据这个传说，河内的一座寺庙里有一群僧人，他们有一组带有 64 个圆盘的柱子。僧人们正忙着将最初堆叠在第一根柱子上的 64 个圆盘移到第三根柱子上。当僧人们完成任务时，世界将走向终结。

现在让我们回到问题，考虑一般情况下的解决方案，即可以有任意数量的圆盘。该问题可以表述为：

> 使用柱子 2 作为临时柱子，将 n 个圆盘从柱子 1 移到柱子 3。

很难看出如何使用循环来解决这个问题。幸运的是，构思递归解法并不困难：如果我们可以（递归地）将 n - 1 个圆盘从柱子 1 移到柱子 2，同时使用柱子 3 作为临时柱子，那么最大的圆盘就会单独留在柱子 1 上。然后我们可以一步将大圆盘从柱子 1 移到柱子 3。接着我们可以（递归地）将 n - 1 个圆盘从柱子 2 移到柱子 3，这次使用柱子 1 作为临时柱子。这个计划可以用伪代码表述如下：

```
To move n disks from peg 1 to peg 3, using peg 2 as a temporary peg:
If n > 0 Then
Move n - 1 disks from peg 1 to peg 2, using peg 3 as a temporary peg.
Move a disk from peg 1 to peg 3.
Move n - 1 disks from peg 2 to peg 3, using peg 1 as a temporary peg.
End If
```

我们现在将编写一个函数来实现这个解决方案，通过打印解决游戏的一系列移动步骤。我们还将使用名称而不是数字来描述柱子。该函数的目标是使用临时柱子（柱子 3），将一堆圆盘从源柱子（柱子 1）移动到目标柱子（柱子 2）。以下是该函数的代码：

```
void moveDisks(int n, string source, string dest, string temp)
{
    if (n > 0)
    {
        // Move n - 1 disks from source to temp
        // using dest as the temporary peg
        moveDisks(n - 1, source, temp, dest);

        // Move a disk from source to dest
        cout << "Move a disk from " << source
        << " to " << dest << endl;

        // Move n - 1 disks from temp to dest
        // using source as the temporary peg
        moveDisks(n - 1, temp, dest, source);
    }
}
```

基本情况发生在 n = 0 且没有圆盘需要移动时。在这种情况下，函数调用不执行任何操作直接返回。该函数在程序 14-9 中演示。

## 程序 14-9

```
1 // This program displays a solution to the Towers of
2 // Hanoi game.
3
4 #include <iostream>
5 using namespace std;
6
7 // Function prototype
8 void moveDisks(int, string, string, string);
9
10 int main()
11 {
12     // Play the game with 3 disks
13     moveDisks(3, "peg 1", "peg 3", "peg 2");
14     cout << "All the disks have been moved!"
15
16     return 0;
17 }
```

## 程序 14-9（续）

```
19 //**********************************************************
20 // The moveDisks function displays disk moves used *
21 // to solve the Towers of Hanoi game. *
22 // The parameters are: *
23 // n : The number of disks to move. *
24 // source : The peg to move from. *
25 // dest : The peg to move to. *
26 // temp : The temporary peg. *
27 //**********************************************************
28 void
29 moveDisks(int n, string source, string dest, string temp)
30 {
31 if (n > 0)
32 {
33 // Move n - 1 disks from source to temp
34 // using dest as the temporary peg
35 moveDisks(n - 1, source, temp, dest);
36
37 // Move a disk from source to dest
38 cout << "Move a disk from " << source
39 << " to " << dest << endl;
40
41 // Move n - 1 disks from temp to dest
42 // using source as the temporary peg
43 moveDisks(n - 1, temp, dest, source);
44 }
45 }
```

## 程序输出

将一个圆盘从柱子 1 移到柱子 3
将一个圆盘从柱子 1 移到柱子 2
将一个圆盘从柱子 3 移到柱子 2
将一个圆盘从柱子 1 移到柱子 3
将一个圆盘从柱子 2 移到柱子 1
将一个圆盘从柱子 2 移到柱子 3
将一个圆盘从柱子 1 移到柱子 3
所有圆盘都已移动！

注意：您可以在万维网和 YouTube 上找到许多动画。在您喜欢的搜索引擎中输入“汉诺塔动画”。

## 14.8 侧重于问题求解：穷举和枚举算法

**概念：** 枚举算法是生成某类项目所有可能组合的算法；穷举算法是在这样的组合集合中搜索以找到最佳组合的算法。

许多问题只能通过检查某类项目的所有可能组合，然后选择最佳组合来解决。例如，考虑使用美国硬币系统找零 1.00 美元的问题。该问题的几个解决方案如下：

- 一美元硬币
- 两个五十美分硬币
- 四个 25 美分硬币
- 一个五十美分硬币和两个 25 美分硬币
- 三个 25 美分硬币、两个 10 美分硬币和一个 5 美分硬币。

事实上，找零 1.00 美元有 293 种方法，因此我们需要一种系统的方法来生成它们。假设我们想要使用最少的硬币来找零给定金额。一个几乎立即就能想到的策略是：尽可能多地给出最大面值的硬币，然后尽可能多地给出第二大面值的硬币，依此类推，直到找完完整金额。事实证明，对于美国硬币系统，这种被称为贪心策略的程序总能找到最佳解。然而，该程序对其他硬币系统不适用。例如，如果只有三种硬币面值，

```
1, 20, 25
```

如果需要找零 44 美分，贪心策略会给出一个 25 美分硬币和 19 个 1 美分硬币，总共 20 枚硬币。最佳解使用六枚硬币：两个 20 美分硬币和四个 1 美分硬币。一般来说，必须尝试所有可能的找零方式才能确定最佳方案。通过搜索所有可能组合来解决问题的算法称为穷举算法；生成所有可能组合的算法称为枚举算法。

递归技术在穷举和枚举算法中通常很有用。在本节中，我们将研究一个递归算法，用于计算找零给定金额的不同方式的数量。经过一些修改，该算法可以调整为跟踪不同的组合，并要么枚举所有此类组合的列表，要么报告哪种组合最佳。虽然该算法适用于任何包含 1 美分硬币的硬币系统，但我们将假设使用美国系统，包含六种硬币面值：1、5、10、25、50 和 100。

主要思想如下。假设我们想要计算使用硬币集合 1、5、10、25、50、100 找零 24 美分的方法数量。由于无法使用 25、50、100 美分硬币集合中的硬币来找零 24 美分，因此最大可用硬币是 10 美分硬币，我们只需计算使用 1、5、10 美分硬币集合找零 24 美分的方法数量。此外，找零 24 美分时不能使用超过两个 10 美分硬币，因此我们只需计算使用零个、一个或两个 10 美分硬币的找零方式数量，并将它们全部相加得到答案。表 14-1 列出了这些可能性，展示了每种可能性如何分解为同类型的更小问题，并显示了解决子问题时将调用的递归 mkChange 函数的调用。mkChange 函数的参数将很快解释。

