

然而，该循环不适用，原因有二。首先，它显示了未使用的 0 条目。如果我们想跳过该条目，就不能简单地遍历列表的元素。我们需要一个传统的计数控制循环：

```
for i in range(1, len(counters)):
    print(counters[i])
```

该循环打印计数器值，但与示例输出不完全匹配。我们还想要对应的面值：

```
for i in range(1, len(counters)):
    print("%2d: %4d" % (i, counters[i]))
```

## 第 3 步 使用函数构建程序。

我们将为每个步骤提供一个函数：

- countInputs(sides)
- printCounters(counters)

主函数调用这些

```
counters = countInputs(6)
printCounters(counters)
```

countInputs 函数读取所有输入，递增匹配的计数器，并返回计数器列表。printCounters 函数打印面值和计数器的值，如前所述。

## 第 4 步 组装并测试程序。

本节末尾的清单显示了完整程序。有一个值得注意的特性是我们之前未讨论过的。在更新计数器 counters[value] = counters[value] + 1 时，我们要确保用户没有提供会导致列表越界错误的错误输入。因此，我们拒绝小于 1 或大于 sides 的输入。

下表显示测试用例及其预期输出。为节省空间，输出中仅显示计数器。

| 测试用例 | 预期输出 | 注释 |
|---|---|---|
| 1 2 3 4 5 6 | 1 1 1 1 1 1 | 每个数字出现一次。 |
| 1 2 3 | 1 1 1 0 0 0 | 未出现的数字计数应为零。 |
| 1 2 3 1 2 3 4 | 2 2 2 1 0 0 | 计数器应反映每个输入出现的次数。 |
| (无输入) | 0 0 0 0 0 0 | 这是合法输入；所有计数器均为零。 |
| 0 1 2 3 4 5 6 7 | 错误 | 每个输入应在 1 到 6 之间。 |

以下是完整程序：

## ch06/dice.py

```
1 ##
2 # This program reads a sequence of die toss values and prints how many times
3 # each value occurred.
4 #
def main() :
    counters = countInputs(6)
    printCounters(counters)

# Reads a sequence of die toss values between 1 and sides (inclusive)
# and counts how frequently each of them occurs.
# @param sides the die's number of sides
# @return a list whose ith element contains the number of times the value i
# occurred in the input. The 0 element is unused.
def countInputs(sides) :
    counters = [0] * (sides + 1) # counters[0] is not used.
    print("Please enter values, Q to quit:")
    userInput = input("")
    while userInput.upper() != "Q" :
        value = int(userInput)
        # Increment the counter for the input value.
        if value >= 1 and value <= sides :
            counters[value] = counters[value] + 1
        else :
            print(value, "is not a valid input.")
        # Read the next value.
        userInput = input("")
    return counters

# Prints a table of die value counters.
# @param Counters a list of counters. counters[0] is not printed.
def printCounters(counters) :
    for i in range(1, len(counters)) :
        print("%2d: %4d" % (i, counters[i]))

# Start the program.
main()
```

## 程序运行

```
Please enter values, Q to quit: 1
2
3
1
2
3
4
Q
1:  2
2:  2
3:  2
4:  1
5:  0
6:  0
```

## 6.6 问题解决：通过操作实物发现算法

![](img/750b92790cdabe8df976962ba8bc905d_333_0.png)

在第 6.5 节中，你学习了如何通过组合和调整已知操作和算法来解决问题。但当你不知道如何为任务应用标准算法时，该怎么办？在本节中，你将学习一种通过操作实物来发现算法的技术。

考虑以下任务：给定一个大小为偶数的列表，你需要交换其前半部分和后半部分。例如，如果列表包含以下八个数字

```
9 13 21 4 11 7 1 3
```

则应将其更改为

```
11 7 1 3 9 13 21 4
```

许多学生发现想出一个算法相当具有挑战性。他们可能知道需要一个循环，并意识到应该插入元素（第 6.2.2 节）或交换元素（第 6.3.8 节），但他们可能缺乏足够的直觉来绘制图表、描述算法或编写伪代码。

使用一系列硬币、扑克牌或玩具来可视化值列表。

发现算法的一种有用技术是操作实物。首先排列一些对象来表示列表。硬币、扑克牌或小玩具是不错的选择。这里我们排列八枚硬币：

![](img/750b92790cdabe8df976962ba8bc905d_333_1.png)

现在让我们退后一步，看看可以做什么来改变硬币的顺序。我们可以移除一枚硬币（第 6.2.4 节）：

![](img/750b92790cdabe8df976962ba8bc905d_333_2.png)

我们可以插入一枚硬币（第 6.2.2 节）：

![](img/750b92790cdabe8df976962ba8bc905d_333_3.png)

或者我们可以交换两枚硬币（第 6.3.8 节）。

![](img/750b92790cdabe8df976962ba8bc905d_334_0.png)

请立即排列一些硬币并尝试这三种操作，以便熟悉它们。

那么，这对我们解决问题（即交换列表的前半部分和后半部分）有什么帮助呢？

让我们通过将第一枚硬币与第五枚硬币交换来把第一枚硬币放到位。不过，作为 Python 程序员，我们会说我们交换了位置 0 和 4 的硬币：

![](img/750b92790cdabe8df976962ba8bc905d_334_1.png)

接下来，我们交换位置 1 和 5 的硬币：

![](img/750b92790cdabe8df976962ba8bc905d_334_2.png)

再交换两次，就完成了：

![](img/750b92790cdabe8df976962ba8bc905d_334_3.png)

现在一个算法变得清晰了：

```
i = 0
# ... (we'll think about that in a minute)
While (don't know yet)
  Swap elements at positions i and j
  i = i + 1
  j = j + 1
```

变量 j 从哪里开始？当我们有八枚硬币时，位置零的硬币被移动到位置 4。一般来说，它被移动到列表中间，即位置 length / 2。

我们需要进行多少次迭代？我们需要交换前半部分的所有硬币。也就是说，我们需要交换 length / 2 枚硬币。伪代码如下

```
i = 0
j = length / 2
While (i < length / 2)
  Swap elements at positions i and j
  i = i + 1
  j = j + 1
```

模拟伪代码执行是个好主意（参见第 4.2 节）。你可以使用回形针来标记变量 i 和 j 的位置。如果模拟成功，则我们知道伪代码中没有“离-by-one”错误。自查 29 要求你进行模拟，练习 P6.10 要求你将伪代码翻译为 Python。练习 R6.26 建议通过反复移除和插入硬币来交换列表两半的另一种算法。

> 你可以使用回形针作为位置标记或计数器。

许多人发现，操作实物比绘制图表或在脑中推演算法要不那么令人生畏。当你需要设计新算法时，不妨试一试！

以下是实现我们算法的完整程序：

## ch06/swaphaves.py

```
1 ##
2 # This program implements an algorithm that swaps the first and second halves of a list.
3 #
4
5 def main() :
6    values = [ 9, 13, 21, 4, 11, 7, 1, 3]
7    i = 0
8    j = len(values) // 2
9    while i < len(values) // 2 :
10       swap(values, i, j)
11       i = i + 1
12       j = j + 1
13
14 print(values)
15
16 # Swaps the elements of a list at given positions.
17 # param a the list
18 # param i the first position
19 # param j the second position
20 #
def swap(a, i, j) :
    temp = a[i]
    a[i] = a[j]
    a[j] = temp

# Start the program.
main()
```

- 29. 使用两个回形针指示 i 和 j 的位置，模拟本节开发的算法。解释为什么伪代码中没有越界错误。

- 30. 拿出一些硬币，使用两个回形针指示 i 和 j 的位置，模拟以下伪代码。

  ```
  i = 0
  j = length - 1
  While i < j
      Swap elements at positions i and j.
      Increment i.
      Increment j.
  ```

  该算法做什么？

- 31. 考虑重新排列列表中所有元素的任务，使偶数排在前面。否则，顺序无关紧要。例如，列表

  ```
  1 4 14 2 3 5 6 23
  ```

  可以重新排列为

  ```
  4 2 14 6 1 3 5 23
  ```

  使用硬币和回形针，通过交换元素发现解决此任务的算法，然后用伪代码描述它。

- 32. 为自查 31 的任务发现一种使用元素移除和插入而不是交换的算法。

- 33. 考虑第 4.5.3 节中查找输入序列中最大元素（而不是列表中最大元素）的算法。为什么从一副牌中选取扑克牌比将玩具士兵排成一列更能可视化该算法？

![](img/750b92790cdabe8df976962ba8bc905d_336_0.png)

- 34. 在 Python 中，可以使用切片运算符（专题 6.2）交换列表的两半：

  ```
  n = len(values)
  values = values[n // 2:] + values[:n // 2]
  ```

  比较使用此方法与第 6.6 节中使用的方法移动的元素数量。

- 35. 你可以通过操作实物来发现自查 34 的解决方案吗？

