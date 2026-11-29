
// Check the Player
// Player wins on filling a row

if ((topLeft == 1) && (topCenter == 1) && (topRight == 1))
    playerWins = true;
else if ((centerLeft == 1) && (centerCenter == 1) && (centerRight == 1))
    playerWins = true;
else if ((bottomLeft == 1) && (bottomCenter == 1) && (bottomRight == 1))
    playerWins = true;

// Player wins on filling a column

else if ((topLeft == 1) && (centerLeft == 1) && (bottomLeft == 1))
    playerWins = true;
else if ((topCenter == 1) && (centerCenter == 1) && (bottomCenter == 1))
    playerWins = true;
else if ((topRight == 1) && (centerRight == 1) && (bottomRight == 1))
    playerWins = true;

// Player wins on filling a diagonal

else if ((topLeft == 1) && (centerCenter == 1) && (bottomRight == 1))
    playerWins = true;
else if ((topRight == 1) && (centerCenter == 1) && (bottomLeft == 1))
    playerWins = true;

// Check the Opponent
// Opponent wins on filling a row

if ((topLeft == -1) && (topCenter == -1) && (topRight == -1))
    opponentWins = true;
else if ((centerLeft == -1) && (centerCenter == -1) && (centerRight == -1))
    opponentWins = true;
else if ((bottomLeft == -1) && (bottomCenter == -1) && (bottomRight == -1))
    opponentWins = true;

// Opponent wins on filling a column

else if ((topLeft == -1) && (centerLeft == -1) && (bottomLeft == -1))
    opponentWins = true;
else if ((topCenter == -1) && (centerCenter == -1) &&
        (bottomCenter == -1))
    opponentWins = true;
else if ((topRight == -1) && (centerRight == -1) && (bottomRight == -1))
    opponentWins = true;

// Opponent wins on filling a diagonal

else if ((topLeft == -1) && (centerCenter == -1) && (bottomRight == -1))
    opponentWins = true;
else if ((topRight == -1) && (centerCenter == -1) && (bottomLeft == -1))
    opponentWins = true;

## 问题

为什么我要检查单元格的值是否为 -1？

让我们来看看这些语句如何工作，以测试玩家或对手是否获胜。和之前一样，我们先从一个表格开始，表格显示了包含 if 语句的程序段落中涉及的变量。

| t- | topLeft | topCenter | topRight | leftCenter | centerCenter |
|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 0 |

| t- | rightCenter | leftBottom | centerBottom | rightBottom | 玩家获胜 | 对手获胜 |
|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 0 | 0 |

程序启动时，声明棋盘变量的语句和声明谁赢得游戏的语句分别被设置为 0 和 false。（t-0）

然后发生了一些移动，我们确定玩家或对手是否赢得了游戏。此时棋盘看起来如下：

![](img/e9fd533c0546735e7c902de7b7a8f521_71_0.png)

变量表将相应更新。

| t- | topLeft | topCenter | topRight | leftCenter | centerCenter |
|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | 1 | 0 | 0 | -1 | 1 |

| t- | rightCenter | leftBottom | centerBottom | rightBottom | 玩家 X 获胜 | 对手 O 获胜 |
|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | false | false |
| 1 | 1 | -1 | -1 | 0 | | |

我们可以逐一检查每个 if 语句，看是否有任何语句为真，从而表明有获胜者。

在 if 语句中，为真的表达式以绿色高亮显示。

```cpp
if ((topLeft == -1) && (topCenter == -1) && (topRight == -1))
    playerWins = true;
else if ((centerLeft == -1) && (centerCenter == -1) && (centerRight == -1))
    playerWins = true;
else if ((bottomLeft == -1) && (bottomCenter == -1) && (bottomRight == -1))
    playerWins = true;
```

// Player wins on filling a column

```cpp
else if ((topLeft == -1) && (centerLeft == -1) && (bottomLeft == -1))
    playerWins = true;
else if ((topCenter == -1) && (centerCenter == -1) && (bottomCenter == -1))
    playerWins = true;
else if ((topRight == -1) && (centerRight == -1) && (bottomRight == -1))
    playerWins = true;
```

// Player wins on filling a diagonal

```cpp
else if ((topLeft == -1) && (centerCenter == -1) && (bottomRight == -1))
    playerWins = true;
else if ((topRight == -1) && (centerCenter == -1) && (bottomLeft == -1))
    playerWins = true;
```

// Check the Opponent

// Opponent wins on filling a row

```cpp
if ((topLeft == -1) && (topCenter == -1) && (topRight == -1))
    opponentWins = true;
else if ((centerLeft == -1) && (centerCenter == -1) && (centerRight == -1))
    opponentWins = true;
else if ((bottomLeft == -1) && (bottomCenter == -1) && (bottomRight == -1))
    opponentWins = true;
```

// Opponent wins on filling a column

```cpp
else if ((topLeft == -1) && (centerLeft == -1) && (bottomLeft == -1))
    opponentWins = true;
else if ((topCenter == -1) && (centerCenter == -1) &&
    (bottomCenter == -1))
    opponentWins = true;
else if ((topRight == -1) && (centerRight == -1) && (bottomRight == -1))
    opponentWins = true;
```

// Opponent wins on filling a diagonal

```cpp
else if ((topLeft == -1) && (centerCenter == -1) && (bottomRight == -1))
    opponentWins = true;
else if ((topRight == -1) && (centerCenter == -1) && (bottomLeft == -1))
    opponentWins = true;
```

正如您所见，没有任何 if 语句的 3 个条件都满足（一行中有三个绿色高亮）。现在让我们在右下角单元格添加一步玩家的棋步。

![](img/e9fd533c0546735e7c902de7b7a8f521_73_0.png)

这次额外的移动更改了所示的变量跟踪表。

| | topLeft | topCenter | topRight | leftCenter | centerCenter |
|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | -1 | 1 | |
| 2 | 1 | 0 | 0 | -1 | 1 |

| | rightCenter | leftBottom | centerBottom | rightBottom | 玩家获胜 | 对手获胜 |
|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | false | false |
| 1 | -1 | -1 | -1 | 0 | | |
| 2 | 1 | -1 | -1 | 1 | | |

因此，一个 if 语句受到了影响。

```cpp
else if ((topLeft == -1) && (centerCenter == -1) && (bottomRight == -1))
    playerWins = true;
```

现在，这个 if 语句包含必要的真表达式，因此变量 playerWins 将被设置为 true。

| t- | topLeft | topCenter | topRight | leftCenter | centerCenter |
|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | 1 | 0 | 0 | -1 | 1 |
| 2 | 1 | 0 | 0 | -1 | 1 |

| t- | rightCenter | leftBottom | centerBottom | rightBottom | 玩家获胜 | 对手获胜 |
|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | false | false |
| 1 | -1 | -1 | 0 | | | |
| 2 | -1 | -1 | 1 | | true | |

### 表达式和 if 语句练习

1. 假设以下变量具有以下值。（确定表达式的值是真还是假）。

```cpp
int a = 1;
int b = 2;
int c = 3;

int d;
int f;

double g = 2.1;
double h = 10.0;
double j = 3.14;
```

计算以下每个表达式。

- a) (1>2)
- b) (2>1>3)
- c) ((b*2) == c)
- d) ((b*2) == 4)
- e) (a>0)
- f) (a-1>0)
- g) d = 14; (d > (2*8))
- h) d = 14; ((2*8) > 2)
- i) (j*i) == (2*j)
- j) (a<=1)
- k) (a>=2)
- l) (a^3>=c*3)
- m) (c != b)
- n) (j<=h)
- o) (h > (j*2) && (c>a))
- p) ((a+b) < 0 || (j >= j))
- q) (j<=k) && ((h*30) || h=g)
- r) (a==1)&&(a==1)
- s) (true || false) && (false || false)
- t) (true & false) || (true || false)

2. 对于以下每个情况，说明大括号 {} 中的代码是否会被执行。

```cpp
int a = 1;
int b = 2;
int c = 3;

int d;
int f;
```

```cpp
double g = 2.1;
double h = 10.0;
double j = 3.14;
```

- a) if(a<b) { // do-something}
- b) if(b>a) { // do-something;}
- c) if(b<a+2) { // do-something;}
- d) if(!(h*g < (h*j) && (&(a*b*c)*h > (f*j))) { // do-something;}

## 第 7 章 迭代

除了能够决定何时运行哪些代码之外，任何编程语言以及运行该编程语言的计算机的另一个方面是所谓的“迭代”。

您可能以前从未听过这个词，但这个词基本上意思是“重复”。计算机可以一遍又一遍地执行相同的操作，而不会感到疲倦或生病，并且对相同的数据产生相同的结果。这一特性也非常重要。计算机可以重复一个操作（通常不止一个操作）任意我们希望的次数。例如，如果您想做某事 10 次，可以在程序中实现。如果您想做同一件事 1,000,000 次，也是可能的。

与 if 语句一样，有三种语句可以让您编写迭代语句。它们是 for 语句、while 语句和 do-while 语句。还有两个辅助语句，在某些情况下您会发现它们很有用且方便。让我们仔细看看这些用于迭代的语句。

假设我们想要创建一组重复 10 次的语句。换句话说，我们想要做某事 10 次。用英语我们可以这样表达：

```
Repeat the following instructions 10 times { ... }
```

我们可能希望计算机输出单词“Hello” 10 次，如下所示：

```
Hello
Hello
Hello
Hello
Hello
Hello
Hello
```
