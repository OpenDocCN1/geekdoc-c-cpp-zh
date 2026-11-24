

29. 你会如何修改 investment.py 程序的循环，以打印所有余额，直到投资翻倍？

Practice It 现在你可以尝试本章末尾的练习：R4.18、R4.19、P4.8。

## Programming Tip 4.1

### 计算迭代次数

为循环找到正确的下界和上界可能会让人困惑。应该从 0 开始还是从 1 开始？应该使用 < 还是 <= 作为终止条件？

计算迭代次数是更好地理解循环的非常有用的方法。对于具有不对称边界的循环，计数更容易。循环

```
i = a
while i < b :
    ...
    i = i + 1
```

执行 b - a 次。等效的 for 循环也是如此

```
for i in range(a, b) :
```

这些不对称边界对于遍历字符串中的字符特别有用：循环

```
for i in range(0, len(str)) :
    do something with i and str[i]
```

运行 len(str) 次，且 i 遍历从 0 到 len(str) - 1 的所有有效字符串位置。（因为这些循环非常常见，你可以在调用 range 函数时省略 0。）

具有对称边界的循环，

```
i = a
while i <= b :
    ...
    i = i + 1
```

执行 b - a + 1 次。这个 "+1" 是许多编程错误的根源。例如，当 a 为 10，b 为 20 时，i 将依次取值 10、11、12、13、14、15、16、17、18、19 和 20。这些是十一个值：20 - 10 + 1。

可视化这个 "+1" 错误的一种方法是看篱笆。每个区间左侧有一个篱笆柱，最后一个区间右侧还有一个最终柱。忘记计算最后一个值通常被称为“篱笆柱错误”。

在 Python for 循环中，这个 "+1" 可能非常明显：

```
for year in range(1, numYears + 1) :
```

你必须指定一个上界，它比要包含在范围内的最后一个值大 1。

![](img/750b92790cdabe8df976962ba8bc905d_204_0.png)

对于有四个区间的篱笆，你需要多少根柱子？对于此类问题，很容易“差一”吗？

## 编写循环

本操作指南将引导你完成实现循环语句的过程。

### 问题陈述

读取十二个温度值（每个月一个），并显示温度最高的月份编号。例如，根据 http://worldclimate.com，死亡谷的平均最高气温（按月顺序，摄氏度）为：18.2 22.6 26.4 31.1 36.6 42.2 45.7 44.5 40.2 33.1 24.2 17.6 在这种情况下，温度最高（45.7 摄氏度）的月份是七月，程序应显示 7。

![](img/750b92790cdabe8df976962ba8bc905d_205_0.png)

![](img/750b92790cdabe8df976962ba8bc905d_205_1.png)

### 步骤 1

确定循环内部必须完成的工作。

- 读取另一个项目。
- 更新一个值（例如银行余额或总计）。
- 递增计数器。

如果你无法弄清楚循环内部需要什么，先写下如果你亲手解决问题会采取的步骤。例如，对于最高温度问题，你可能会写

```
Read first value.
Read second value.
If second value is higher than the first, set highest temperature to that value, highest month to 2.
Read next value.
If value is higher than the first and second, set highest temperature to that value, highest month to 3.
Read next value.
If value is higher than the highest temperature seen so far, set highest temperature to that value,
highest month to 4.
...
```

现在查看这些步骤，并将其归纳为一组可以放入循环体中的统一操作。第一个操作很简单：

```
Read next value.
```

下一个操作更棘手。在我们的描述中，我们使用了“高于第一个”、“高于第一个和第二个”和“高于迄今看到的最高温度”等测试。我们需要确定一个适用于所有迭代的单一测试。最后一种表述是最通用的。同样，我们必须找到一种通用的方法来设置最高月份。我们需要一个存储当前月份的变量，范围从 1 到 12。然后我们可以制定第二个循环操作：

```
If value is higher than the highest temperature,
set highest temperature to that value,
and set highest month to current month.
```

总而言之，我们的循环是

```
Repeat
Read next value.
If value is higher than the highest temperature,
set highest temperature to that value.
set highest month to current month.
Increment current month.
```

### 步骤 2 指定循环条件。

你希望在循环中达到什么目标？典型示例包括

- 计数器是否已达到其最终值？
- 是否已读取最后一个输入值？
- 一个值是否已达到给定阈值？

在我们的示例中，我们只希望当前月份达到 12。

### 步骤 3 确定循环类型。

我们区分两种主要的循环类型。计数控制循环执行确定的次数。在事件控制循环中，迭代次数事先未知——循环执行直到发生某个事件。

计数控制循环可以实现为 for 语句。for 语句可以遍历容器（如字符串）的各个元素，也可以与 range 函数一起用于遍历整数序列。

事件控制循环实现为 while 语句，其中循环条件决定循环何时终止。有时，终止循环的条件会在循环体中间发生变化。在这种情况下，你可以使用一个布尔变量来指定何时准备好退出循环；这样的变量称为标志。遵循以下模式：

```
done = False
while not done :
    Do some work.
    If all work has been completed :
        done = True
    else :
        Do more work.
```

总结，

- 如果你需要遍历容器的所有元素，而不考虑它们的位置，请使用普通 for 循环。
- 如果你需要遍历整数范围，请使用带 range 函数的 for 循环。
- 否则，使用 while 循环。

在我们的示例中，我们读取 12 个温度值。因此，我们选择一个使用 range 函数遍历整数序列的 for 循环。

### 步骤 4 设置首次进入循环时的变量。

列出循环中使用和更新的所有变量，并确定如何初始化它们。通常，计数器初始化为 0 或 1，总计初始化为 0。

在我们的示例中，变量为

```
currentMonth
highestValue
highestMonth
```

我们需要小心如何设置最高温度值。不能简单地将其设置为 0。毕竟，我们的程序需要处理南极洲的温度值，这些值可能都是负数。

一个好的选择是将最高温度值设置为第一个输入值。当然，那样的话我们需要记住只再读取 11 个值，且当前月份从 2 开始。

我们还需要将最高月份初始化为 1。毕竟，在澳大利亚城市，我们可能永远找不到比一月更温暖的月份。

### 步骤 5 循环结束后处理结果。

在许多情况下，所需结果只是循环体中更新的一个变量。例如，在我们的温度程序中，结果是最高月份。有时，循环计算有助于最终结果的值。例如，假设你被要求计算平均温度。那么循环应计算总和，而不是平均值。循环完成后，你就可以计算平均值：用总和除以输入的数量。

### 这是我们的完整循环：

```
Read first value; store as highestValue.
highestMonth = 1
For currentMonth from 2 to 12
  Read next value.
  If value is higher than the highest value
    Set highest value to that value.
    Set highest month to current month.
```

### 步骤 6 使用典型示例跟踪循环。

如第 4.2 节所述，手动跟踪你的循环代码。选择不太复杂的示例值——执行循环 3-5 次足以检查最常见的错误。在首次和最后一次进入循环时要特别注意。

有时，你希望做一些小修改以使手动跟踪可行。例如，在手动跟踪投资翻倍问题时，使用 20% 的利率而不是 5%。在手动跟踪温度循环时，使用 4 个数据值，而不是 12。

假设数据为 22.6 36.6 44.5 24.2。以下是跟踪：

| 当前月份 | 当前值 | 最高月份 | 最高值 |
| :--- | :--- | :--- | :--- |
| / | / | / | 22.6 |
| 2 | 36.6 | 2 | 36.6 |
| 3 | 44.5 | 3 | 44.5 |
| 4 | 24.2 | | |

跟踪表明最高月份和最高值已正确设置。

### 步骤 7 在 Python 中实现循环。

以下是我们 Python 的循环。练习 P4.4 要求你完成程序。

```
highestValue = int(input("Enter a value: "))
highestMonth = 1
for currentMonth in range(2, 13) :
  nextValue = int(input("Enter a value: "))
  if nextValue > highestValue :
    highestValue = nextValue
    highestMonth = currentMonth
print(highestMonth)
```

## 4.7 嵌套循环

在第 3.3 节中，你学习了如何嵌套两个 if 语句。同样，复杂的迭代有时需要嵌套循环：一个循环嵌套在另一个循环语句中。处理表格时，嵌套循环会自然出现。外层循环遍历表格的所有行。内层循环处理当前行中的列。

