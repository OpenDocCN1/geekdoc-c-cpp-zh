

```python
# Print instructions for moving a pile of disks from one peg to another.
# @param disks the number of disks to move
# @param fromPeg the peg from which to move the disks
# @param toPeg the peg to which to move the disks
#
def moveDisks(disks, fromPeg, toPeg) :
    if disks > 0 :
        other = 6 - fromPeg - toPeg
        move(disks - 1, fromPeg, other)
        print("Move disk from peg", fromPeg, "to", toPeg)
        move(disks - 1, other, toPeg)

# Start the program.
main()
```

## 程序运行

```
Move disk from peg 1 to 3
Move disk from peg 1 to 2
Move disk from peg 3 to 2
Move disk from peg 1 to 3
Move disk from peg 2 to 1
Move disk from peg 2 to 3
Move disk from peg 1 to 3
Move disk from peg 1 to 2
Move disk from peg 3 to 2
Move disk from peg 3 to 1
Move disk from peg 2 to 1
Move disk from peg 3 to 2
Move disk from peg 1 to 3
Move disk from peg 1 to 2
Move disk from peg 3 to 2
Move disk from peg 2 to 1
Move disk from peg 2 to 3
Move disk from peg 1 to 3
Move disk from peg 1 to 2
Move disk from peg 3 to 2
Move disk from peg 3 to 1
Move disk from peg 2 to 1
Move disk from peg 2 to 3
Move disk from peg 1 to 3
Move disk from peg 1 to 2
Move disk from peg 3 to 2
Move disk from peg 3 to 1
Move disk from peg 2 to 1
Move disk from peg 2 to 3
Move disk from peg 1 to 3
Move disk from peg 1 to 2
Move disk from peg 3 to 2
Move disk from peg 3 to 1
Move disk from peg 2 to 1
Move disk from peg 2 to 3
Move disk from peg 1 to 3
```

这些指令对僧侣来说可能足够了，但不幸的是，我们不容易看出发生了什么。让我们改进程序，使其真正执行这些指令，并在每次移动后显示塔的内容。

我们将每个塔表示为磁盘列表。每个磁盘表示为一个整数，指示其大小从 1 到 n，n 是谜题中的磁盘数量。有三个塔，因此谜题的一个配置是三个列表的列表，例如：

```
[5, 2], [4, 1], [3]
```

move 函数首先执行移动，然后打印塔的内容：

```
def move(towers, disks, fromPeg, toPeg):
    if disks > 0 :
        other = 3 - fromPeg - toPeg
        move(towers, disks - 1, fromPeg, other)
        diskToMove = towers[fromPeg].pop()
        towers[toPeg].append(diskToMove)
        print(towers)
        move(towers, disks - 1, other, toPeg)
```

这里，索引值为 0、1、2。因此，其他柱子的索引是 3 - fromPeg - toPeg。

以下是 main 函数：

```
def main() :
    NDISKS = 5
    towers = [list(range(1, NDISKS + 1)), [], []]
    print(towers)
    move(towers, NDISKS, 0, 2)
```

程序输出为

```
[[5, 4, 3, 2, 1], [], []]
[[5, 4, 3], [2], [1]]
[[5, 4], [3, 2], [1]]
[[5, 4], [2, 1], [3]]
[[5, 4], [1], [3, 2]]
[[5, 4], [], [3, 2, 1]]
[[5], [4], [3, 2, 1]]
[[5], [4, 3], [2, 1]]
[[5], [4, 3, 2], [1]]
[[5], [4, 3, 2, 1], []]
[[5, 2, 1], [4, 3], []]
[[5, 2], [4, 3], [1]]
[[5], [4, 3], [2, 1]]
[[], [4, 3], [5, 2, 1]]
[[], [4, 3, 2, 1], [5]]
[[1], [4, 3, 2], [5]]
[[1], [4, 3], [5, 2]]
[[], [4, 3], [5, 2, 1]]
[[3], [4], [5, 2, 1]]
[[3], [4, 1], [5, 2]]
[[3, 1], [4], [5, 2]]
[[3, 2], [4], [5, 1]]
[[3, 2], [1], [5, 4]]
[[3], [2, 1], [5, 4, 1]]
[[], [2, 1], [5, 4, 3, 1]]
[[], [1], [5, 4, 3, 2, 1]]
[[1], [], [5, 4, 3, 2]]
[[1], [2], [5, 4, 3]]
[[], [2], [5, 4, 3, 1]]
[[], [], [5, 4, 3, 2, 1]]
```

这样就好多了。现在你可以看到磁盘是如何移动的。你可以检查所有移动都是合法的——磁盘大小始终在减小。完整程序在 ch11/towersofhanoi.py 中。

你可以看到，解决 5 个磁盘的谜题需要 31 = 2^5 - 1 次移动。对于 64 个磁盘，需要 2^64 - 1 = 18446744073709551615 次移动。如果僧侣每秒移动一个磁盘，完成工作大约需要 5850 亿年。因为撰写本书时地球大约有 45 亿年的历史，所以我们不必太担心在他们完成时世界是否真的会终结。

## 11.7 互递归

在互递归中，协作的函数或方法会反复相互调用。

在前面的示例中，一个函数调用自身来解决更简单的问题。有时，一组协作的函数或方法会以递归方式相互调用。在本节中，我们将探讨这种互递归。这种技术比我们在前面几节中讨论的简单递归要先进得多。

我们将开发一个可以计算算术表达式值的程序，例如

```
3+4*5
(3+4)*5
1-(2-(3-(4-5)))
```

计算此类表达式比较复杂，因为 * 和 / 比 + 和 - 结合力更强，并且可以使用括号对子表达式进行分组。

图 5 显示了一组语法图，描述了这些表达式的语法。要了解语法图的工作原理，请考虑表达式 3+4*5：

- 进入表达式语法图。箭头直接指向 term，没有其他选择。
- 进入 term 语法图。箭头指向 factor，同样没有选择。
- 进入 factor 图。你有两个选择：沿顶部分支或底部分支。因为第一个输入标记是数字 3 而不是 (，所以沿底部分支。
- 接受输入标记，因为它与数字匹配。未处理的输入现在是 4+*5。
- 沿着从 number 出来的箭头到 factor 的末尾。如同函数调用，你现在回溯，返回到 term 图中 factor 元素的末尾。

![](img/750b92790cdabe8df976962ba8bc905d_606_0.png)

图 5 计算表达式的语法图

- 现在你又有选择了——在 term 图中循环返回，或退出。下一个输入标记是 +，它既不匹配 * 也不匹配 /，而循环返回需要 * 或 /。因此你退出，返回到 expression。
- 同样，你有选择——循环返回或退出。现在 + 匹配循环中的一个选择。接受输入中的 + 并返回到 term 元素。剩余输入是 4*5。

以这种方式，表达式被分解为由 + 或 - 分隔的一系列项，每个项被分解为由 * 或 / 分隔的一系列因子，每个因子要么是带括号的表达式，要么是一个数字。你可以将此分解绘制成一棵树。图 6 显示了表达式 3+4*5 和 (3+4)*5 如何从语法图推导出来。

![](img/750b92790cdabe8df976962ba8bc905d_607_0.png)

语法图为什么能帮助我们计算树的值？如果你看语法树，会发现它们准确地表示了哪些操作应首先执行。在第一棵树中，应先将 4 和 5 相乘，然后将结果加到 3。在第二棵树中，应先将 3 和 4 相加，然后将结果乘以 5。

在本节末尾，你将找到一个计算这些表达式的程序。该程序使用一个 tokenize 函数，将输入字符串分解为标记——数字、运算符和括号。（为简单起见，我们只接受正整数作为数字，并且不允许输入中有空格。）

要计算表达式的值，我们实现三个函数：expression、term 和 factor。expression 函数首先调用 term 来获取表达式第一个项的值。然后它检查下一个输入标记是否是 + 或 - 中的一个。如果是，它再次调用 term 并加上或减去它。

```
def expression(tokens) :
    value = term(tokens)
    done = False
    while not done and len(tokens) > 0 :
        next = tokens[0]
        if next == "+" or next == "-" :
            tokens.pop(0) # Discard "+" or "-"
            value2 = term(tokens)
            if next == "+" :
                value = value + value2
            else :
                value = value - value2
        else :
            done = True
    return value
```

term 函数以同样的方式调用 factor，乘以或除以因子值。

最后，factor 函数检查下一个标记是否是 (。如果不是，该标记必须是一个数字，值就是该数字。但是，如果下一个标记是 (，factor 函数会对 expression 进行递归调用。因此，这三个方法是互递归的。

```
def factor(tokens) :
    next = tokens.pop(0)
    if next == "(" :
        value = expression(tokens)
        tokens.pop(0) # Discard ")"
    else :
        value = next
    return value
```

要清楚地看到互递归，请跟踪表达式 (3+4)*5：

- expression 调用 term
- term 调用 factor
  - factor 消耗 ( 输入
  - factor 调用 expression
    - expression 最终返回 7 的值，消耗了 3 + 4。这是递归调用。
  - factor 消耗 ) 输入
  - factor 返回 7
- term 消耗输入 * 和 5 并返回 35
- expression 返回 35

与任何递归解决方案一样，你需要确保递归终止。在这种情况下，当你考虑 expression 调用自身的情况时，很容易看出这一点。第二次调用处理的子表达式比原始表达式更短。在每次递归调用中，至少消耗一些标记，因此递归最终必须结束。

## ch11/evaluator.py

```
##
# This program evaluates arithmetic expressions.
#

def main() :
    expr = input("Enter an expression: ")
    tokens = tokenize(expr)
    value = expression(tokens)
    print(expr + " = " + str(value))
```

