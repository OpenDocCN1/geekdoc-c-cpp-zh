

```
and
s = 0
if x > 0 :
    s = s + 1
elif y > 0 :
    s = s + 1
```

## R3.3 找出以下 if 语句中的错误。

```
a. if x > 0 then
print(x)
```

```
b. if 1 + x == x ** sqrt(2) :
y = y * x
```

```
c. if x = 1 :
y += 1
```

```
d. xStr = input("Enter an integer value")
x = int(xStr)
if xStr.isdigit() :
    sum = sum + x
else :
    print("Bad input for x")
```

```
e. LetterGrade = "F"
if grade >= 90 :
    LetterGrade = "A"
if grade >= 80 :
    LetterGrade = "B"
if grade >= 70 :
    LetterGrade = "C"
if grade >= 60 :
    LetterGrade = "d"
```

## R3.4 这些代码片段打印什么？

```
a. n = 1
m = -1
if n < -m :
    print(n)
else :
    print(m)
```

```
b. n = 1
m = -1
if -n > m :
    print(n)
else :
    print(m)
```

```
c. x = 0.0
y = 1.0
if abs(x - y) < 1 :
    print(x)
else :
    print(y)
```

```
d. x = sqrt(2.0)
y = 2.0
if x * x == y :
    print(x)
else :
    print(y)
```

## R3.5 假设 x 和 y 是包含数字的变量。编写一个代码片段，如果 x 为正则将 y 设置为 x，否则设置为 0。

## R3.6 假设 x 和 y 是包含数字的变量。编写一个代码片段，在不调用 abs 函数的情况下将 y 设置为 x 的绝对值。使用 if 语句。

## R3.7 解释为什么比较浮点数比比较整数更困难。编写 Python 代码来测试整数 n 是否等于 10，以及浮点数 x 是否大约等于 10。

## R3.8 很容易混淆 = 和 == 运算符。编写一个包含以下语句的测试程序
if floor = 13
你会得到什么错误消息？编写另一个包含以下语句的测试程序
count == 0
运行程序时会发生什么？

## R3.9 棋盘上的每个方格都可以用一个字母和一个数字来描述，例如本示例中的 g5：

![](img/750b92790cdabe8df976962ba8bc905d_162_0.png)

以下伪代码描述了一个算法，用于确定给定字母和数字的方格是深色（黑色）还是浅色（白色）。

```
If the letter is an a, c, e, or g
  If the number is odd
    color = "black"
  Else
    color = "white"
Else
  If the number is even
    color = "black"
  Else
    color = "white"
```

使用编程提示 3.2 中的过程，以输入 g5 跟踪此伪代码。

## R3.10 为练习 R3.9 的算法提供一组四个测试用例，以覆盖所有分支。

## R3.11 在排程程序中，我们想检查两个预约是否重叠。为简单起见，预约从整点开始，我们使用军用时间（小时为 0–24）。以下伪代码描述了一个算法，用于确定开始时间为 start1 结束时间为 end1 的预约是否与开始时间为 start2 结束时间为 end2 的预约重叠。

```
If start1 > start2
    s = start1
Else
    s = start2
If end1 < end2
    e = end1
Else
    e = end2
If s < e
    The appointments overlap.
Else
    The appointments don't overlap.
```

用一个从 10–12 的预约和一个从 11–13 的预约，然后用一个从 10–11 的预约和一个从 12–13 的预约来跟踪此算法。

## R3.12 为练习 R3.11 中的算法绘制流程图。

## R3.13 为练习 P3.18 中的算法绘制流程图。

## R3.14 为练习 P3.20 中的算法绘制流程图。

## R3.15 为练习 R3.11 中的算法开发一组测试用例。

## R3.16 为练习 P3.20 中的算法开发一组测试用例。

## R3.17 编写一个程序的伪代码，提示用户输入月份和日期，并打印出它是否是以下四个节日之一：
- 元旦（1 月 1 日）
- 独立日（7 月 4 日）
- 退伍军人日（11 月 11 日）
- 圣诞节（12 月 25 日）

## R3.18 编写一个程序的伪代码，根据以下表格为测验分配字母等级：

| 分数 | 等级 |
|-------|-------|
| 90–100 | A |
| 80–89 | B |
| 70–79 | C |
| 60–69 | D |
| < 60 | F |

## R3.19 解释 Python 中字符串的字典序与词典或电话簿中单词的顺序有何不同。提示：考虑 IBM、wiley.com、Century 21 和 while-U-Wait 等字符串。

## R3.20 以下哪组字符串在字典序中排在前面？
- a. "Tom", "Jerry"
- b. "Tom", "tomato"
- c. "church", "Churchill"
- d. "car manufacturer", "carburetor"
- e. "Harry", "hairy"
- f. "Python", " Car"
- g. "Tom", "Tom"
- h. "Car", "Car!"
- i. "car", "bar"

## R3.21 解释 if/elif/else 序列与嵌套 if 语句之间的区别。分别给出一个示例。

## R3.22 给出一个测试顺序无关紧要的 if/elif/else 序列示例。给出一个测试顺序重要的示例。

## R3.23 将第 3.4 节中的条件改写为使用 < 运算符而不是 > 运算符。这对比较顺序有什么影响？

## R3.24 为练习 P3.25 中的税务程序提供一组测试用例。手动计算预期结果。

## R3.25 通过找出布尔输入 p、q 和 r 的所有组合的布尔表达式的真值，完成以下真值表。

| p | q | r | (p and q) or not r | not (p and (q or not r)) |
|---|---|---|---|---|
| 假 | 假 | 假 | | |
| 假 | 假 | 真 | | |
| 假 | 真 | 假 | | |
| ... | ... | ... | | |
| 5 个更多组合 | | | | |
| ... | | | | |

## R3.26 判断正误？对于任何布尔条件 A 和 B，A and B 与 B and A 相同。

## R3.27 许多搜索引擎的“高级搜索”功能允许您使用布尔运算符进行复杂查询，例如 “(cats OR dogs) AND NOT pets”。将这些搜索运算符与 Python 中的布尔运算符进行对比。

## R3.28 假设 b 的值为 False，x 的值为 0。以下每个表达式的值是多少？
- a. b and x == 0
- b. b or x == 0
- c. not b and x == 0
- d. not b or x == 0
- e. b and x != 0
- f. b or x != 0
- g. not b and x != 0
- h. not b or x != 0

## R3.29 简化以下表达式。这里，b 是 bool 类型的变量。
- a. b == True
- b. b == False
- c. b != True
- d. b != False

## R3.30 简化以下语句。这里，b 是包含布尔值的变量，n 是包含整数值的变量。
- a. if n == 0 :
     b = True
     else :
     b = False
- b. if n == 0 :
     b = False
     else :
     b = True
- c. if n > 1 :
     if n < 2 :
     b = True
     b = False
- d. if n < 1 :
     b = True
     else :
     b = n > 2

## R3.31 以下程序有什么问题？

```
inputStr = input("Enter the number of quarters: ")
quarters = int(inputStr)
if inputStr.isdigit() :
    total = total + quarters * 0.25
    print("Total: ", total)
else :
    print("Input error. ")
```

## 编程练习

### P3.1 编写一个程序，读取一个整数并打印它是负数、零还是正数。

### P3.2 编写一个程序，读取一个浮点数，如果数字为零则打印 "zero"。否则，打印 "positive" 或 "negative"。如果数字的绝对值小于 1，则添加 "small"；如果超过 1,000,000，则添加 "large"。

### P3.3 编写一个程序，读取一个整数并打印该数字有多少位数字，方法是检查该数字是否为 10、≥ 100 等等。（假设所有整数都小于十亿。）如果数字为负数，首先将其乘以 -1。

### P3.4 编写一个程序，读取三个数字，如果它们都相同则打印 "all the same"，如果它们都不同则打印 "all different"，否则打印 "neither"。

### P3.5 编写一个程序，读取三个数字，如果它们按递增顺序排列则打印 "increasing"，如果按递减顺序排列则打印 "decreasing"，否则打印 "neither"。这里，“increasing”意味着“严格递增”，即每个值都大于其前一个值。序列 3 4 4 不被视为递增。

### P3.6 重复练习 P3.5，但在读取数字之前，询问用户递增/递减应该是“严格”还是“宽松”。在宽松模式下，序列 3 4 4 是递增的，序列 4 4 4 既是递增的也是递减的。

### P3.7 编写一个程序，读取三个整数，如果它们按升序或降序排列则打印 "in order"，否则打印 "not in order"。例如，
- 1 2 5 in order
- 1 5 2 not in order
- 5 2 1 in order
- 1 2 2 in order

### P3.8 编写一个程序，读取四个整数，如果输入由两个匹配对组成（任意顺序）则打印 "two pairs"，否则打印 "not two pairs"。例如，
- 1 2 2 1 two pairs
- 1 2 2 3 not two pairs
- 2 2 2 2 two pairs

### P3.9 编写一个程序，读取一个温度值以及表示摄氏度的字母 C 或表示华氏度的字母 F。打印在给定温度和海平面下水是液体、固体还是气体。

### P3.10 水的沸点每升高 300 米（或 1,000 英尺）大约下降一摄氏度。改进练习 P3.9 的程序，以允许用户以米或英尺提供海拔高度。

### P3.11 为练习 P3.10 添加错误处理。如果用户为海拔提供了无效单位，则打印错误消息并结束程序。

### P3.12 编写一个程序，将字母等级转换为数字等级。字母等级为 A、B、C、D 和 F，可能后面跟着 + 或 -。它们的数值分别为 4、3、2、1 和 0。没有 F+ 或 F-。A+ 使数值增加 0.3，但是 A- 的值为 4.0。
Enter a letter grade: B-
The numeric value is 2.7.

### P3.13 编写一个程序，将 0 到 4 之间的数字转换为最接近的字母等级。例如，数字 2.8（可能是几个等级的平均值）将被转换为 B-。平局时优先选择更好的等级；例如，2.85 应该是 B。

### P3.14 编写一个程序，获取用户输入，使用以下速记符号描述一张扑克牌：
- A Ace（A）
- 2 ... 10 卡面值
- J Jack（J）
- Q Queen（Q）
- K King（K）
- D Diamonds（方块）
- H Hearts（红桃）
- S Spades（黑桃）
- C Clubs（梅花）

