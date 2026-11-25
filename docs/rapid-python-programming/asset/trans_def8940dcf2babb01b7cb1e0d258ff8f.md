

0.66666666666666663

请注意，在等式 2+3*8 中，乘法优先于加法。你可以通过使用括号来改变顺序，(2+3)*8 结果为 40。另请注意 2/3 结果为 0。由于它是整数，它会返回相应的整数。如果你知道表达式会产生小数位，那么请从一开始就提供小数，否则你会损坏输出。

## 2.0.17 陷阱

你可能已经注意到，通过上面的示例，你可能会遇到许多陷阱。截断和转换是损坏的主要原因。在部署之前，请务必先测试你的工作。

## 2.0.18 整数转换

```python
>>> number=1234
>>> int(number)
1234
>>> int(12.34)
12
>>> round(12.34)
12.0
>>> oct(number)
'02322'
>>> hex(number)
'0x4d2'
>>> print 2**256
11579208923731619542357098500868790785326998466564
0564039457584007913129639936
>>> x=1234567890L
>>> y=3489493838
>>> x+y
4724061728L
>>> x**x
1524157875019052100L
>>> x*y
4308017044747661820L
```

如你所见，“python”原生支持大整数。但是，你可能会看到如上示例中列出的“L”标记。这实际上取决于操作系统。

## 2.1 条件与缩进

### 2.1.1 流程控制 if/else

help("if")
if 语句用于条件执行：请勿输入以下内容。

```
if stmt ::= "if" expression ":" suite
   ("elif" expression ":" suite)*
   ["else" ":" suite]
```

### 2.1.2 for 循环

help("for")
for 语句用于遍历序列（如字符串、元组或列表）或其他可迭代对象的元素。语法如下：

```
for_stmt ::= "for" target_list "in" expression_list ":" suite
   ["else" ":" suite]
```

### 2.1.3 while 循环

while 语句用于在表达式为真时重复执行。同样，语法如下。

```
while_stmt ::= "while" expression ":" suite
   ["else" ":" suite]
```

### 2.1.4 示例

现在我们可以了解一些关于流程和条件的知识。你可以使用交互式解释器，但请记住，如果你提前退出并稍后重新连接，则需要再次重新初始化 x=3 来测试条件。推荐的方法是将此内容输入到名为“conditions.py”的文件中。使用你喜欢的编辑器，使用以下命令运行它：“python ./conditions.py”。

请注意缩进！

```python
x=3
if x < 4:
   print "x is less then 4 x is ",x
if (x < 4 or x > 2):
   print "x is less then 4 and greater than 2, x=", x
    if x == 1:
        print "Item 1 - true value", x
    elif x == 2:
        print "Item 2 - true value", x
    elif x == 3:
        print "Item 3 - true value", x
    else:
        print "Default option if none listed", x
    for i in [1,2,3,4,5,6,7,8,9,10]:
        print "Iteration #", i
    for i in range(5):
        print i # note this prints up to 4
    while (x< 10):
        print "The while iteration is.", x
        x=x+1
```

缩进可以是空格或制表符。无论你选择哪种，都将设置脚本其余部分的缩进级别。运行“conditions.py”后，请随意编辑它并更改值。你可以删除缩进并阅读错误。凭借你所学的知识，你可以计算几乎任何算法。当然，输入函数和方法将完善你的知识，可以在下一章中找到。

### 2.1.5 条件与缩进

你可以使用交互式解释器或继续使用你喜欢的编辑器。将以下数据输入到名为 **“conditions.py”** 的文件中。
**请注意缩进！**

```python
    x=3
    if x < 4:
        print "x is less then 4 x is ",x # notice the space (is ",x)
    if (x < 4 or x > 2):
        print "x is less then 4 and greater then 2, x=", x # notice (x=", x)
    if x == 1:
        print "Item 1 - true value", x
    elif x == 2:
        print "Item 2 - true value", x
    elif x == 3:
        print "Item 3 - true value", x
    else:
        print "Default option if none listed", x
```

结果如下：

- *x 小于 4，x 为 3*
- *x 小于 4 且大于 2，x= 3*
- *项目 3 - 真值 3*

标准迭代：

```python
for i in [1,2,3,4,5]:
    print "Iteration #", i
```

结果：

- *迭代 # 1*
- *迭代 # 2*
- *迭代 # 3*
- *迭代 # 4*
- *迭代 # 5*

遍历范围：

```python
for i in range(5):
    print i # note this prints up to 4
```

结果：

- *0*
- *1*
- *2*
- *3*
- *4*

请注意，它从 0 到 4。你可以通过设置额外参数 range(1,5) 来更改起始位置，这样它将从 1 开始并以 4 结束。

```python
while (x< 10):
    print "The while iteration is.", x
    x=x+1
```

结果为：x 初始化为 **3**

- *while 迭代为。3*
- *while 迭代为。4*
- *while 迭代为。5*
- *while 迭代为。6*
- *while 迭代为。7*
- *while 迭代为。8*
- *while 迭代为。9*

请注意，缩进非常重要，可以是空格或制表符。
你首先选择的将为脚本其余部分设置键或级别。
请更改“conditions.py”中的一些值以获得不同的结果。

### 2.1.6 总结

在本章中，你将学习字符串的工作原理，以及如何将数字或字符串提供给变量和运算符。凭借迄今所学的知识，你可以计算几乎任何算法。但是，如果使用函数（方法），事情会更容易。这将在后续章节中讨论。

### 2.1.7 练习

图 0.1：
温度公式

摄氏度转华氏度公式 c* (9 /5) +32=x
此用例的 python 代码可以简单为 (c*9/5+32)

1. 使用交互式解释器浏览上面的示例。
2. 编写一个程序来计算 20 摄氏度并转换为华氏度。
3. 继续上一个练习，使用变量 'c' 在一行中计算摄氏度转华氏度，在另一行中计算华氏度转摄氏度。
4. 使用交互式解释器浏览上面的示例。
5. 创建一个程序，打印分配给变量 's' 的你的名字。
6. 将你的名字乘以 5，每次打印名字时换行。
7. 继续上一个练习，将变量 5 赋值给 x，并将 's' 乘以 'x'。
8. 使用交互式解释器浏览上面的示例。
9. 仅使用 c=20, c=25, c=30, c=40 打印摄氏度到华氏度的温度列表。
10. 如果温度超过 90 F，打印 (它很热)；如果温度低于 70 F，打印 (它很凉爽)；否则打印 (正好合适)。

## 3 输入 – 数据结构、模块

### 3.1 输入函数

### 3.1.1 input()

创建一个名为 'input.py' 的文件，包含以下两行。使用 'python ./input.py' 执行程序并输入数字 '2'。接下来，再次运行并输入字母 'd'。

```python
#input.py
x = input("Enter a number: ")
print "The square of number is", x*x
```

运行 'python input.py' 时的结果：

```
Enter a number: 2
The square of number is 4
```

再次输入 'python input.py'：

```
Enter a number: d
Traceback (most recent call last):
  File "input.py", line 1, in <module>
    x = input("Enter a number: ")
  File "<string>", line 1, in <module>
NameError: name 'd' is not defined
```

如你所见，'d' 未定义，因此程序崩溃！如果在代码中定义了 'd' 呢？创建一个包含以下内容的新文件并保存为 'input-hack.py'。

```python
#input-hack.py
d=5
x = input("Enter a number: ")
print "The square of number is", x*x
```

运行程序时，你现在可以输入任何数字，当你输入字母 'd' 时，它已经定义并应返回 25。'input()' 函数非常危险，因为它使用 'raw_input' 并使用 'eval()' 将数据转换为数字。再次运行程序并输入 2+2。它应返回 16。

如果将代码从 'x*x' 更改为 'x+x'，并再次使用以下内容运行脚本：

