

## 第11章

### 递归

![](img/750b92790cdabe8df976962ba8bc905d_578_0.png)

### 本章目标

- 学会“递归思考”
- 能够使用递归辅助函数
- 理解递归与迭代的关系
- 理解何时使用递归会影响算法效率
- 分析用递归比用迭代容易得多的问题
- 使用互递归处理具有递归结构的数据

### 本章内容

- 11.1 再探三角形数 556
- 11.2 问题求解：递归思考 560
- 11.3 递归辅助函数 565
- 11.4 递归的效率 566
- 11.5 排列 571
- 11.6 回溯 575
- 11.7 互递归 583

![](img/750b92790cdabe8df976962ba8bc905d_579_0.png)

递归方法是一种将复杂计算问题分解为更简单（通常更小）问题的强大技术。“递归”一词指的是在求解问题的过程中，相同的计算会重复出现或多次发生。递归通常是思考问题最自然的方式，而且有些计算如果不使用递归就非常难以完成。本章将向你展示简单和复杂的递归示例，并教你如何“递归思考”。

### 1.1.1 再探三角形数

第5章包含编写递归函数的简单介绍——递归函数是指使用更简单的输入调用自身的函数。在第5章中，你学习了如何打印如下三角形图案：

```
[]
[]
[] []
[] [] []
```

关键观察是：如果你知道如何打印蓝色显示的较小三角形图案，那么你就可以打印给定边长的三角形图案。

在本节中，我们将稍微修改示例，并使用递归来计算边长为n的三角形的面积，假设每个[]正方形的面积为1。这个值有时被称为第n个三角形数。例如，从上面的三角形可以看出，第三个三角形数是6，第四个三角形数是10。

如果三角形的边长为1，则三角形由一个正方形组成，其面积为1。让我们先处理这种情况：

```
def triangleArea(sideLength) :
    if sideLength == 1 :
        return 1
    ...
```

要处理一般情况，假设你知道较小彩色三角形的面积。那么你可以轻松地将较大三角形的面积计算为

```
area = smallerArea + sideLength
```

![](img/750b92790cdabe8df976962ba8bc905d_579_1.png)

使用与本节中描述的相同的方法，你可以计算玛雅金字塔的体积。

如何获取较小的面积？调用triangleArea函数！

```
smallerSideLength = sideLength - 1
smallerArea = triangleArea(smallerSideLength)
```

现在我们可以完成triangleArea函数了：

```
def triangleArea(sideLength) :
   if sideLength == 1 :
      return 1
   smallerSideLength = sideLength - 1
   smallerArea = triangleArea(smallerSideLength)
   area = smallerArea + sideLength
   return area
```

> 递归计算通过使用具有更简单输入的同一问题的解来解决问题。

下面是计算边长为4的三角形面积时发生情况的示例。

- triangleArea函数执行时，参数变量sideLength设置为4。
- 它将smallerSideLength设置为3，并用参数smallerSideLength调用triangleArea。
- 该函数调用有自己的参数和局部变量集。其sideLength参数变量为3，并将其smallerSideLength变量设置为2。
- triangleArea函数再次被调用，现在参数为2。
- 在该函数调用中，sideLength为2，smallerSideLength为1。
- triangleArea函数以参数1被调用。
- 该函数调用返回1。
- 返回值存储在smallerArea中，函数返回smallerArea + sideLength = 1 + 2 = 3。
- 在这一级别，smallerArea设置为3，函数返回smallerArea + sideLength = 3 + 3 = 6。
- 函数将smallerArea设置为6，并返回smallerArea + sideLength = 6 + 4 = 10。

如你所见，函数多次调用自身，参数越来越简单，直到达到一个非常简单的情况。然后递归函数调用一个接一个地返回。

虽然理解这种递归调用模式是件好事，但大多数人在设计或理解递归解决方案时，并不觉得思考调用模式很有帮助。相反，再看一遍triangleArea函数。第一部分非常容易理解。如果边长为1，那么面积当然是1。下一部分同样合理。计算较小三角形的面积。不要担心它如何工作——将函数视为黑盒，并简单地假设你会得到正确答案。那么较大三角形的面积显然是较小面积与边长之和。

当一个函数不断调用自身时，你可能会想知道如何确定调用最终会结束。需要满足两个条件：

- 每次递归调用都必须以某种方式简化计算。
- 必须有特殊情况（有时称为基例）来直接处理最简单的计算。

> 要使递归终止，必须为最简单的值提供特殊情况。

triangleArea函数使用越来越小的边长值再次调用自身。最终边长必须达到1，并且有针对边长为1的三角形计算面积的特殊情况。因此，triangleArea函数总是会成功。

实际上，你必须小心。当你计算边长为-1的三角形面积时会发生什么？它会计算边长为-2的三角形面积，进而计算边长为-3的三角形面积，以此类推。为了避免这种情况，你应该向triangleArea函数添加一个条件：

```
if sideLength <= 0 :
   return 0
```

计算三角形数并不真正需要递归。三角形的面积等于求和

1 + 2 + 3 + ... + sideLength

当然，我们可以编写一个简单的循环：

```
area = 0.0
for i in range(1, sideLength + 1) :
   area = area + i
```

许多简单的递归可以计算为循环。然而，更复杂递归（例如示例11.1和第11.5节中的递归）的循环等价形式可能非常难以理解。

实际上，在这种情况下，你甚至不需要循环来计算答案。前n个整数的和可以计算为

1 + 2 + ... + n = n * (n + 1) / 2

因此，面积可以简单地计算为

```
area = sideLength * (sideLength + 1) / 2
```

因此，解决这个问题既不需要递归也不需要循环。递归解决方案旨在作为后续章节的“热身”。

### ch11/trianglenumbers.py

```
##
# This program computes a triangle number using recursion.
#
def main() :
   area = triangleArea(10)
   print("Area:", area)
   print("Expected: 55")
## Computes the area of a triangle with a given side length.
# @param sideLength the side length of the triangle base
# @return the area
def triangleArea(sideLength) :
   if sideLength <= 0 :
      return 0
   if sideLength == 1 :
      return 1
   smallerSideLength = sideLength - 1
   smallerArea = triangleArea(smallerSideLength)
   area = smallerArea + sideLength
   return area
# Start the program.
main()
```

### 程序运行

| Area: 55 |
| Expected: 55 |

![](img/750b92790cdabe8df976962ba8bc905d_582_0.png)

- 1. 为什么`triangleArea`函数最终版本中的语句`if sideLength == 1 : return 1`是不必要的？

- 2. 你将如何修改程序以递归计算正方形的面积？

- 3. 在某些文化中，包含数字8的数字是幸运数字。下面试图测试一个数字是否为幸运数字的函数有什么问题？
```
def isLucky(number) :
    lastDigit = number % 10
    if lastDigit == 8
        return True
    else :
        return isLucky(number // 10) # Test the number without the last digit.
```

- 4. 为了计算2的幂，你可以取下一个更低的幂并将其加倍。例如，如果你想计算$2^{11}$并且你知道$2^{10} = 1024$，那么$2^{11} = 2 \times 1024 = 2048$。编写一个基于此观察的递归函数`pow2(n)`。

- 5. 考虑以下递归函数：
```
def mystery(n) :
    if n < 0 :
        return 0
    else :
        smaller = n - 1
        return mystery(smaller) + n * n
```
`mystery(4)`是多少？

### 实践练习

现在你可以尝试本章末尾的这些练习：P11.1、P11.2、P11.10。

### 常见错误11.1

#### 无限递归

![](img/750b92790cdabe8df976962ba8bc905d_582_1.png)

常见的编程错误是无限递归：一个函数一遍又一遍地调用自身，没有尽头。计算机需要为每个调用分配一些内存用于簿记。经过一定数量的调用后，为此目的可用的所有内存都被耗尽。你的程序会关闭并报告“栈溢出”。

无限递归要么是因为参数没有变得更简单，要么是因为缺少特殊的终止情况。例如，假设`triangleArea`函数被允许计算边长为0的三角形的面积。如果没有特殊测试，该函数将构建边长为-1、-2、-3等的三角形。

