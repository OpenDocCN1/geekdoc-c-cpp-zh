

## 第10章

第507, 508页：Jason Hosking/Getty Images, Inc.

第508, 456页：（车辆）© Richard Stouffer/iStockphoto；（摩托车）© Ed Hidden/iStockphoto；（汽车）© YinYang/iStockphoto；（卡车）© Robert Pernell/iStockphoto；（轿车）Media Bakery；（SUV）Cezary Wojtkowski/Age Fotostock America。

第509页：© paul kline/iStockphoto。

第514页：Media Bakery。

第521页：© Andrew Howe/iStockphoto。

第526, 547页：© Alphotoke/iStockphoto。

第535页：© Sean Locke/iStockphoto。

第538, 548页：John Reid 提供。

第551页：© peepo/iStockphoto。

## 第11章

第555, 556页（顶部）：© Nicolae Popovici/iStockphoto。

第565, 587页：© David Mantel/iStockphoto。

第560, 587页：© Nikada/iStockphoto。

第565, 587页：© gerenne/iStockphoto。

第567, 588页：© pagadesign/iStockphoto。

第572, 588页：© Jeanine Groenwald/iStockphoto。

第574页：Science Photo Library/Photo Researchers, Inc.

第576, 588页：© Lancia Klein/iStockphoto。

## 第12章

第597, 598页（顶部）：© Volkan Ersoy/iStockphoto。

第598, 626页：© Zone Creative/iStockphoto。

第606, 626页：© Kirby Hamilton/iStockphoto。

第607, 627页：© Rich Legg/iStockphoto。

第612页：© Christopher Futcher/iStockphoto。

第613页：Toptham/The Image Works。

第618–621, 627, 633页（灯泡）：© Kraska/iStockphoto。

### 输入和输出

```python
name = input("Your name: ")
age = int(input("Your age: "))
weight = float(input("Your weight: "))
print("You're are: age, "years old.")
print("Your age: ", end="")   # No newline after output

print("%-20s Age:%3d %8.2f kg" % (name, age, weight))
```

### 处理文件

```python
infile = open("input.txt", "r")
for line in infile :
    line = line.rstrip()
    words = line.split()
    fields = line.split(":")
infile.close()

outfile = open("output.txt", "w")
outfile.write("Hello\n")
outfile.write("%10.2f\n" % value)
outfile.close()
```

### 集合和字典

```python
cast = { "Luigi", "Gumbys", "Spiny" }
audience = set()
if "Luigi" in cast :    # An empty set
    cast.remove("Luigi")

contacts = { "Fred": 7235591, "Mary": 3841212 }
oldContacts = {}    # An empty dictionary
contacts["John"] = 4578102
if "Fred" in contacts :
    contacts.pop("Fred")

for key in contacts :
    print(key, contacts[key])
```

### 类定义

```python
class BankAccount :
    def __init__(self, initialBalance) :
        self._balance = initialBalance
    def withdraw(amount) :
        self._balance = self._balance - amount
    def getBalance() :
        return self._balance

checking = BankAccount(1000)
checking.withdraw(400)
print(checking.getBalance())
```

### 图形

```python
from graphics import GraphicsWindow

win = GraphicsWindow(400, 200)
c = win.canvas()

c.setOutline("red")
c.setFill([255, 0, 100])
c.setColor("gray")

c.drawLine(x1, y1, x2, y2)
c.drawRect(x, y, width, height)
c.drawOval(x, y, width, height)
c.drawText(x, y, text)

win.wait()
```

### 继承

```python
class CheckingAccount(BankAccount) :
    def __init__(self, initialBalance) :
        super().__init__(initialBalance)
        self._transactions = 0
    def deposit(amount) :
        super().deposit(amount)
        self._transactions = self._transactions + 1
```

## 霍斯特曼 + 尼卡斯 = 用 Python 学习编程的全新方式！

这本由 Cay Horstmann 和 Rance Necaise 撰写的激动人心的新教材，介绍了使用 Python 进行编程，侧重于基础知识以及所有优秀程序员都需要的问题解决技能。适合计算机科学、工程、科学或文科专业的学生作为第一门编程课程，无需任何编程经验。

### 主要特点

- 可视化方法激励读者并便于导航。大量插图和照片使概念令人难忘。语法框对代码示例进行注释，以呈现关键点的可视摘要。
- 指导和示例帮助学生取得成功。逐步的“操作方法”框指导学生实现核心概念。示例将这些步骤应用于新问题。“提示”和“常见错误”框指导学生遵循良好实践。
- 熟能生巧。大量练习工具培养学生的信心和技能。每个部分中的自检测试理解，并指导学生进行可以练习所学内容的练习。
- 教授计算机科学原理，而不仅仅是 Python。本书的核心在涉及类和继承之前，先培养学生在控制流、循环、函数、列表、文件 I/O、集合和字典方面的技能。
- 侧重于问题解决。问题解决部分提供在开始编码之前规划和评估解决方案的技术。这些包括使用伪代码进行算法设计、手动跟踪代码段、分镜脚本等。

CAY S. HORSTMANN 是圣何塞州立大学计算机科学系计算机科学教授。他是一位经验丰富的专业程序员，曾担任互联网初创公司的副总裁兼首席技术官，并为主要公司、大学和组织担任顾问。Horstmann 是许多成功的专业和学术书籍的作者，包括 Big Java、Big Java: Late Objects、Big C++ 和 C++ for Everyone —— 以上均由 Wiley 出版。

RANCE D. NECAISE 是威廉与玛丽学院计算机科学系的教员。他在计算机科学学科的广泛范围内拥有超过 22 年的教学经验。Necaise 也是由 Wiley 出版的《使用 Python 的数据结构和算法》的作者，并撰写了大量专业教学在线教程和参考资料。

