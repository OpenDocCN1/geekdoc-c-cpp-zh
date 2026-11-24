

值大于 100。你需要遍历所有元素，直到找到匹配项或到达列表末尾：

```
limit = 100
pos = 0
found = False
while pos < len(values) and not found :
    if values[pos] > limit :
        found = True
    else :
        pos = pos + 1

if found :
    print("Found at position:", pos)
else :
    print("Not found")
```

线性搜索按顺序检查元素，直到找到匹配项。

此算法称为线性搜索或顺序搜索，因为你按顺序检查元素。

### 6.3.6 收集和计数匹配项

在前一节中，你学习了如何找到满足特定条件的第一个元素的位置。假设我们想要知道所有匹配项。你可以简单地将它们追加到最初为空的列表中。

在这里，我们收集所有大于 100 的值：

```
limit = 100
result = []
for element in values :
    if (element > limit) :
        result.append(element)
```

有时你只想知道有多少个匹配项，而不需要计数它们。这时，你可以递增一个计数器，而不是收集匹配项：

```
limit = 100
counter = 0
for element in values :
    if (element > limit) :
        counter = counter + 1
```

### 6.3.7 删除匹配项

常见的处理任务是删除所有匹配特定条件的元素。例如，假设我们想要从列表中删除所有长度小于 4 的字符串。当然，你遍历列表并查找匹配的元素：

```
for i in range(len(words)) :
    word = words[i]
    if len(word) < 4 :
        Remove the element at index i.
```

但有一个微妙的问题。在删除元素后，for 循环会递增 i，从而跳过下一个元素。考虑这个具体示例，其中 words 包含字符串 "Welcome"、"to"、"the"、"island"。当 i 为 1 时，我们删除索引 1 处的单词 "to"。然后 i 递增到 2，而单词 "the"（现在位于位置 1）从未被检查。

| i | 单词列表 |
|---|---|
| 0 | "Welcome" "to" "the" "island" |
| 1 | "Welcome" "the" "island" |
| 2 | "Welcome" "the" "island" |

删除单词时不应递增索引。适当的伪代码是

```
If the element at index i matches the condition
Remove the element.
Else
Increment i.
```

因为我们不总是递增索引，所以 for 循环不适用于此算法。相反，使用 while 循环：

```
i = 0
while i < len(words) :
    word = words[i]
    if len(word) < 4 :
        words.pop(i)
    else :
        i = i + 1
```

### 6.3.8 交换元素

你经常需要交换列表中的元素。例如，可以通过反复交换未按顺序排列的元素来对列表进行排序。

考虑交换列表 values 中位置 i 和 j 处的元素的任务。我们希望将 values[i] 设置为 values[j]。但这会覆盖当前存储在 values[i] 中的值，因此我们希望先将其保存：

交换两个元素时，使用临时变量。

```
temp = values[i]
values[i] = values[j]
values[j] = temp
```

图 7 显示了该过程。

![](img/750b92790cdabe8df976962ba8bc905d_317_0.png)

要交换两个元素，你需要一个临时变量。

![](img/750b92790cdabe8df976962ba8bc905d_318_0.png)

图 7 交换列表元素

有关交换两个元素的另一种方法，请参见专题 6.6。

### 6.3.9 读取输入

从用户读取输入并将其存储在列表中以供以后处理是非常常见的。从空列表开始，在读取每个值时，将该值追加到列表末尾：

```
values = []
print("Please enter values, Q to quit:")
userInput = input("")
while userInput.upper() != "Q" :
    values.append(float(userInput))
    userInput = input("")
```

在此循环中，用户每行输入一个数字，如下所示：

```
Please enter values, Q to quit:
32
29
67.5
Q
```

以下程序将这些算法付诸实践，解决我们在本章开头设定的任务：标记输入序列中的最大值。

ch06/largest.py

```
1 ##
2 # This program reads a sequence of values and prints them, marking the largest value.
3 #
4 #
5 # Create an empty list.
6 values = []
7
8 # Read the input values.
9 print("Please enter values, Q to quit:")
10 userInput = input("")
11 while userInput.upper() != "Q" :
12     values.append(float(userInput))
13     userInput = input("")
14
15 # Find the largest value.
16 largest = values[0]
17 for i in range(1, len(values)) :
18     if values[i] > largest :
19         largest = values[i]
20
21 # Print all values, marking the largest.
22 for element in values :
23     print(element, end="")
24     if element == largest :
25         print(" <= largest value", end="")
26     print()
```

### 程序运行

```
Please enter values, Q to quit:
32
54
67.5
29
35
80
115
44.5
100
65
Q
32
54
67.5
29
35
80
115 <= largest value
44.5
100
65
```

### **自检**

- 13. 给定这些输入，`largest.py` 程序的输出是什么？

  ```
  20
  10
  20
  Q
  ```

- 14. 编写一个循环，计算列表中等于零的元素个数。

- 15. 考虑查找列表中最大元素的算法。为什么我们不用零来初始化 `largest` 和 `i`，如下所示？

  ```
  largest = 0
  for i in range(len(values)) :
      if values[i] > largest :
          largest = values[i]
  ```

- 16. 打印分隔符时，我们跳过了初始元素之前的分隔符。重写循环，使分隔符在每个元素 *之后* 打印，最后一个元素除外。

- 17. 用于打印带分隔符的列表的这些语句有什么问题？

  ```
  print(values[0], end="")
  for i in range(1, len(values)) :
      print(",", values[i], end="")
  print("*", values[i], end="")
  ```

- 18. 考虑从列表中删除匹配项的算法。如何通过按逆序访问元素来简化该算法？

**练习** 现在你可以尝试本章末尾的这些练习：R6.16, R6.17, P6.17。

## 6.4 在函数中使用列表

列表可以作为函数参数和返回值出现。

函数可以接受列表作为参数。例如，以下函数计算浮点值列表的总和：

```
def sum(values) :
    total = 0
    for element in values :
        total = total + element
    return total
```

此函数访问列表元素，但不修改它们。也可以修改列表的元素。以下函数将列表的所有元素乘以给定因子：

```
def multiply(values, factor) :
    for i in range(len(values)) :
        values[i] = values[i] * factor
```

图 8 跟踪函数调用

```
multiply(scores, 10)
```

使用列表参数调用函数时，函数接收的是列表引用，而不是列表的副本。

注意以下步骤：

- 创建参数变量 values 和 factor。1
- 参数变量用调用中传递的参数初始化。在我们的例子中，values 设置为 scores，factor 设置为 10。请注意，values 和 scores 是同一列表的引用。2
- 函数将所有列表元素乘以 10。3
- 函数返回。其参数变量被删除。但是，scores 仍然引用带有修改元素的列表。4

函数可以返回列表。只需在函数中构建结果并返回它。在此示例中，squares() 函数返回从 0^2 到 (n - 1)^2 的平方列表：

```
def squares(n) :
    result = []
    for i in range(n) :
        result.append(i * i)
    return result
```

![](img/750b92790cdabe8df976962ba8bc905d_321_0.png)

![](img/750b92790cdabe8df976962ba8bc905d_321_1.png)

![](img/750b92790cdabe8df976962ba8bc905d_321_2.png)

![](img/750b92790cdabe8df976962ba8bc905d_321_3.png)

图 8 multiply 函数调用跟踪

以下示例程序从标准输入读取值，将它们乘以 10，并按逆序打印结果。该程序使用三个函数：

- readFloats 函数返回一个列表，使用第 6.3.1 节的算法。
- multiply 函数有一个列表参数。它修改列表元素。
- printReversed 函数也有一个列表参数，但它不修改列表元素。

ch06/reverse.py

```
1 ##
2 # This program reads, scales and reverses a sequence of numbers.
3 #
4 #
5 def main() :
6    numbers = readFloats(5)
7    multiply(numbers, 10)
8    printReversed(numbers)
9 #
10 # Reads a sequence of floating-point numbers.
11 # @param numberOfInputs the number of inputs to read
12 # @return a list containing the input values
13 #
14 def readFloats(numberOfInputs) :
15    print("Enter", numberOfInputs, "numbers:")
16    inputs = []
17    for i in range(numberOfInputs) :
18       value = float(input(""))
19       inputs.append(value)
20    return inputs
21 #
22 # Multiplies all elements of a list by a factor.
23 # @param values a list of numbers
24 # @param factor the value with which element is multiplied
25 #
26 def multiply(values, factor) :
27    for i in range(len(values)) :
28       values[i] = values[i] * factor
29 #
30 # Prints a list in reverse order.
31 # @param values a list of numbers
32 #
33 def printReversed(values) :
34    # Traverse the list in reverse order, starting with the last element
35    i = len(values) - 1
36    while i >= 0 :
37       print(values[i], end = " ")
38       i = i - 1
39    print()
40 #
41 # Start the program.
42 main()
```

### 程序运行

```
Enter 5 numbers:
12
```

