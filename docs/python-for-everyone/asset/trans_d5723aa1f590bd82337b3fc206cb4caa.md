

在回溯算法中，人们会探索所有通向解的路径。当某条路径是死胡同时，需要回溯并尝试另一种选择。

![](img/750b92790cdabe8df976962ba8bc905d_599_0.png)

- 1. 用于检查部分解并确定是否：
  - 将其作为实际解接受。
  - 放弃它（要么因为它违反某些规则，要么因为很明显它永远无法导致有效解）。
  - 继续扩展它。
- 2. 用于扩展部分解，生成一个或多个更接近目标的解。

回溯可以用以下递归算法表示：

```
Solve(partialSolution)
Examine(partialSolution).
If accepted
    Add partialSolution to the list of solutions.
Else if not abandoned
    For each p in extend(partialSolution)
        Solve(p).
```

当然，检查和扩展部分解的过程取决于问题的性质。

作为示例，我们将开发一个程序，找出八皇后问题的所有解：在棋盘上放置八个皇后，使得它们之间没有一个根据国际象棋规则攻击另一个。换句话说，没有两个皇后在同一行、同一列或同一对角线上。图 2 显示了一个解。

![](img/750b92790cdabe8df976962ba8bc905d_599_1.png)

图 2 八皇后问题的一个解

在这个问题中，检查部分解很容易。如果两个皇后互相攻击，则拒绝它。否则，如果它有八个皇后，则接受它。否则，继续。

扩展部分解也很简单。只需在空白方格上添加另一个皇后。

我们将部分解表示为字符串列表，其中每个字符串使用传统的国际象棋记法给出皇后位置。例如，

```
["a1", "e2", "h3", "f4"]
```

examine 函数检查部分解中是否有两个皇后互相攻击：

```
def examine(partialSolution) :
   for i in range(0, len(partialSolution)) :
      for j in range(i + 1, len(partialSolution)) :
         if attacks(partialSolution[i], partialSolution[j]) :
            return ABANDON
   if len(partialSolution) == NQUEENS :
      return ACCEPT
   else :
      return CONTINUE
```

extend 函数接受一个部分解并制作其八个副本。每个副本在不同列中添加一个新皇后。

```
def extend(partialSolution) :
   results = [ ]
   row = len(partialSolution) + 1
   for column in "abcdefgh" :
      newSolution = list(partialSolution)
      newSolution.append(column + str(row))
      results.append(newSolution)
   return results
```

唯一剩下的挑战是确定两个皇后何时在对角线上互相攻击。以下是一种简单的检查方法。计算斜率并检查它是否为 ±1。

该条件可以简化如下：

```
(row2 - row1)/(column2 - column1) = ±1
   row2 - row1 = ±(column2 - column1)
|row2 - row1| = |column2 - column1|
```

仔细查看第 578 页 queens.py 程序中的 solve 函数。该函数是回溯伪代码的直接翻译。请注意，该函数中没有任何关于八皇后问题的特定内容——它适用于任何具有 examine 和 extend 函数的部分解（参见练习 P11.19）。

图 3 展示了四皇后问题中 solve 函数的运行过程。从空白棋盘开始，第一行有四个带有皇后的部分解 ①。当皇后在第 1 列时，第二行有四个带有皇后的部分解 ②。其中两个立即被放弃。另外两个导致带有三个皇后的部分解 ③ 和 ④，但它们都被放弃了。一个部分解被扩展到四个皇后，但那些也都被放弃了 ⑤。然后算法回溯，放弃位置 a1 的皇后，而是扩展位置 b1 的皇后的解（未显示）。

![](img/750b92790cdabe8df976962ba8bc905d_601_0.png)

我们的示例程序解决了八皇后问题。运行程序时，它会列出 92 个解，包括图 2 中的那个。练习 P11.21 要求你删除那些是另一个解的旋转或镜像的解。

```
ch11/queens.py
##
# This program solves the eight queens problem using backtracking.
#

def main() :
    solve([])

COLUMNS = "abcdefgh"
NQUEENS = len(COLUMNS)
ACCEPT = 1
CONTINUE = 2
ABANDON = 3

# Prints all solutions to the problem that can be extended from
# a given partial solution.
# @param partialSolution the partial solution
#
def solve(partialSolution) :
    exam = examine(partialSolution)
    if exam == ACCEPT :
        print(partialSolution)
    elif exam == ABANDON :
        for p in extend(partialSolution) :
            solve(p)

# Examines a partial solution.
# @param partialSolution the partial solution
# return ACCEPT if it is a complete solution, ABANDON if it is invalid,
# or CONTINUE otherwise
# examine(partialSolution) :
def examine(partialSolution) :
    for i in range(0, len(partialSolution)) :
        for j in range(i + 1, len(partialSolution)) :
            if attacks(partialSolution[i], partialSolution[j]) :
                return ABANDON
    if len(partialSolution) == NQUEENS :
        return ACCEPT
    else :
        return CONTINUE

## Checks whether one position attacks another. Positions are given as
# strings with a letter for the column and a number for the row.
# @param p1 a position
# @param p2 another position
# Return true if the positions are in the same row, column, or diagonal
#
def attacks(p1, p2) :
    column1 = COLUMNS.index(p1[0]) + 1
    row1 = int(p1[1])
    column2 = COLUMNS.index(p2[0]) + 1
    row2 = int(p2[1])
    return (row1 == row2 or column1 == column2
            or abs(row1 - row2) == abs(column1 - column2))


## Extends a partial solution to the next column.
# @param partialSolution a partial solution to the problem
# @return a list of all partial solutions that have a queen added in the
# next column
#
def extend(partialSolution) :
    results = []
    row = len(partialSolution) + 1
    for column in COLUMNS :
        newSolution = list(partialSolution)
        newSolution.append(column + str(row))
        results.append(newSolution)
    return results


## Start the program.

main()
```

## 程序运行

```
[['a1', 'e2', 'h3', 'f4', 'c5', 'g6', 'b7', 'd8']
['a1', 'f2', 'h3', 'c4', 'g5', 'd6', 'b7', 'e8']
['a1', 'g2', 'd3', 'f4', 'h5', 'b6', 'e7', 'c8']
...
['f1', 'a2', 'e3', 'b4', 'h5', 'c6', 'g7', 'd8']
['h1', 'c2', 'a3', 'f4', 'b5', 'e6', 'g7', 'd8'],
['h1', 'd2', 'a3', 'c4', 'f5', 'b6', 'g7', 'e8']]
```

(92 个解)

- 20. 为什么 examine 函数中 j 从 i + 1 开始？
- 21. 继续跟踪图 3 中所示的四皇后问题。第一个皇后在位置 a2 时有多少个解？
- 22. 四皇后问题总共有多少个解？

立即练习 现在你可以尝试本章末尾的这些练习：P11.19、P11.23、P11.24。

## 已解示例 11.2 汉诺塔

![](img/750b92790cdabe8df976962ba8bc905d_603_0.png)

“汉诺塔”谜题有一个带有三个柱子和一叠逐渐变小的圆盘的棋盘，最初所有圆盘都在第一个柱子上（参见图 4）。

传说中，一座寺庙（据推测在河内）包含这样的装置，有六十四个金圆盘，祭司按照规定的方式移动它们。当他们将所有圆盘都排列在第三个柱子上时，世界将走向终结。

### 问题描述

请编写一个打印移动圆盘指令的程序来提供帮助。

考虑将 d 个圆盘从柱子 p1 移动到柱子 p2 的问题，其中 p1 和 p2 是 1、2 或 3，且 p1 != p2。因为 1 + 2 + 3 = 6，我们可以得到剩余柱子的索引 p3 = 6 - p1 - p2。

现在我们可以按以下方式移动圆盘：

- 将 p1 上的顶部 d - 1 个圆盘移动到 p3；
- 将一个圆盘（d 个圆盘堆中最底部的那个）从 p1 移动到 p2
- 将停放在 p3 上的 d - 1 个圆盘移动到 p2

第一步和第三步需要递归处理，但因为每次移动的圆盘少一个，递归最终会终止。

将算法翻译成 Python 非常简单。对于第二步，我们只需打印给祭司的指令，例如

```
Move disk from peg 1 to 3
```

![](img/750b92790cdabe8df976962ba8bc905d_603_1.png)

图 4 汉诺塔

```
ch11/towersofhanoimoves.py
##
# This program prints instructions for solving a Towers of Hanoi puzzle.
#

def main() :
    move(5, 1, 3)
```

