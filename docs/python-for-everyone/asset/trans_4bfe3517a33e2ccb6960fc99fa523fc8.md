

## P11.9 使用递归，计算列表中所有值的和。

## P11.10 使用递归，计算多边形的面积。切掉一个三角形，并利用这样一个事实：顶点为 $(x_1, y_1)$、$(x_2, y_2)$、$(x_3, y_3)$ 的三角形面积为 $\frac{|x_1y_2 + x_2y_3 + x_3y_1 - y_1x_2 - y_2x_3 - y_3x_1|}{2}$

![](img/750b92790cdabe8df976962ba8bc905d_613_0.png)

## P11.11 古希腊人已知以下用于计算平方根的函数。给定一个值 $x > 0$ 和平方根的一个猜测 $g$，更好的猜测是 $(g + x/g) / 2$。编写一个递归辅助函数 `def squareRootGuess(x, g)`。如果 $g^2$ 近似等于 $x$，则返回 $g$，否则，使用更好的猜测返回 `squareRootGuess`。然后编写一个使用辅助函数的函数 `def squareRoot(x)`。

## P11.12 实现一个函数 `substrings`，它返回字符串的所有子字符串列表。例如，字符串 "rum" 的子字符串是七个字符串 "r"、"ru"、"rum"、"u"、"um"、"m"、""。

*提示：* 首先生成所有以第一个字符开头的子字符串。如果字符串长度为 $n$，则共有 $n$ 个。然后生成去掉第一个字符后得到的字符串的子字符串。

## P11.13 实现一个函数 `subsets`，它返回字符串字符的所有子集列表。例如，字符串 "rum" 的字符的子集是八个字符串 "rum"、"ru"、"rm"、"r"、"um"、"u"、"m"、""。

*注意：* 子集不必是子串——例如，"rm" 不是 "rum" 的子串。

## P11.14 在本练习中，你将把第 11.5 节的 permutations 函数（一次性计算所有排列）改为一个 `PermutationIterator`（一次计算一个排列）。

```
class PermutationIterator :
   def __init__(self, s) :
   def nextPermutation(self) :
   def hasMorePermutations(self) :
```

以下是如何打印字符串 "eat" 的所有排列：

```
iter = PermutationIterator("eat")
while iter.hasMorePermutations() :
   print(iter.nextPermutation())
```

现在我们需要一种递归遍历排列的方法。考虑字符串 "eat"。与之前一样，我们将先生成所有以字母 "e" 开头的排列，然后是以 "a" 开头的排列，最后是以 "t" 开头的排列。如何生成以 "e" 开头的排列？创建另一个 `PermutationIterator` 对象（称为 `tailIterator`），它遍历子字符串 "at" 的排列。在 `nextPermutation` 方法中，只需询问 `tailIterator` *它的* 下一个排列是什么，然后在前面加上 "e"。但是，有一种特殊情况。当尾部生成器用完所有排列时，所有以当前字母开头的排列都已枚举。

然后
- 递增当前位置。
- 计算包含除当前字母外所有字母的尾部字符串。
- 为尾部字符串创建一个新的排列迭代器。
当当前位置到达字符串末尾时，任务完成。

## P11.15 以下程序在不使用递归的情况下生成数字 0、1、2、...、n-1 的所有排列。

```
def main() :
    NUM_ELEMENTS = 4
    a = list(range(NUM_ELEMENTS + 1))
    print(a)
    while nextPermutation(a) :
        print(a)
```

```
def nextPermutation(a) :
    i = len(a) - 1
    while i > 0 :
        if a[i - 1] < a[i] :
            j = len(a) - 1
            while a[j - 1] > a[j] :
                j = j - 1
            swap(a, i - 1, j)
            reverse(a, i, len(a) - 1)
            return True
        i = i - 1
    return False
```

```
def reverse(a, i, j) :
    while i < j :
        swap(a, i, j)
        i = i + 1
        j = j - 1
```

```
def swap(a, i, j) :
    temp = a[i]
    a[i] = a[j]
    a[j] = temp
```

```
main()
```

该算法利用了待排列集合由不同数字组成这一事实。因此，你不能使用相同的算法来计算字符串中字符的排列。不过，你可以使用此程序获取字符位置的所有排列，然后计算一个字符串，其第 i 个字符为 word[a[i]]。使用此方法在不使用递归的情况下重新实现第 11.5 节的 permutations 函数。

## P11.16 扩展第 11.7 节的表达式求值器，使其能够处理 % 运算符以及“乘幂”运算符 ^。例如，2 ^ 3 应求值为 8。与数学中一样，乘幂运算应比乘法结合力更强：5 * 2 ^ 3 为 40。

## P11.17 实现一个迭代器，生成工作示例 11.2 中描述的汉诺塔谜题的移动。提供 hasMoreMoves 和 nextMove 方法。nextMove 方法应返回描述下一步移动的字符串。例如，以下代码打印将五个盘子从桩 1 移动到桩 3 所需的所有移动：

```
mover = DiskMover(5, 1, 3)
while mover.hasMoreMoves() :
    print(mover.nextMove())
```

提示：从一个桩向另一个桩移动单个盘子的盘子移动器，只需一个 nextMove 方法，返回一个字符串

Move disk from peg source to target

拥有多个盘子需要移动的盘子移动器必须更努力地工作。它需要另一个 DiskMover 来帮助移动前 d-1 个盘子。nextMove 会向该盘子移动器询问其下一步移动，直到完成。然后，nextMove 方法发出移动第 d 个盘子的命令。最后，它构建另一个生成剩余移动的盘子移动器。

有助于跟踪盘子移动器的状态：

- BEFORE_LARGEST：辅助移动器将较小的堆移动到另一个桩。
- LARGEST：将最大的盘子从源桩移动到目标桩。
- AFTER_LARGEST：辅助移动器将较小的堆从另一个桩移动到目标桩。
- DONE：所有移动均已完成。

## P11.18 逃离迷宫。你目前位于迷宫内部。迷宫的墙壁由星号 (*) 表示。

![](img/750b92790cdabe8df976962ba8bc905d_615_0.png)

使用以下递归方法检查是否可以逃离迷宫。如果你位于出口，则返回 True。递归检查是否可以从空邻位置之一逃离，而不访问当前位置。此函数仅测试是否存在逃离迷宫的路径。如果你能打印出通往出口的路径，可获额外学分。

## P11.19. 回溯算法适用于任何其部分解可以被检查和扩展的问题。提供一个带有 examine 和 extend 方法的 PartialSolution 类，一个与该类配合使用的 solve 方法，以及一个提供具体 examine 和 extend 方法的子类 EightQueensPartialSolution。

## P11.20. 使用练习 P11.19 中的 PartialSolution 类和 solve 方法，提供一个类 MazePartialSolution 来解决练习 P11.18 的迷宫逃脱问题。

## P11.21. 改进求解八皇后问题的程序，使不再显示先前显示过的解的旋转和镜像。你的程序应显示十二个唯一解。

## P11.22. 改进求解八皇后问题的程序，使解被写入 HTML 文件，使用黑白背景的表格表示棋盘，并使用 Unicode 字符 "♛" 表示皇后。

## P11.23 将求解八皇后问题的程序推广到 n 皇后问题。你的程序应提示输入 n 的值并显示解。

## P11.24 使用回溯法，编写一个程序来求解求和谜题，其中每个字母应替换为一个数字，例如 send + more = money。其他示例包括 base + ball = games 和 kyoto + osaka = tokyo。

## P11.25 通过跟踪已计算的值，可以显著加快斐波那契数的递归计算。提供一个使用此策略的 fib 函数实现。每次返回新值时，也将其存储在辅助列表中。但是，在开始计算之前，请查询列表以查找结果是否已计算。将你改进后的实现的运行时间与原始递归实现和循环实现进行比较。

## 图形 P11.26 柯赫雪花。一种类似雪花的形状递归定义如下。从一个等边三角形开始：

![](img/750b92790cdabe8df976962ba8bc905d_616_0.png)

接下来，将大小放大三倍，并用四条线段替换每条直线：

![](img/750b92790cdabe8df976962ba8bc905d_616_1.png)

重复该过程：

![](img/750b92790cdabe8df976962ba8bc905d_616_2.png)

编写一个程序来绘制雪花形状的迭代。提示用户按 ENTER，之后将生成下一次迭代。

- 1. 假设我们省略该语句。在计算边长为 1 的三角形面积时，我们计算边长为 0 的三角形面积，然后加 1，从而得到正确面积。

- 2. 你将递归计算较小的面积，然后返回 smallerArea + sideLength + sideLength - 1。

当然，直接将面积计算为 sideLength * sideLength 会更简单。结果相同，因为 1 + 0 + 2 + 1 + 3 + 2 + ... + n + n - 1 = n(n + 1)/2 + (n - 1)n/2 = n^2

