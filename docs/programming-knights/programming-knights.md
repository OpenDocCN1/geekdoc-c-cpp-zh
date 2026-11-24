# 编程骑士






![](img/bbbd8c71a6bd5bba7787e429c04163d6_0_0.png)




我愿将此书献给我认识的两位最坚强、最无私的女性：我的母亲布拉塔蒂·古哈（她教会了我阅读），以及我的十一年级英语老师罗莎莉·格温（她教会了我写好文章）。

## 前言

C 语言导论（COP 3223）是加州中央大学（UCF）计算机科学专业要求的第一门课程，也是许多其他技术相关专业（从工程专业到数学专业）的课程要求。每年有近 1500 名学生注册，对于某些学生来说，这是他们唯一修读的编程课程，因此提供一门用户友好、资源尽可能丰富的课程至关重要。

过去，课程只选用了一本教材，但没有一本教材能完美符合 UCF 历史上教授这门课程的需求。在过去几年中，我决定开发一本定制教材，以适应 UCF 课程的需求。本书第二版于 2011 春季学期出版，在很大程度上实现了这一目标。然而，该版本仍缺少我期望的一些功能。特别是，该版本中未包含任何练习题。

自 2011 春季学期以来，我与其他教授入门编程课程的机构的同事进行了交流。我收到的反馈压倒性地指向 Python 是一种更优的学习语言。基于此反馈，我教授了课程的一个实验班，前五周使用 Python，最后 10 周使用 C。该班学生认为，这种课程安排比完全用 C 或完全用 Python 教学更可取。收到此反馈后，我决定修改课程的定制教材，加入五周的 Python 材料，并在每章末尾增加练习题。

此版教材可用于完全用 C 语言教授 COP 3223（跳过 Python 章节），或先教授五周 Python，再教授十周 C。如果采用后一种设计，教师可以更快地讲解 C 语言中的一些早期章节，因为这些章节中的关键思想已在四个 Python 章节中讲授。在这种情况下，进度由各教师自行决定，取决于班级如何处理语言之间的过渡。我 2012 春季学期的数据表明，使用这种新模式时，学生对 C 语言内容的掌握程度仅略低（考试成绩约低 2%）。这种新模式的一大好处是，学生能更好地理解编程语言之间哪些特征通常是共同的，哪些特征通常是不同的。A



第二个或许更重要的是，学生能够看到两种截然不同的编程语言模型，这将为他们未来接触新编程语言时提供更坚实的知识基础。

我要感谢 Joshua Uehlin、Julie McBurney 以及 Pearson 的所有其他人员，他们在过去几年中与我合作，将我的笔记整理成一本为我们大学出版的完整书籍。此外，我还要感谢艺术家 Don Reynolds 允许我使用他校园中标志性的“Charging Knight”图片，以及我的兄弟 Avik Guha，他使用校园拍摄的照片设计了封面。

Arup Guha

# Python 编程入门

## 1.1 编译型语言与解释型语言

计算机只能理解 0 和 1，即其本机机器语言。你计算机上的所有可执行程序都是这些 0 和 1 的集合，用于告诉计算机确切要执行什么。然而，人类在用 0 和 1 进行交流方面做得相当糟糕。如果我们必须始终以这种方式向计算机编写指令，事情将会非常、非常缓慢，而且会有不少不高兴的计算机程序员，言下之意。幸运的是，有两种常见的解决方案，这样程序员就不必用 0 和 1 向计算机编写指令了：

- 1) 编译型语言
- 2) 解释型语言

在编译型语言中，程序员使用人类可读的编程语言编写程序。然后，一个名为编译器的程序将此程序翻译成计算机能理解的一组称为可执行文件的 0 和 1。计算机运行的正是这个可执行文件。如果有人想更改程序的运行方式，他们必须先更改程序，然后重新编译它（重新翻译它）以创建计算机能理解的更新后的可执行文件。

在解释型语言中，而不是一次性完成所有翻译，编译器将用人类可读语言编写的一些代码（可能是一两行）翻译成中间形式，然后这种形式被“解释”为机器能理解并立即执行的 0 和 1。因此，翻译和执行是同时进行的。

Python 是一种解释型编程语言。学生常用来编写 Python 程序的一个标准环境是 IDLE (Integrated Distributed Learning Environment)。该环境为学生提供了两种独立的方式来编写和运行 Python 程序。由于该语言是解释型的，存在一个选项，允许学生编写单行 Python 代码并立即查看结果。或者，学生可以打开一个单独的窗口，先将所有命令放入该窗口中，然后解释他们的程序。第一种方法让学生能够实时看到其语句的结果。第二种方法遵循更传统的模式，即先编写整个程序，然后再编译并查看结果。就学习目的而言，第一种技术非常有用。然而，归根结底，学生必须使用第二种方法来开发他们的程序。

当您首次打开 IDLE（版本 3.2.2）时，将看到以下窗口：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_16_0.png)

## 1.2 输出 - Print 语句

### Print 语句 - 基本形式

提示符 (>>>) 等待用户输入一行要解释的 Python 代码。显示结果的最简单代码行是一条 Print 语句。尝试以下示例：

```
>>> print("Hello World!")
```

当您按下 Enter 键时，将从 IDLE 编辑器中得到以下输出：

```
Hello World!
```

现在，考虑输入以下内容：

```
>>> print(Hello World)
```

不幸的是，IDLE 会响应以下错误消息：

```
SyntaxError: invalid syntax
```

编程语言有非常严格的语法规则。而在英语中，即使语法规则使用不当，大多数人仍能理解消息的大意；但在编程语言中，即使是最微小的规则被打破，解释器也绝对不能通过修复错误来补偿。相反，解释器会给出一条错误消息，提醒程序员注意错误。在这种情况下，消息本身并不十分有用，因为它完全不具体。在其他情况下，错误消息更具体。在这里，很明显，起作用的语句和不起作用的语句之间的唯一区别在于，后者缺少一对双引号。这就是上面犯下的语法错误。

现在，我们可以正式介绍 Python 中 Print 语句的正确语法：

```
print(<string expression>)
```

首先，我们使用关键字 "print"，后跟一对圆括号 ()。在这些圆括号内，我们必须提供一个有效的字符串表达式。

我们将学习的第一种字符串表达式类型是字符串字面量。在常规英语中，"literal" 一词的意思是“符合、涉及或是单词或词组的主要或严格含义；非比喻或隐喻的”。在编程中，"literal" 简单地意味着“常量”。字面量表达式是指值不可更改的表达式。在 Python 和许多其他编程语言中，字符串字面量由匹配的双引号指定。双引号内的所有内容都被视为字符串（即字符序列），完全按其输入方式处理，只有少数例外。因此，Python 中 print('Hello World!') 的含义就是简单地打印出双引号内出现的内容。

在继续之前，尝试打印出几条您自己编写的消息。

### Print 语句 - 转义序列

在尝试使用 Print 语句后，您可能会发现一些局限性。

例如，尝试使用单个 Print 语句打印一条将在多行上显示的消息，如下所示：

```
Python
is
fun!
```

一个想法可能是在 Print 语句中间输入“Python”后，实际按下 Enter 键。不幸的是，这样做会产生以下错误：

```
SyntaxError: EOL while scanning string literal
```

EOL 代表“end of line”（行末）。该错误的含义是，解释器正在等待读取字符串字面量的结束（由第二个双引号表示），在此之前行末就到来了，因为所有 Python 语句都必须放在一行上。当解释器遇到行末（也意味着语句结束）时，它意识到字符串字面量尚未完成。

为了“修复”此问题，我们需要一种方式来向解释器表示我们希望换行，而无需实际输入 Enter 键。Python 与许多其他语言一样，提供了转义序列来处理此类问题。转义序列是指不应按字面意思解释的字符的代码。例如，换行字符的转义序列是 \n。当在字符串字面量中依次遇到这两个字符时，解释器知道不要打印出反斜杠后跟一个 n。相反，它知道这两个字符合在一起是换行字符的代码。

因此，要使用单个 Print 语句在屏幕上打印出

```
Python
is
fun!
```

，我们可以执行以下操作：

```
print("Python\nis\nfun!")
```

以下是常用转义序列的列表：

| 字符 | 转义序列 |
|---|---|
| 制表符 | \\t |
| 双引号 | \\" |
| 单引号 | \\' |
| 反斜杠 | \\\\ |

其余内容可在 Python 的在线文档中找到。

因此，打印以下内容的一种方法是

```
Sam says, "Goodbye!"
```

，具体做法如下：

```
print("Sam says, \"Goodbye!\"")
```

### 在 Python 中表示字符串字面量的第二种方式

Python 与其他语言的一个不同之处在于，它提供了两种指定字符串字面量的方式。特别是，除了使用双引号来开始和结束字符串字面量外，还可以使用单引号。两者皆可。因此，上面的消息可以更轻松地打印出来，如下所示：

```
print('Sam says, "Goodbye!"')
```

从语句开始，Python 解释器就知道程序员使用单引号来表示字符串字面量的开始和结束，因此可以将其遇到的双引号视为双引号，而不是字符串的结束。

### Print 之间的自动换行

通常，当我们运行 IDLE 时，被迫立即看到单行代码的结果。然而，大多数真实的计算机程序涉及预先规划一系列指令，然后查看所有这些指令运行的结果，而无需在程序运行时逐个输入每条新指令。




这将对我们很有用，这样我们就可以看到连续运行两个print语句的效果。

为了做到这一点，当你在IDLE的主窗口中时，只需点击“File”菜单并选择第一个选项“New Window”。选择后，将弹出一个新的空白窗口。从此处在窗口中键入以下内容：

```
print("Hello ")
print("World!")
```

然后，在新窗口中转到“File”菜单并点击“Save As”选项。点击你想要保存此文件的目录，并在标记为“File Name”的框中输入名称。类似hello.py的名称即可。即使下方已显示文件类型，也请确保添加.py后缀。这将确保IDLE编辑器的高亮显示出现。保存文件后，你就可以运行/解释它了。转到“Run”菜单并选择“Run Module”。这样做后，你将看到以下输出：

```
Hello
World!
```

发生的情况是，默认情况下，python在每个print语句之间插入一个换行符。虽然这通常是可取的，但会有程序员不希望自动换行的情况。要关闭此自动功能，请在print语句中添加以下内容：

```
print("Hello ", end = "")
print("World!")
```

当我们在字符串字面量后添加逗号时，我们是在告诉print语句我们还有更多信息要提供。具体来说，我们指定的是，我们不希望用默认的换行符结束print，而是希望用空字符串结束。请注意，我们可以在等号后的双引号内放入任何字符串，我们指定的内容将在该特定print语句的末尾打印。在此示例中，我们没有对第二个print做出相同的指定，因此换行符会在感叹号后打印。虽然基本打印还有其他一些细微差别，但这作为入门已经足够。其他打印规则将在需要时介绍。

### 字符串运算符 (+, *)

Python还为字符串提供了两个运算符：字符串连接（+）和重复字符串连接（*）。两个字符串的连接只是将一个字符串放在另一个字符串旁边的结果。例如，字符串"apple"和"pie"的连接是"apple pie"。同一字符串的重复连接只是将同一字符串重复指定次数。例如，在python中，将"ahh"乘以4得到"ahhahahhahh"。

请注意，这些运算符也适用于数字，但对数字的定义不同。在编程语言中，当同一项目有两种不同定义时，这种做法被称为“重载”。因此，在python（以及其他一些编程语言）中，+号被重载为具有两种不同的含义。（英语中也很常见。例如，动词“to sign”既可以表示写自己的签名，也可以表示用手语交流一个想法。）计算机通过查看被“相加”的两个项目来确定使用哪种含义。如果两个项目都是字符串，python执行字符串连接。如果两个都是数字，python执行加法。如果一个项目是字符串而另一个是数字，python会报错。

或者，对于重复字符串连接，被相乘的两个项目中必须恰好一个是字符串，另一个必须是非负整数。如果两个项目都是数字，则发生常规乘法；如果两个项目都是字符串，则会发生错误。以下示例说明了这些规则：

```
print("Happy " + "Birthday!")
print(3 + 4)
print("3" + "4")
print(3*3+"4")
print("3"*4)
print(3*"4")
print("3"*4)
print("7 will not talk in class.\n"*3)
```

如果我们将此段保存在.py文件中并运行它，输出如下：

```
Happy Birthday!
7
3 + 4
34
12
444
3333
I will not talk in class.
I will not talk in class.
I will not talk in class.
```

以下每条语句都会导致错误：

```
print(3+"4")
print("3"+4)
print("me"*"you")
```

错误如下：

- TypeError: unsupported operand type(s) for +: 'int' and 'str'
- TypeError: Can't convert 'int' object to str implicitly
- TypeError: can't multiply sequence by non-int of type 'str'

在每种情况下，解释器都指出发生了类型错误。它期望第一条语句中是一个数字，第二条语句中是一个字符串，第三条语句中第二个项目是一个数字。

## 1.3 算术表达式 - 初探

### 标准运算符 (+, -, *, /)

所有计算机程序内置的主要运算之一是算术运算。这些运算用作完整语句的一部分，但理解算术表达式的一般规则很重要，以便我们可以确定python解释器如何计算每个表达式。我们可以通过将任何算术表达式输入到解释器中来轻松查看其值：

```
>>> 3+4
7
>>> 17-6
11
>>> 2 * 3*4
24
>>> (2 + 3)*4
20
>>> 3 + 11/4
5.75
```

请注意，我们永远不会在python程序中将这些表达式中的任何一个作为整行使用。上面的示例仅用于学习目的。我们很快就会学习如何将算术表达式纳入python程序中。

列出的四个运算符，加法（+）、减法（-）、乘法（*）和除法（/），工作方式与小学所教的完全相同。如上述示例所示，乘法和除法的优先级高于加法或减法，并且可以使用括号来规定运算顺序。

## 1.4 Python中的变量

### 变量的概念

计算机程序强大的部分原因在于它们可以使用同一组指令对不同的数字进行计算。实现此目的的方式是使用变量。与其计算5*5，不如如果我们能计算side*side，对于side的任何值，那么我们就有能力计算任何正方形的面积，而不是边长为5的正方形的面积。

Python使变量非常易于使用。任何时候你想要使用变量，都可以在代码中放入变量名。唯一的注意事项是，当你第一次创建变量时，它没有明确定义，因此你不能在需要值的上下文中使用该变量。

引入变量的最简单方式是通过赋值语句，如下所示：

```
>>> side = 5
```

创建的变量名为side，上述语句将side设置为值5。此时内存的情况如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_23_0.png)

如果我们在这条语句后面跟上

```
>>> area = side*side
```

此时我们内存中的情况如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_23_1.png)

让我们分析一下这里发生了什么。任何等号左侧有变量、右侧有表达式的语句都称为赋值语句。赋值语句的目标是将变量赋予一个值。它通过以下两步过程工作：

- 1) 使用变量的当前值，计算右侧表达式的当前值。
- 2) 将左侧变量的值更改为等于此值。

因此，在上述语句中，执行时side等于5。因此，side*side的值为25。然后，area的框被替换为值25。

### 打印变量的值

当然，当我们在IDLE中运行这两条语句时，我们看不到任何证据表明变量是这两个值。为了做到这一点，我们需要学习如何在python中打印变量的值。最简单的方法如下：

```
>>> print(area)
25
>>> print(side)
5
```

请注意，执行这些打印时，我们不包括双引号。如果我们做了以下操作：

```
>>> print("area")
area
>>> print("side")
side
```

这些词会被打印出来，而不是相应变量的值。这里我们看到的是之前学到的规则，即双引号之间的任何内容都会原样打印，转义序列除外，不会改变。相反，必须使用一种新结构（不带双引号）来打印变量的值。

另一个自然出现的问题是，“如果我们想在同一个print中打印变量的值和一些文本，该怎么办？”Python允许我们通过用逗号分隔每个要打印的项目来做到这一点，如下所示：

```
>>> print("The area of a square with side ",side,"is",area)
The area of a square with side 5 is 25
```

如果你仔细检查上面的文本，你会发现，在print中指定的每个项目之间（共有4个项目），python自然地在输出中插入了一个空格，尽管我们没有显式放置一个。这是python的默认设置，在许多情况下非常可取。如果我们想在上述语句中将句号紧跟在25后面，该怎么办？如果在area后面放一个逗号并放置字符串"."，我们会发现5和句号之间会插入一个空格：

```
>>> print("The area of a square with side ",side,"is",area,".")
The area of a square with side 5 is 25 .
```

为了避免这种情况，我们可以指定print项目之间的分隔符，如下所示：

```
>>> print("The area of a square with side ",side," is ",area,".",sep="")
The area of a square with side 5 is 25.
```

请注意，当我们将分隔符从单个空格更改为无空格时，我们随后必须在单词"side"后面以及单词"is"前后手动添加空格。

请注意，使用不同的分隔符是典型的，但任何分隔符都可以使用，如下例所示：

```
>>> print(side,side,side,area,sep=" )->( ")
5 )->( 5 )->( 5 )->( 25
```


### 递增语句

考虑在上一节的前两个语句之后，跟上这个有些令人困惑的语句：

```
>>> side = side + 1
```

在数学中，变量不可能等于它自身加一。但在编程中，这个语句并不是一个悖论。遵循规则，我们看到在当前求值时，side 等于 5。由此可知，赋值语句右边等于 5 + 1，即 6。下一步是将左边的变量（恰好是 side）改为这个值 6。对应的图片如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_25_0.png)

为了证明确实发生了这种情况，执行以下语句：

```
>>> print("area =", area, "side =", side)
area = 25 side = 6
```

这里的一个关键观察是，area 仍然是 25。在 side 改变后，它并没有神奇地变成 36（side 的新值）。Python 只执行给定的命令。因此，如果我们想重新计算边长为 6 的正方形的面积，我们也必须重新计算面积。

在我们改变 side 之后，如果再次运行以下代码行：

```
>>> area = side*side
>>> print(area)
36
```

我们看到，现在 area 已经变成了 36，因为我们专门重新计算了 side*side，并将这个新值存回变量 area 中。

### 为变量命名的规则

显然，变量不能随意命名。相反，Python 有规则规定哪些名称是有效的变量名，哪些不是。特别是，变量名中允许的字符只有字母、数字和下划线("_")字符。此外，变量名不能以数字开头。（这条规则是为了避免与数字混淆。）

一般而言，虽然不是必须的，但被认为是良好的编程风格，即给变量命名时，名称应与变量所服务的功能相关联。在前面的示例中，side 和 area 分别表示存储在这些变量中的信息类型。如果变量分别命名为 a 和 b，那么其他阅读代码的人将更难弄清楚代码在做什么。许多初学者程序员，由于懒惰或其他原因，会养成创建与变量功能无关的短变量名的习惯。对于小程序，这些程序员不会遇到太多困难，但在大型程序中，如果变量的功能不一目了然，要追踪错误就非常困难。

### 两个程序示例

使用上面的一组语句，我们可以在单独的窗口中键入以下内容并将其保存为 Python 程序，从而创建一个独立程序：

```
# Arup Guha
# 6/1/2012
# Python Program to calculate the area of a square.

side = 5
area = side*side
print("The area of a square with side",side,"is",area)
```

执行此程序会产生以下输出：

边长为 5 的正方形的面积是 25

## 注释

大段代码对其他人来说难以阅读。为了帮助他人，程序员通常在代码中放置一些注释。注释是程序中被解释器忽略，但任何阅读代码的人都可以看到的一部分。它为读者提供一些基本信息。每个不同程序的顶部都包含一个标题注释。它标识文件的作者、文件创建/编辑日期以及程序的目的。在 Python 中表示注释，只需使用井号（#）。行中井号后面的所有文本都被解释器视为注释。虽然上面没有显示，但注释可以从行中间开始。

```
area = side*side # Setting the area.
```

但是，在大多数情况下，习惯是单独一行进行注释，如下所示：

```
# Setting the area.
area = side*side
```

现在让我们看看第二个程序，它计算含税商品的总成本：

```
# Arup Guha
# 6/1/2012
# Python Program to calculate the cost of an item with tax.
item_price = 10.99
tax_rate = 6.5
total_price = item_price*(1+tax_rate/100)
print("Your total cost is $", total_price, sep="")
```

运行此语句的输出如下：

您的总费用是 $11.70435.

目前，我们不必担心将结果输出到两位小数。我们稍后会讲到这一点。

除了单行注释，Python 还允许多行注释。要开始多行注释，请连续使用三个单引号。从这一点开始，直到再次出现连续三个单引号为止，所有内容都将被解释为注释。以下是上面的标题注释，使用多行注释重写：

```
'''
Arup Guha
6/1/2012
Python Program to calculate the cost of an item with tax.
'''
```

## 1.5 Python 中的算术表达式

在上一节的两个示例中，我们在赋值语句（等号）的右侧使用了算术表达式。Python 有一套关于如何求值这些表达式的规则，以避免歧义。到目前为止，我们只是说明乘法和除法的优先级高于加法和减法，这与小学数学中经常教授的一样。此外，括号具有最高优先级，可以用来“强制”操作的求值顺序，如先前显示的这一行代码所示：

```
total_price = item_price*(1+tax_rate/100)
```

在这个表达式中，我们先对括号内的内容求值，然后再进行乘法。在对括号内的内容求值时，我们先执行除法，因为它的优先级高于加法。因此，例如，如果 tax_rate 是 6.5，那么我们先计算 6.5/100 得到 .065，然后将其加到 1 上得到 1.065。然后，item_price 的当前值乘以 1.065，并将其赋值给 total_price。

Python 还提供了三个可供我们使用的运算符：
- **，用于幂运算。
- //，用于整除
- %，用于取模

以下各部分将详细描述每个运算符的工作原理以及它们各自的运算顺序。

## 幂运算 (**)

许多学生最初学习将插入符号 (^) 与幂运算联系起来，因为该键通常与学生在小学使用的大多数计算器上的幂运算相关联。然而，在大多数编程语言中，插入符号要么未定义，要么意味着与幂运算非常不同的东西。

有些编程语言根本不通过运算符定义幂运算，但 Python 定义了。该运算符定义为适用于实数。以下是其用法的几个示例：

```
>>> 2 ** 3
8
>>> 3 ** 5
243
>>> 4 ** 10
1048576
>>> 25 ** -.5
0.2
>>> 2 ** -3
0.125
>>> 9999 ** 0
1
>>> -5 ** -3
-0.008
>>> -5 ** 3
-125
>>> 1.6743 ** 2.3233
3.311564089370817
```

如果幂运算的两个操作数都是整数且结果是整数，则结果将表示为整数。如果两个操作数都是整数但结果不是整数，则结果将表示为带小数的实数。如上述示例所示，如果指数 b 为负，则 a**b 定义为 1/a**b。（从技术上讲，此规则适用于所有指数，而不仅仅是负指数。）

## 整除 (//)

- Python 提供了第二个除法运算符 //，它执行整除。特别是，整除运算的结果始终是整数。特别是，a/b 定义为 b 能整除 a 的最大整数倍。以下是使用整除求值表达式的几个示例：

```
>>> 25 // 4
6
>>> 13 // 6
2
```

```
>>> 100 // 4
25
>>> 99 // 100
0
>>> -17 // 18
-1
>>> -1 // 10000000
-1
>>> -99999999 // 99999999
-1
>>> -25 // 4
-7
>>> -13 // 6
-3
>>> -12 // 6
-2
>>> -11 // 6
-2
>>> 0 // 5
0
```

值得注意的是，Python 处理此操作的方式与许多其他编程语言不同，也与大多数人对整除的直观概念不同。特别是，当大多数人看到 -13/6 时，他们倾向于认为这非常接近 -2，因此答案应该是 -2。但是，如果我们查看 Python 中整除的技术定义，我们会发现 -2 大于 -13/6（约为 -2.166667），而小于或等于该值的最大整数实际上是 -3。

顺便说一句，Python 中整除的定义不要求参与除法的两个数必须是整数。因此，整除运算可以应用于非整数。考虑以下示例：

```
>>> 6.4 // 3.1
2.0
>>> 3.4 // 3.5
0.0
>>> 9.9 // .03
330.0
>>> -45.3 // -11.2
4.0
>>> 45.3 // -11.2
-5.0
```

Python 的这一特性使用得相对较少，因此在此不再赘述细节。





## 取模运算符（%）

对于从未编程过的人来说，取模运算符（由百分号（%）表示）可能并不熟悉。在数学中，取模通常仅定义于整数。然而在 Python 中，取模运算符既定义于整数，也定义于实数。如果两个操作数都是整数，那么结果将是整数，否则，它将是实数。

直观地讲，取模运算符计算除法中的余数，而整数除法计算商。另一种思考取模的方式是，它只是计算两个数相除后的剩余部分。这种直观定义在处理 Python 中的正数时是正确的。然而，负数则是另一回事。

a % b 的正式定义如下：
a % b 的值为 a - (a // b)*b。
a // b 表示 b 能整除 a 的完整次数。因此，我们要找出 b 进入 a 的总次数，并从 a 中减去那么多个 b 的倍数，剩下的就是“余数”。

以下是一些使用仅非负数字的取模常规示例：

```
>>> 17 % 3
2
>>> 37 % 4
1
>>> 17 % 9
8
>>> 0 % 17
0
>>> 98 % 7
0
>>> 199 % 200
199
```

在这些示例中，我们看到，如果第一个值小于第二个值，那么运算结果就是第一个值本身，因为第二个值在其中出现 0 次。在其余示例中，我们看到，如果简单地减去适当数量的第二个数的倍数，就能得到答案。

然而，对于负整数，必须直接套用正式定义，而不是试图依靠直觉。请考虑以下示例：

```
>>> 25 % -6
-5
>>> -25 % -6
-1
>>> -25 % 6
5
>>> -48 % 8
0
>>> -48 % -6
0
>>> -47 % 6
1
>>> -47 % 8
1
>>> -47 % -8
-7
```

解释前两个结果的关键在于，两个整数除法 25/-6 和 -25/-6 的答案不同。第一个结果为 -5，而第二个结果为 4。因此，对于第一个，我们计算 -6 * -5 = 30，并需要减去 5 才能得到 25。对于第二个，我们计算 -6 * 4 = -24，并需要减去 1 才能得到 -25。

试着看看你能否正确应用所给定义，来解释上面显示的其他每个答案。

在 Python 中，取模运算符也定义于实数，使用与所示相同的定义。以下是其用法的几个示例：

```
>>> 6.4 % 3.1
0.20000000000000018
>>> 3.4 % 3.5
3.4
>>> 9.9 % .03
7.216449660063518e-16
>>> -45.3 % -11.2
-0.5
>>> 45.3 % -11.2
-10.7
```

如果我们查看第一个和第三个示例，会发现 Python 给出的答案与我们预期略有不同。我们期望第一个结果精确为 0.2，第三个结果为 0。不幸的是，许多实数在计算机中并不能被完美存储。（这在所有计算机语言中都成立。）因此，在涉及实数的计算中，偶尔会出现一些微小的舍入误差。在这种情况下，数字最右端的 1 和 8 代表舍入误差。在第三种情况下，其最后部分 e-16 只是表示将先前显示的数字乘以 10^-16，因此打印的整个部分代表舍入误差，这仍然非常小，因为它小于 10^-15。只要我们在计算中不需要极端精度，就可以接受典型计算机上实数计算产生的微小误差。计算越复杂，可能级联的误差就越大。但是，为了我们的目的，我们将简单地假设我们的实数答案“足够接近”我们的目的。（有多种高级技术可帮助程序员应对实数计算中的舍入误差。）

## 1.6 在 Python 中读取用户输入

### 输入语句

Python 使从用户读取输入变得非常简单。特别是，Python 确保总是有一个提示（一个 print）供用户输入一些信息。请考虑以下输入的示例：

```
>>> name = input("What is your name?\n")
What is your name?
Simone
>>> print("Please to meet you ", name, ",", sep="")
Please meet you Simone.
```

这样一来，print 不会总是打印出相同的名字，而是会打印出用户输入的任何名字。关键在于，input 语句读取了用户输入的任何内容，然后赋值语句（带有等号）将此值赋给变量 name。之后，我们可以随意使用 name，因为知道它存储了用户输入的值。

我们之前计算含税商品价格和正方形面积的程序受到限制，因为它们总是计算相同的价格和面积。如果我们允许用户输入适当的值，使我们的程序能够计算他们感兴趣的信息（而不是每次都相同的值），那么我们的程序将强大得多。

在查看对这些程序进行必要修改以接受用户输入之前，关于 input 函数还需要说明一点。它始终将从用户读取的内容作为字符串返回。这意味着，如果用户输入一个数字，例如 79，input 语句将其作为 "79" 返回，而不是数字。（这是一个字符串，字面上是字符 "7" 后跟字符 "9"，而不是数字 79。）因此，我们需要一种方法将字符串 "79" 转换为数字 79。实现此目的的方式是通过一个将其输入更改为不同类型的函数。要将字符串转换为整数，请使用 int 函数：

```
>>> age = int(input("How old are you, "+name+"\n"))
How old are you, Simone
22
>>> print("Your name is ",name,". You are ",age," years old.", sep="")
Your name is Simone. You are 22 years old.
```

在此示例中，我们必须在第一行使用 int 函数，将 input 函数返回的字符串转换为整数。然后，这被赋给变量 age。因此，age 存储的是整数，而不是字符串。

在提示 Simone 时，你会注意到使用了加号（表示字符串连接），而不是逗号，而逗号是我们最初学习 print 语句时使用的。原因在于，虽然 print 语句接受由逗号分隔的多个项目（这些称为参数），但 input 语句只接受一个字符串。因此，我们被迫使用字符串连接来创建一个单一字符串。由于变量 name 是字符串，我们能够将其与消息的其余部分连接。以下是如果我们尝试将用逗号分隔的多个项目传递给 input 函数时会得到的错误消息：

```
>>> age = int(input("How old are you, ",name,"?\n"))
Traceback (most recent call last):
  File "<pyshell#13>", line 1, in <module>
age = int(input("How old are you, ",name,"?\n"))
TypeError: input expected at most 1 arguments, got 3
```

IDLE 输出的最后一行告诉我们发生了什么。input 函数期望 1 个参数，即一条信息，但我们给了它三条信息，因为逗号是分隔传递给函数的信息（参数）的符号。

在随后的 print 中，我们可以给 print 函数传递由逗号分隔的多条信息，并且我们看到 age 确实已被存储为 22。

## 1.7 使用 Input() 语句的程序示例

### 制作更通用的程序

在我们所有的示例中，我们只能编写进行非常特定计算的程序。例如，我们只找到了一个特定正方形的面积，或一个特定含税商品的价格。这并不十分有帮助，因为我们购买的并非所有商品价格都相同。

如果同一个程序可以回答任何价格问题或任何正方形面积问题，那将很好。用户输入正是帮助我们的地方。与其被迫将变量设置为特定值，不如简单地要求用户输入一个值，然后将该变量设置为该值，从而允许用户决定发生的具体计算。以下是允许用户输入的正方形面积计算程序：

```
# Arup Guha
# 6/22/2012
# Python Program to calculate the area of a square - using user input.

side = int(input("Please enter the side of your square.\n"))
area = side*side
print("The area of a square with side",side,"is",area)
```





在将我们的物品价格程序修改为包含用户输入时，我们发现正在读取的信息类型与整数不同。它是一个实数，在 Python 中称为“浮点数”（float）。为了将字符串转换为浮点数，必须使用 float 函数。因此，我们修改后的程序如下：

```python
# Arup Guha
# 6/22/12
# Python Program to cost of an item with tax.
# Edited to take in user input. Uses Orange County's sales tax rate.
TAX_RATE = 6.5

item_price = float(input("Please enter the price of your item.\n"))
total_price = item_price*(1+TAX_RATE/100)
print("Your total cost is $",total_price,",",sep="")
```

虽然 Python 不支持常量，但在其他语言中，全大写字母的标识符表示在整个程序中不变的值，例如上面的税率。

## 温度转换示例

虽然美国人使用华氏度来测量温度，但许多人使用摄氏度。在这个程序中，我们将要求用户输入摄氏温度，我们的程序将把该温度转换为华氏度。转换公式如下：

F = 1.8C + 32

这是程序：

```python
# Arup Guha
# 6/22/12
# Program to convert Celsius to Fahrenheit

temp_cel = float(input("Please enter the temperature in Celsius.\n"))
temp_fahr = 1.8*temp_cel + 32
print(temp_cel, "degrees Celsius = ", temp_fahr, "degrees Fahrenheit.")
```

以下是程序运行示例：

```
>>>
Please enter the temperature in Celsius.
37
37.0 degrees Celsius = 98.60000000000001 degrees Fahrenheit.
>>>
```

## 燃油效率示例

考虑以下问题：

你正在进行一次公路旅行。当你加满油箱（你知道你的油箱有多少加仑）时，你注意到里程表的读数。行驶过程中，你会看到剩余油量和里程表的读数。基于所有这些信息，我们想计算在再次停车加油之前还能行驶多少英里。在现实生活中，我们希望包含误差余量，在燃油耗尽前几英里就停下来。但为了简单起见，在这个程序中，我们将简单地计算预计何时耗尽燃油，假设我们以恒定的燃油效率行驶。

这个问题比前面的问题稍微复杂一些。与其直接在 IDLE 窗口中输入代码，不如坐下来思考问题，草拟我们想要使用的变量以及如何解决问题。

阅读问题描述后，我们发现必须从用户那里读取以下变量：

- 1) 初始里程表读数（英里）
- 2) 油箱容量（加仑）
- 3) 中间点的里程表读数（英里）
- 4) 中间点剩余油量（加仑）

变量 3 与变量 1 的差值表示行驶的距离，而变量 2 与变量 4 的差值表示所述期间使用的汽油量。前者除以后者将得到每加仑英里数（miles/gallon）的燃油效率。由于我们知道还剩下多少加仑汽油，我们可以将其乘以燃油效率，以查看还能行驶多远。

让我们来看看程序：

```python
# Arup Guha
# 6/22/2012
# Calculates the number of miles before having to refuel.

# Get all the user input.
start_odometer = int(input("What is the initial odometer reading?\n"))
gas_tank = float(input("How many gallons of gas does your tank hold?\n"))
mid_odometer = int(input("What was your second odometer reading?\n"))
gas_left = float(input("How many gallons were left then?\n"))

# Calculate miles driven, and gas used.
miles_driven = mid_odometer - start_odometer
gas_used = gas_tank - gas_left

# Calculate fuel efficiency and distance left to travel.
mpg = miles_driven/gas_used
distance_left = gas_left*mpg

print("You can go",distance_left,"miles before needing to refuel.")
```

## Koolaid™ 示例

你在夏天经营一个 Koolaid 摊位，并希望能够计算需要卖出多少杯 Koolaid 才能达到当天的利润目标。摊位本身及其他使用物品有固定的每日租金。此外，你还需要购买材料（Koolaid 粉、糖）。你知道每杯 Koolaid 的材料成本。最后，你有一个期望的利润目标。这个程序的目标是计算达到利润目标所需的最少 Koolaid 杯数。（注意：此答案必须是整数。）

再次，在编写程序之前先做一些规划。首先，让我们确定必须从用户那里获取的信息：

- 1) 每日租金（美元）
- 2) 每杯材料成本（美分）
- 3) 每杯向顾客收取的价格（美分）
- 4) 利润目标（美元）

首先，我们可以通过用变量 3 减去变量 2 来计算每杯 Koolaid 的利润。然后，我们可以将利润目标加上每日租金转换为美分，因为这是我们的真实收入目标。（由于涉及的信息类型，这将比乘以 100 稍微困难一些。）最后，我们可以使用整数除法来除这两个数。注意：我们发现这种除法有时会给出错误的答案。考虑这样一种情况：我们需要赚取 300 美分，每杯利润为 40 美分。整数除法给出 300/40 = 7，但如果只卖出 7 杯，我们只能赚到 280 美分，而不是 300 美分。特别是，我们发现这种除法总是少一杯，除非两个值能整除，例如 280 和 40。因此，我们希望 281 到 320 之间的每个利润值除以 40 都向上取整为 8，而 250 除以 40 保持为 7。我们可以简单地通过在除法中加上 39 的偏移量来实现这一点。（注意：39 代表每杯 Koolaid 利润减 1。）

以下是完整程序：

```python
# Arup Guha
# 6/22/2012
# Koolaid Example

# Get the user input.
rent = int(input("How many dollars is the rent for your stand?\n"))
cost = int(input("How many cents do the materials cost, per glass?\n"))
price = int(input("How many cents do you charge per glass?\n"))
goal = int(input("What is your profit goal, in dollars?\n"))

# Calculate the profit per cup, in cents.
profit_per_cup = price - cost

# The total revenue we need to hit.
target = 100*(goal + rent)

# Calculate the final result, taking care of the off by one case.
num_cups = (target + profit_per_cup - 1) // profit_per_cup

# Print the final result.
print("You must sell at least",num_cups,"glasses to reach your goal.")
```

这个例子表明，在进行正确计算时必须小心，并且整数除法等工具以及一些创造性思维在解决问题时可能很有帮助。（注意：可以使用 if 语句来使这个问题更容易。这将在第 2 章中介绍。）

## 1.8 数学类

几个常与数学相关的值和函数在编写计算机程序时很有用。在 Python 中，这些包含在 math 库中。在 Python 和几乎所有其他编程语言中，拥有许多包含帮助程序员的函数的额外库是很常见的。在 Python 中，要使用库，必须在 Python 文件开头做一个 import 语句。要导入 math 库，我们只需添加以下行：

```python
import math
```

在我们的 Python 文件开头。

让我们来看看 Python math 库中可用的一些函数和常量：

注意：完整列表位于 http://docs.python.org/library/math.html。

| 函数 | 描述 |
|------|------|
| math.pi | 圆周长与直径之比的近似值。 |
| math.e | 自然对数底数的近似值。 |
| math.ceil(x) | 返回大于或等于 x 的最小整数，作为浮点数。 |
| math.fabs(x) | 返回 x 的绝对值。 |
| math.factorial(x) | 返回 x 的阶乘，即 1 * 2 * 3 * ... * x。 |
| math.floor(x) | 返回小于或等于 x 的最大整数，作为浮点数。 |
| math.exp(x) | 返回 e^x。 |
| math.log(x) | 返回 ln x。 |
| math.log(x, base) | 返回 x 以给定底数的对数。 |
| math.sqrt(x) | 返回 x 的平方根。 |
| math.cos(x) | 返回 x 弧度的余弦值。 |
| math.sin(x) | 返回 x 弧度的正弦值。 |
| math.tan(x) | 返回 x 弧度的正切值。 |

如上述列表所示，要调用这些函数，我们必须在每个函数名称前键入 "math."。也就是说，我们必须指定函数来自哪个库，以免与同名的其他函数混淆。

让我们看看几个调用 math 库的 Python 程序示例。

## 圆面积和周长示例

所有几何学生都学过的一个标准公式是圆的面积（A = πr²）。在这个程序中，我们将要求用户输入圆的半径，并打印出相应的面积和周长（C = 2πr）。我们将在计算中使用 math 库的 pi 值。

```python
# Arup Guha
# 6/23/2012
# Calculates the area and circumference of a circle, given its
# radius.

import math

radius = int(input("What is the radius of your circle?\n"))

area = math.pi*(radius**2)
circumference = 2*math.pi*radius
```



```
print("The area of your circle is ",area,".",sep="")
print("The circumference of your circle is ",circumference,".",sep="")
```

以下是该程序运行的一个示例：

```
>>>
What is the radius of your circle?
5
The area of your circle is 78.53981633974483.
The circumference of your circle is 31.41592653589793.
>>>
```

## 重访 Koolaid 示例

在 Koalaid 程序中，我们面临的最棘手问题之一，就是正确计算为实现利润目标需要卖出多少杯。我们通过以下代码行避免了“差一错误”：

```
num_cups = (target + profit_per_cup - 1) // profit_per_cup
```

仔细想一想，我们真正想做的是对变量 target 和 profit_per_cup 进行普通除法，但只想对该值取上限！也就是说，如果我们需要卖出 7.25 杯才能达到目标，我们实际上不能卖出 .25 杯，而必须卖出整杯，总共 8 杯！现在，利用 math 库的知识，我们可以将这行代码改写得更易于理解，如下所示：

```
num_cups = int(math.ceil(target/profit_per_cup))
```

最后，请注意 math 库中的 ceil 函数以浮点数形式返回结果。由于我们想打印出一个整数，可以直接对 ceil 函数返回的结果调用 int 函数。

## 可能的餐食数量

许多餐馆都夸口提供大量、大量的餐食选择。通常，这仅仅意味着对于“套餐”，可以从整批商品中选择一定数量的项目。（例如，你可能被允许从 15 种可能的配菜中选择 3 种不同的配菜。）从数学上讲，从 n 个项目中选择 k 个项目（不重复）的方法数为 (n choose k)，读作“n 选 k”。（另外，一些书籍使用符号 ,Cn, 来表示组合。）计算组合的公式如下：(n choose k) = n! / (k!(n-k)!)。

对于我们的程序，假设套餐包括从总数中选择若干道前菜，以及从总数中选择若干道主菜。我们将要求用户输入以下四个值：

- 1) 前菜的总可能数量
- 2) 套餐允许选择的前菜数量
- 3) 主菜的总可能数量
- 4) 套餐允许选择的主菜数量

我们可以使用阶乘函数来计算所需的两个组合。计算出两个组合后，只需将它们相乘即可得到最终答案，因为对于每一种可能的前菜选择，都可以与每一种可能的主菜选择相匹配。（你可以用一个二维网格来可视化这一点，行标记为所有前菜，列标记为所有主菜。网格中的每个方格对应一种独特的餐食，显然列出的餐食数量等于网格行数与列数的乘积。）

在本示例中，我们将对程序进行最后一次修改。在大多数编程语言中，代码是从 main 函数开始执行的。虽然 Python 不要求这样做，但养成定义 main 函数的习惯仍是很好的做法。这有助于过渡到其他语言，而且当你编写的 Python 程序超过几行时，从组织角度来看，拥有一个 main 函数会更有优势。要将其融入你的程序，只需在程序指令之前写入以下行：

```
def main():
```

Python 要求缩进一致，因此 main 内部的每条语句都必须缩进。标准缩进为 4 个空格或一个制表符。在 main 中编写完代码后，你必须调用 main 函数，因为你之前所做的只是定义它。但是，定义函数并不意味着它会被使用。只有在被调用时才会被使用。以下是调用 main 函数的方法：

```
main()
```

将所有这些整合在一起，我们有以下程序：

```
# Arup Guha
# 6/26/2012
# Calculates the number of possible combo meals.
import math

# Most languages define a function main, which starts execution.
def main():
# Get the user information.
numapps = int(input("How many total appetizers are there?\n"))
yourapps = int(input("How many of those do you get to choose?\n"))
numentrees = int(input("How many total entrees are there?\n"))
yourentrees = int(input("How many of those do you get to choose?\n"))

# Calculate the combinations of appetizers and entrees.
appcombos = (math.factorial(numapps)/math.factorial(yourapps)
             /math.factorial(numapps-yourapps))
entreecombos = (math.factorial(numentrees)/math.factorial
                (yourentrees)
                /math.factorial(numentrees-yourentrees))

# Output the final answer.
print("You can order", int(appcombos*entreecombos), "different meals.")

# Call main
main()
```

你会注意到的程序中的另一个新特性是，一行代码跨越两行。这同时出现在 appcombos 和 entreecombos 的赋值语句中。为了让 Python 识别整个表达式实际上属于同一行，使用了一组额外的括号。虽然还有其他方法可以表示多行属于同一行代码，但这是首选方法。另外两种方法是：如果表达式中已有逗号，则在逗号处拆分行；或者在每行物理行末尾添加一个单独的反斜杠作为独立标记。后者的示例如下：

```
appcombos = math.factorial(numapps)/math.factorial(yourapps) \
             /math.factorial(numapps-yourapps)
```

## 1.9 练习程序

每章都将包含一组 10 个练习程序，以帮助学生巩固本章的概念。这些问题描述不会像入门编程课程的典型评分作业那样具体。相反，这些问题的目的是为学生提供编写程序的简单想法，并让学生填补问题描述中的空白。此外，与其严格按照问题中的规格执行，不如应该对问题描述进行额外的更改和/或补充，以创建所需的程序。

- 1) 编写一个程序，提示用户输入圆的面积，计算该圆的半径并将其打印出来。

- 2) 编写一个程序，提示用户输入笛卡尔平面上两个 x 坐标不同的点，计算并输出这两点之间的斜率。你可以假设该斜率不为未定义。

- 3) 编写一个程序，询问用户的时薪、每周工作的小时数、夏季工作的周数，以及单个视频游戏的价格。输出如果将所有收入都用于购买视频游戏，他们总共可以购买的视频游戏数量，以及剩下的钱。（后者必须严格小于游戏的价格。）假设所有输入均为整数。

- 4) 编写一个程序，询问用户每加仑汽油的价格、汽车中当前的汽油加仑数、汽车每加仑行驶的英里数，以及公路旅行的英里数，并计算并打印出用户为完成公路旅行需要额外花费在汽油上的金额。（你可以假设用户需要购买一些汽油才能完成旅行。）

- 5) 编写一个程序来估算直圆柱体中果冻豆的总数。具体来说，用户必须输入圆柱体的半径和高度，以及果冻豆的半径（我们假设它是球体）。为简化起见，假设单个果冻豆占据的体积仅为它所能装入的立方体的体积。（因此，如果果冻豆的半径为 2 个单位，那么它在罐中占据的总体积为 8 立方单位。）你应该输出一个关于罐中有多少果冻豆的猜测。你的猜测不必是整数。（如果你想增强程序，可以输出最接近实际值的整数。）

- 6) 想象一条双向直线铁路，两列火车从相反方向相向而行。你需要计算这些火车并排行驶需要多长时间（以分钟为单位）。你还需要计算每列火车到那时行驶了多少英里。编写一个程序，读入距离（英里）、火车速度（英里/小时），并输出相遇时间（分钟）以及每列火车行驶的距离（英里）。

- 7) 编写一个程序来计算购买赛季足球门票的费用。询问用户想要的上层看台门票数量（每场 25 美元）和下层看台门票数量（每场 50 美元），接着是赛季的场次和销售税（以百分比输入）。输出所有门票的总费用，包括税费。

- 8) 编写一个程序来计算拇指驱动器可以存储多少张图片。要求用户输入拇指驱动器可以存储的千兆字节数，以及每张图片的长度和宽度（以像素为单位）。假设每个像素占用 3 字节的存储空间。（实际上并非如此，因为大多数图片都以压缩格式存储。）将你的答案作为整数输出。





- 9) 研究选举人票是如何计算的，查找最新的人口普查数据，并利用这些数据编写一个选举人票计算器。你的计算器应该提示用户输入其所在州的人口，并输出该州应获得的选举人票数量。由于实际过程与其背后的纯粹数学理论相比存在一些细微例外，因此你的程序偶尔会与实际分配相差 1 张选举人票。

- 10) 编写一个程序，提示用户输入二次方程 ax^2 + bx + c = 0 的系数 a、b 和 c，并计算该方程的两个实根。你可以假设用户输入的 a、b 和 c 的值会使方程有两个不同的实根，即用户输入的值将满足 b^2 > 4ac，且 a 不等于 0。

# If 语句、Random 类与定义函数入门

## 2.1 条件执行

### 基本概念

仅使用第 1 章中介绍的语句编写的程序有一个局限性：程序中的完全相同的语句每次解释程序时都会运行。问题在于，在现实生活中，当我们执行指令时，并不总是执行相同的步骤。考虑决定是否与朋友外出的情况。如果你的作业做完了，你就想和朋友出去。但，如果作业没做完，你就不会和朋友出去。同样，在编程中，允许条件执行是有意义的。也就是说，如果某个条件为真，则执行一组语句。

### 基本 if 语句

在 Python 中，最基本的 if 语句语法如下：

```
if <Boolean Expression>:
    stmt1
    stmt2
    ...
    stmtN
stmtA
```

布尔表达式是指始终求值为 true 或 false 的表达式。关于如何创建布尔表达式的详细内容将在稍后介绍。如果该表达式求值为 true，则按顺序执行语句 stmt1 到 stmtN，随后执行 stmtA。但是，如果该表达式求值为 false，则跳过所有这些语句，然后执行 stmtA。注意：if 语句完成后，不一定非要有像 stmtA 这样的语句。

解释器根据缩进确定哪些语句位于 if 子句内部。要使一条语句被视为位于 if 内部，它必须相对于 if 语句本身向右缩进。if 内部的所有后续语句必须缩进到同一级别。

### 销售税示例再探

购买大多数商品时，价格中会加上销售税。但是，对于某些商品（例如基本食品），不会加收销售税。在此示例中，我们将提示用户输入商品价格。然后我们将询问是否要评估销售税。如果是，我们将询问销售税百分比并计算最终价格。

```
# Arup Guha
# 6/26/2012
# Sales Tax Program Revisited - conditionally charges sales tax.

def main():
    # Get the user input.
    item_price = float(input("Please enter the price of your item:\n"))
    is_taxed = input("Is your item taxed(yes,no)?\n")

    # If the item is taxed, ask the sales tax percentage and add tax.
    if is_taxed == "yes":
        tax_rate = float(input("What is the sales tax percentage?\n"))
        item_price = item_price + item_price*tax_rate/100

    # Calculate the total price and round.
    print("Your total cost is $",item_price,".",sep="")

# Start the program.
main()
```

该程序展示了我们第一个布尔表达式示例。该程序中的布尔表达式是：

```
is_taxed == "yes"
```

这就是我们检查变量 is_taxed 是否等于字符串 "yes" 的方式。如果是，则此布尔表达式求值为 true。否则，求值为 false。

因此，如果用户输入 "yes"，则会提示他们输入销售税百分比。然后变量 item_price 将被重新赋值以包含销售税。如果用户输入的不是 "yes"，则跳过这两条语句。之后，将打印变量 item_price 的值。

让我们来看看分别运行此程序两次的情况：

```
>>>
Please enter the price of your item.
10.99
Is your item taxed(yes,no)?
no
Your total cost is $10.99.
```

第一行之后，内存中的图景如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_47_0.png)

第二行之后，内存中的图景是：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_47_1.png)

此时，我们来到 if 语句。我们将变量 is_taxed 的值与字符串字面量 "yes" 进行比较，发现它们不相等。请注意，当我们输入字符串时，不需要输入双引号，但在程序中表示字符串字面量（字符串值而非字符串变量）时，我们使用匹配的双引号或匹配的单引号来表示，如前面关于 print 语句的章节中所讨论的。

由于此 if 语句求值为 false，因此缩进的以下语句将被跳过。接下来运行的语句是：

```
print("Your total cost is $",item_price,".",sep="")
```

由于此时变量 item_price 的值为 10.99，因此这就是打印的总费用。

现在，考虑程序的以下执行情况：

```
>>>
Please enter the price of your item.
10.99
Is your item taxed(yes,no)?
yes
What is the sales tax percentage?
6.5
Your total cost is $11.70435.
```

此执行在前两行代码之后的内存图景为：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_47_2.png)

此时，当我们对 if 语句中的布尔表达式求值时，发现它为 true，因为变量 is_taxed 存储的字符串是 "yes"。然后我们继续执行以下语句：

```
tax_rate = float(input("What is the sales tax percentage?\n"))
```

执行此语句后，我们的内存图景如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_48_0.png)

然后我们在 if 中执行以下语句：

```
item_price = item_price + item_price*tax_rate/100
```

item_price 当前求值为 10.99，而 item_price*tax_rate/100 等于 .71435。将两者相加，我们对赋值语句右侧求值得到 11.70435，因此执行此语句后的内存图景为：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_48_1.png)

布尔表达式的基本构建块之一是关系运算符。以下是六个关系运算符及其含义：

| 关系运算符 | 含义 |
| --- | --- |
| == | 等于 |
| != | 不等于 |
| > | 大于 |
| >= | 大于或等于 |
| < | 小于 |
| <= | 小于或等于 |

因此，在此布尔表达式中，我们正在检查变量 is_taxed 的值是否为 "yes"。请注意，检查相等性使用两个等号而不是一个。这是因为一个等号已经有明确定义的含义：赋值运算符。为变量赋值会更改其值，而检查两个表达式之间的相等性不会改变所涉及任何变量的值。

### 将小数输出格式化为特定位数

在之前的示例中，当我们打印实数时，它们会打印出许多小数位。Python 使用类似于 C 语言的方法将实数格式化为固定的小数位数。语法很奇怪，它以不同的方式使用百分号（%），而我们通常用它来取模。将变量四舍五入到两位小数的表达式是：

```
"%.2f"%var
```

其中 var 是要四舍五入的变量。以下是将此语法应用于显示四舍五入后的商品价格的示例：

```
print("Your total cost is $", "%.2f"%item_price, ",",sep="")
```

如果要显示不同的小数位数，只需更改格式字符串中的 2。（注意：那组双引号中的 f 表示 float，而 .2 表示打印小数点后两位。）

## 2.2 带 else 子句的 if 语句

在之前的示例中，如果商品需要纳税，我们想要执行一个操作，但如果不需要，我们只是想跳过该操作。然而，在许多情况下，如果某个条件为真，我们想要执行一组语句，但如果为假，我们想要执行另一组语句。

![](img/bbbd8c71a6bd5bba7787e429c04163d6_49_0.png)





此类情况的基本语法如下：

```
if <Boolean Expression>:
    stmt1a
    stmt2a
    ...
    stmtna
else:
    stmt1b
    stmt2b
    ...
    stmtmb
stmtA
```

这里的基本控制流程是：首先求值布尔表达式。如果为真，则执行语句 stmt1a 到 stmtna，然后继续执行 stmtA。或者，如果布尔表达式为假，则跳过 stmt1a 到 stmtna，但执行语句 stmt1b 到 stmtmb，然后继续执行 stmtA。

让我们来看几个利用 if 语句这一组件的示例。

## 工作示例

设想一份工作时间灵活的工作，你每周必须工作一定小时数。在一周内，如果你超过了这个数目，假设你必须在未来几周将超出的小时数作为休假。或者，如果你没有超过这个数目，你就必须工作剩余的小时数。在这个程序中，我们会要求用户输入每周应工作的小时数以及到目前为止已经工作了多少小时。然后，我们的程序会打印相应的输出，要求用户要么多工作几小时，要么休假。

```
# Arup Guha
# 7/2/2012
# Example of a Basic if-else statement - determines if you need to
# work more or if you need to take vacation time.

def main():
    work_week = int(input("How many hours are you supposed to work?\n"))
    this_week = int(input("How many hours have you worked this week?\n"))

    # You've worked enough!
    if this_week > work_week:
        print("You must take", this_week-work_week,"hours of vacation.")
    # Need to put in some more hours!!!
    else:
        print("You must still work",work_week-this_week,"hours this week.")

main()
```

现在，如果布尔表达式为真，我们会打印出休假小时数。或者，我们会打印出剩余的工作小时数。顺便说一句，如果你工作了恰好正确的小时数会发生什么？

## 二次方程示例

代数 I 中教授的一个常见公式是求根公式。然而，有时这个公式会导致“不可能”的根，我们后来得知这些是“复数”。在这个程序中，根据用户提供的二次方程系数，如果根是实数，我们将打印出来。如果不是，我们将打印一条错误消息。

求根公式如下：\(x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}\)。只要平方根符号下的值非负，该方程就有两个实根。这引出了以下程序：

```
# Arup Guha
# 7/2/2012
# Quadratic Equation Solver

def main():
    # Get user input.
    a = float(input("Please enter a from your quadratic equation.\n"))
    b = float(input("Please enter b from your quadratic equation.\n"))
    c = float(input("Please enter c from your quadratic equation.\n"))

    # Calculate the discriminant.
    disc = b**2 - 4*a*c

    # Deal with real roots.
    if disc >= 0:
        x1 = (-b + disc**.5)/(2*a)
        x2 = (-b - disc**.5)/(2*a)

        print("Your roots are ",x1," and ",x2,".", sep="")

    # Error message for complex roots.
    else:
        print("Sorry, your roots are complex.")

main()
```

如果 b^2-4ac 等于 0，会打印什么？

## elif 子句

在工作周示例中，如果用户工作了恰好正确的小时数，
我们的程序会打印以下消息：

你本周还必须工作 0 小时。

虽然这在技术上是准确的，但这条消息的语气有点误导。它
如果在这个特殊的相等情况下，我们能有一个第三个“选项”来打印，那将很好。

幸运的是，Python 为我们提供了检查 3 个甚至更多不同选项的功能，
并且最多选择其中一个。这是通过 if 语句的 elif 分支实现的。
elif 是“else if”的缩写。带有一个此类分支的 if 语句的一般语法如下：

```
if <Boolean Expression 1>:
    stmt1a
    ...
    stmt1n
elif <Boolean Expression 2>:
    stmt1b
    ...
    stmt1m
else:
    stmt1c
    ...
    stmt1p
stmtX
```

工作原理如下：我们首先检查第一个布尔表达式。如果为真，则执行 stmt1a 到 stmt1n，然后跳转到 stmtX。或者，如果为假，我们接着检查第二个布尔表达式。如果为真，则执行 stmt1b 到 stmt1m，然后跳转到 stmtX。最后，如果第二个布尔表达式也为假，我们进入 else 子句，执行语句 stmt1c 到 stmt1p，然后继续执行 stmtX。

因此，我们可以按如下方式修改工作程序中的 if 语句：

```
# You've worked enough!
if this_week > work_week:
    print("You must take",this_week-work_week,"hours of vacation.")
# Correct hours worked
elif this_week == work_week:
    print("Perfect, you're done for work for the week!")
# Need to put in some more hours!!
else:
    print("You must still work",work_week-this_week,"hours this week.")
```

## 成绩示例

说明带有多个子句的 if 语句的一个非常常见的示例是一个程序，它根据学生在课程中获得的百分比打印出应得的等级。在这个示例中，我们将使用典型的 A (90-100)、B (80-89)、C(70-79)、D(60-69) 和 F (0-59) 划分。

```
def main():
    perc = int(input("What is your percentage in class?\n"))
    if perc >= 90:
        print("You got an A!")
    elif perc >= 80:
        print("You got a B!")
    elif perc >= 70:
        print("You got a C.")
    elif perc >= 60:
        print("You got a D.")
    else:
        print("Sorry, you got a F.")
main()
```

请注意，由于检查的顺序，我们只需要为每个等级检查一个条件。所有 90 分或以上的成绩都会被第一个子句“捕获”，因此如果第二个子句（elif perc >= 80）被求值，我们知道 perc 必须小于 90。因此，如果这个布尔表达式为真，则意味着 perc 大于或等于 80 且小于 90。继续这一逻辑，前四个子句都正确地映射到其对应的等级范围。else 子句执行的唯一方式是 perc 小于 60。

要注意这里的顺序很重要，请考虑以下 if 语句会发生什么：

```
if perc >= 70:
    print("You got an C.")
elif perc >= 90:
    print("You got a A!")
elif perc >= 80:
    print("You got a B!")
elif perc >= 60:
    print("You got a D.")
else:
    print("Sorry, you got a F.")
```

如果 perc 在此之前等于 95，这段代码会打印什么？或者 83？这段代码段会打印出“A”或“B”吗？

## 布尔变量的使用

除了检查算术表达式之间简单关系的真值外，我们还可以使用仅等于 True 或 False 的变量来控制 if 语句。设想一种情况：如果学生的 GPA 至少为 3.5 或 SAT 分数至少为 1800（满分 2400），则有资格获得奖学金。解决问题的一种方法如下：

```
def main():
    eligible = False
    gpa = float(input("What is your GPA?\n"))
    sat = int(input("What is your SAT score?\n"))
    if gpa >= 3.5:
        eligible = True
    if sat >= 1800:
        eligible = True

    if eligible:
        print("You are eligible for the scholarship.")
    else:
        print("Sorry, you aren't eligible for the scholarship.")

main()
```

我们在这里的策略是将布尔变量 eligible 初始化为 False，表示用户目前没有资格获得奖学金。在 Python 中，我们使用首字母大写的单词 False 来表示假的字面量值。该值不是字符串，因此周围没有引号。同样，真字面量值使用首字母大写的单词 True 表示。

一旦读取用户输入，用户就有两种方式可以获得奖学金资格。我们使用单独的 if 语句检查这两种情况，并在两种情况下都将变量 eligible 更改为 True。如果这两条语句都不触发，则用户没有资格获得奖学金。请注意，这两个 if 语句可以写成一个 if-elif 语句，并且仍然可以正常工作。（如前所述，几乎总是有不止一种方法可以正确解决问题。）

## 复杂布尔表达式

有些人可能会看之前的示例并抱怨使用两个单独的 if 语句似乎效率低下。一个自然的后续问题是：我们能否在单个布尔表达式中检查多个条件？Python（以及大多数其他编程语言）允许这样做。具体来说，我们可以用两种方式来求值检查两个布尔条件的结果：

- 两个布尔表达式的“与”
- 两个布尔表达式的“或”

以下两个表（通常称为真值表）说明了“与”和“或”的含义，这自然对应于它们的英文含义：

| 操作数 #1 | 操作数 #2 | 结果 (或) |
| :--- | :--- | :--- |
| 假 | 假 | 假 |
| 假 | 真 | 真 |
| 真 | 假 | 真 |
| 真 | 真 | 真 |



换言之，由两个给定布尔表达式组合而成的“或”布尔表达式，只要其中至少一个表达式为真，结果就是真。请注意，两个都为真也是完全允许的。（在我们的奖学金示例中，如果 GPA 为 3.7 且 SAT 分数为 1900，我们仍然有资格。）

| 操作数 #1 | 操作数 #2 | 结果 (and) |
|---|---|---|
| 假 | 假 | 假 |
| 假 | 真 | 假 |
| 真 | 假 | 假 |
| 真 | 真 | 真 |

使用布尔运算符“或”，我们可以如下缩短程序：

```
def main():
    gpa = float(input("What is your GPA?\n"))
    sat = int(input("What is your SAT score?\n"))

    if gpa >= 3.5 or sat >= 1800:
        print("You are eligible for the scholarship.")
    else:
        print("Sorry, you aren't eligible for the scholarship.")

main()
```

## 使用 and 的示例

用来说明复杂布尔逻辑的经典问题之一是闰年问题。人人都知道所有闰年都能被 4 整除。然而，有些人可能不知道，并非所有能被 4 整除的年份都是闰年。具体来说，在能被 4 整除的年份中，能被 100 整除但不能被 400 整除的年份不是闰年。因此，1700 年、1800 年和 1900 年都不是闰年，但 2000 年是闰年，因为它能同时被 100 和 400 整除。

在以下程序中，我们要求用户输入一个年份，并打印出它是否是/是否曾是闰年。

```
def main():
    year = int(input("What year would you like to check?\n"))
    leapYear = True
    if year% 4 != 0:
        leapYear = False
    elif year% 100 == 0 and year% 400 != 0:
        leapYear = False
    if leapYear:
        print(year,"is a leap year.")
    else:
        print(year,"is not a leap year.")
main()
```

我们利用 and 运算符来检查能被 4 整除规则的例外情况。该程序采用的一般策略是：假设给定年份是闰年，如果该年份未通过某项测试，则将答案改为假。列出的两个条件都必须为真，该年份才会被标记为非闰年。

编程中的大量逻辑涉及使用 or 和 and 的各种组合来检查多个条件是否为真或假。本教程后续将展示更多利用这些运算符的示例。

## 短路

电子学中的短路通常不是好事。幸运的是，在编程中，这个术语指的是完全不同的事情，且不会产生灾难性后果。某些复杂的布尔表达式无需查看两个操作数即可求值。请考虑以下代码段：

```
dx = 0
dy = 5
```

```
if dx != 0 and dy/dx > 0:
    print("The slope is positive.")
```

在这种情况下，我们看到 dx 为零，因此我们的布尔表达式的第一部分为假。但我们也知道，为了使两个表达式的 and 为真，两者都必须为真。因此，无需检查第二个布尔表达式，我们就可以确定整个表达式将为假。Python 解释器足够智能来执行此逻辑！因此，它从不费心去评估 dy/dx > 0。这就是编程中的短路。任何时候，只要编译器能确定布尔表达式的确定值，它就永远不会检查其余部分。

这是一件好事，因为如果我们尝试用 5 除以 0，就会遇到除以零的错误。事实上，程序员在编写代码时会故意依赖短路来避免许多此类错误。（如果解释器不使用短路，if 语句将不得不拆分为两个分别检查两个条件的语句，仅在第一个条件为真时才检查第二个。）

短路适用于复杂语句的另一种情况如下：

```
dx = 3
dy = 5

if dx > 0 or dy > 0:
    print("Not in the third quadrant.")
```

在这里，在检查第一个布尔表达式为真之后，我们可以确定整个表达式为真，无需检查 dy 的值。（请注意，在这种情况下，即使检查了该表达式也不会发生任何不好的事情。）

## 特殊情况

与其他语言中的 if 语句相比，Python 不遗余力地帮助程序员避免使用 if 语句时出错。以下代码段完全按照程序员的意图工作：

```
age = int(input("How old are you?\n"))

if 15 < age < 25:
    print("You may drive, but not rent a car.")
```

程序员的意图是：如果变量 age 在 16 到 24 之间（包含 16 和 24），则 if 语句触发为真。在其他语言中，此表达式无法按预期工作。

许多程序员常犯的一个错误是错误地使用一个等号而不是两个。幸运的是，这会在 Python 中导致语法错误，程序员在程序运行前就会收到提示。请考虑以下代码段：

```
age = int(input("How old are you?\n"))

if age = 16:
    print("Whooo, time to drive!!")
```

在尝试解释此代码段时，Python 解释器会响应：
`SyntaxError: invalid syntax`
并将有问题的单个等号以红色高亮显示。此时，希望程序员能意识到自己的错误。

## 2.3 Random 类

如果涉及一些随机性，计算机程序（尤其是游戏）会更有趣。不幸的是，我们没有可靠的方法来生成真正的随机数。然而，包括 Python 在内的大多数编程语言都包含一个伪随机数生成器。这些生成器使用一组步骤来生成看起来是随机的数字。因此，如果你或我知道生成器使用的确切步骤，我们就可以复现生成器创建的每个数字。然而，对于普通观察者来说，生成的数字看起来是随机的。程序中的随机数允许我们玩带有一些不确定性的游戏（想想骰子），并允许我们模拟现实生活中带有一些不确定性的事件（想想股市）。Python 使使用随机数变得相当容易。为此，我们必须执行以下导入：

```
import random
```

在程序开头（最好在 main 中），我们必须如下为随机数生成器设置种子：

```
random.seed()
```

目前，此函数调用的细节并不重要。只需将其作为任何使用随机数的程序中 main 函数的前几行之一即可。

从这一点开始，如果你想在两个整数 a 和 b 之间（包含 a 和 b）选择一个随机数，只需进行以下函数调用：

```
random.randint(a, b)
```

由于此函数调用返回一个值（与大多数数学函数一样），我们必须将其作为更大代码行的一部分来调用，通常将其返回值存储在变量中。

以下程序将使用随机数生成器生成 1 到 100 之间的一个随机数，并允许两名玩家猜测该数字。获胜者将是最接近该数字且未猜太高的玩家。如果两名玩家都猜太高，或者两名玩家猜了相同的数字，结果将是平局。在所有其他情况下，将有一个唯一的获胜者。

虽然此示例只生成一个随机数，但如果需要，程序可以生成许多随机数。在这些情况下，我们仍然只为随机数生成器设置一次种子。

```
import random

def main():

    random.seed()

    secretNum = random.randint(1,100)

    # Get the user input.
    guess1 = int(input("Player 1, enter your guess(1-100).\n"))
    guess2 = int(input("Player 2, enter your guess(1-100).\n"))

    # Calculate how close both players are.
    diff1 = secretNum - guess1
    diff2 = secretNum - guess2

    print("The correct number was",secretNum)

    # Check all of the cases!
    if diff1 < 0 and diff2 < 0:
        print("Both players bust. The game is a tie.")
    elif diff2 < 0:
        print("Player 1 wins since Player 2 busted.")
    elif diff1 < 0:
        print("Player 2 wins since Player 1 busted.")
    elif diff1 < diff2:
        print("Player 1 is closer to the correct number and wins!")
    elif diff1 == diff2:
        print("Both players guessed the same number and tie.")
    else:
        print("Player 2 is closer to the correct number and wins!")

main()
```

在此程序中，我们生成 1 到 100 之间（包含 1 和 100）的一个随机数并将其存储在 secretNum 中。之后，我们使用 if 语句区分出几种不同的情况，以确定哪位玩家获胜。正如本例所示，一个在直觉上看似简单的问题，可能有一个相当复杂、详细的解决方案。虽然我们的大脑可以轻松地执行这个“猜价格”逻辑，但我们看到，当形式化时，有几个条件需要检查。

以下部分将包含一个在同一程序中使用多个随机数的示例。





## 2.4 编写我们自己的函数

### 用户自定义函数的动机

到目前为止，我们只调用过 Python 为我们提供的函数。我们使用过的函数示例有：print、input、int、float、sqrt、round 和 randint。Python 和几乎所有编程语言都允许用户定义自己的函数。

简单来说，函数是一个完成指定任务的小型程序。例如，sqrt 函数接受其输入值并返回其平方根。randint 函数接受一个下界和一个上界，并在指定范围内选择一个随机整数。ceil 函数找到大于或等于其输入值的最小整数并返回它。我们可以定义函数来完成任何我们想要执行的任务或进行任何我们想要的计算。一旦定义了函数，我们就可以反复使用它。

### 函数示例

考虑一个游戏，两人各掷一对普通骰子，如果某人的点数总和比另一人高，则该人获胜。（因此，如果两人掷出的点数相同，则第二人获胜。）在这个程序中，我们需要重复的任务是掷一对骰子。首先将完整的代码展示出来，然后给出其工作原理的解释：

```
import random

def main():
    random.seed()

    # Roll both pairs of dice.
    score1 = rollPairDice()
    score2 = rollPairDice()

    print("Player 1 rolled a",score1,"and player 2 rolled a",score2)

    # Print out the winner.
    if score1 > score2:
        print("Player 1, you win!")
    else:
        print("Player 2, you win!")

def rollPairDice():
    return random.randint(1,6) + random.randint(1,6)

main()
```

我们首先定义每个函数。当我们定义函数时，它们实际上不会被解释。相反，我们定义它们是为了在稍后调用它们时，解释器知道函数调用的含义。因此，在我们调用 main 之前，main 函数和 rollPairDice 函数都已定义。

在解释 main 时，我们会遇到对 rollPairDice 的调用。然后我们开始执行该函数的步骤。这个函数只有一条语句，而该语句本身包含几个函数调用。第一个 randint 调用将生成 1 到 6 之间的随机整数并返回它。第二个 randint 调用将做同样的事情。请注意，第二次调用可能会返回与第一次调用不同的数字。该函数将这两个值相加，然后返回这个和。return 语句是专门为函数设计的特殊语句。return 语句表示函数正在结束，并且正在将一个值返回给调用它的函数。

在这种情况下，rollPairDice 函数将一个值返回给 main。然后该值存储在变量 score1 中。我们重复此过程，第二次调用 rollPairDice 函数。完成后，它返回的值存储在 score2 中。请注意，每当函数返回一个值时，调用它的函数应该将该值存储在变量中或以某种方式使用它。

完成这些行后，程序将按我们预期的方式继续，比较两个变量并打印出相应的消息。

### 不同面数骰子的函数示例

虽然大多数骰子游戏都让用户掷一对 6 面骰子，但并非所有游戏都是这样。我们可以通过允许用户确定两个骰子各自的面数，使我们的函数更加通用。为了实现这一点，我们的函数需要一些信息。它需要知道每个骰子有多少个面。这些信息通过参数列表传递给函数。参数列表是函数完成其任务所需的信息列表。以下是我们修改后的函数定义：

```
def rollPairDice(numSides):
    return random.randint(1,numSides) + random.randint(1,numSides)
```

现在，要调用这个函数，我们必须在 rollPairDice 的括号中放入一个数字。现在，让我们看看完成与前一个程序完全相同任务的修改后的完整程序：

```
import random

def main():
    random.seed()

    # Roll both pairs of dice.
    score1 = rollPairDice(6)
    score2 = rollPairDice(6)

    print("Player 1 rolled a",score1,"and player 2 rolled a",score2)

    # Print out the winner.
    if score1 > score2:
        print("Player 1, you win!")
    else:
        print("Player 2, you win!")

def rollPairDice(numSides):
    return random.randint(1,numSides) + random.randint(1,numSides)

main()
```

### 扩展我们的程序

既然我们有了一个更通用的函数，就可以用它来编写一个程序，允许用户使用任意面数的一对骰子玩这个游戏：

```
import random

def main():
    random.seed()

    # Get the number of sides on each die.
    sides = int(input("How many sides are on each die?\n"))

    # Roll both pairs of dice.
    score1 = rollPairDice(sides)
    score2 = rollPairDice(sides)

    print("Player 1 rolled a",score1,"and player 2 rolled a",score2)

# Print out the winner.
if score1 > score2:
    print("Player 1, you win!")
else:
    print("Player 2, you win!")

# Returns the sum of rolling two dice labeled 1 to numSides.
def rollPairDice(numSides):
    return random.randint(1,numSides) + random.randint(1,numSides)

main()
```

在这个示例中，我们可以看到函数工作原理。在 main 中第二行代码之后，main 中的内存图如下，假设用户为骰子的面数输入 20：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_64_0.png)

现在，考虑当我们进行以下函数调用时会发生什么：

```
score1 = rollPairDice(sides)
```

在 rollPairDice 函数运行之前，第一项任务是将每个参数分配给适当的值。每个函数每次运行都有自己的内存。因此，该函数的图示如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_64_1.png)

基本上，发生的情况是 main 中 sides 的值（20）已被复制到函数 rollPairDice 中 numSides 的框中。从此，我们运行该函数，它本身调用 randint 函数，该函数将返回 1 到 20 之间（包含 1 和 20）的随机整数。该函数被调用第二次，返回的第二个随机整数被加到第一个上，然后这个和被返回给 main 并存储在 score1 中。

整个过程再次重复。就我们的目的而言，我们使用相同的参数（sides）第二次调用 rollPairDice 函数，但没有理由不能使用不同的参数调用它。

### void 函数示例

虽然许多函数返回值，但函数不需要返回值。有些函数可能只是执行指定任务，不需要向调用它的函数返回任何值。考虑以下函数，它打印给定字符串一定次数：

```
def printString(myStr, n):
    print(myStr, n, sep="", end="")
```

我们可以使用这个函数来打印一个简单的设计：

```
def main():
    printString('*', 2)
    printString('**', 1)
    printString('\n', 1)
    printString('*', 1)
    printString('*', 1)
    printString('\n', 3)
    printString('\n', 1)
    printString('*', 5)
    printString('*', 1)
    printString('\n', 1)
    printString('*', 1)
    printString('*', 1)
    printString('\n', 1)
    printString('*', 1)
    printString('*', 1)
    printString('\n', 1)
    printString('*', 5)
    printString('*', 1)
    printString('\n', 1)

main()
```

注意：很明显，对于这个特定示例，使用函数并没有减轻我们的任务。相反，这个示例被用来演示 void 函数（不返回任何内容的函数）的工作原理。特别是，直接在这些实例中调用 print 函数与通过我们定义的 printString 函数一样容易。需要注意的是，printString 函数非常灵活。我们可以给它任何我们想要的字符串，以及任何次数的重复。在第一次函数调用时，printString 函数中的内存图如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_65_0.png)


这将打印出两个空格字符。在以下函数调用中，printString 函数中的内存图如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_66_0.png)

这样一来，我们可以以多种方式使用 printString 函数来获得所需的输出结果：

- *
- ***
- *****
- *******
- ****
- **
- *

## 2.5 黑杰克示例

## 函数可重用性

编写函数的一个优点是，一旦函数被编写出来，如果以通用的方式编写，例如 rollPairDice 函数，它就可以被多次使用。在这种情况下使用函数有两个明显的好处。一个好处是，包含可重用函数的程序通常编写起来更简短。其次，更重要的是，如果我们编写一个函数并找出其中的所有错误，那么我们可以多次调用该函数，并相当有信心地认为，如果我们的程序有错误，错误就不在该函数中。如果没有函数，不同的错误可能会出现在每个本质上做相同事情的代码“副本”中。

## 黑杰克程序

在以下示例中，我们将根据目前掌握的 Python 知识，模拟一个经过一些修改的简单黑杰克游戏。在黑杰克中，每位玩家最初会发到两张牌。每张牌的点数范围是 2 到 11。数字牌的点数等于其面值，花牌值 10 点，A 可以是 1 点或 11 点。在这个版本中，我们将所有 A 都设为 11 点，以简化模拟。在标准黑杰克中，玩家可以随意要尽可能多的额外牌。游戏的目标是在不超过 21 点的前提下，尽可能接近 21 点。得分最高且不超过 21 点的玩家获胜。在赌场中，可以有多个获胜者——任何击败庄家的人都会在赌场获胜。但是，在我们的游戏版本中，将有两名玩家。如果两人都超过 21 点，或者两人得分相同且不超过 21 点，我们将宣布没有获胜者。否则，得分最高且不超过 21 点的玩家将是获胜者。由于我们还不知道如何多次重复执行一组语句，因此我们将允许每位玩家最多只能再拿一张牌（如果他们选择的话）。

我们将在实现中使用四个函数：

- 1) getCards(n) – 返回 n 张牌的点数总和，其中 n 为 1 或 2。
- 2) oneCard() – 返回一张随机选定牌的点数
- 3) wantCard(name, curscore) – 如果当前拥有 curscore 点数的 name 想要一张额外牌，则返回 True，否则返回 False。
- 4) printOutcome(name1, score1, name2, score2) – 打印 name1 和 name2 之间一场游戏的结果，他们分别得到了 score1 和 score2 点数。

要完整理解这个示例，最困难的部分是构思它的设计思路。前三个函数返回值，而最后一个函数不返回任何值。这四个函数各自接收不同的信息。要熟悉在程序中设计函数并将所有内容整合在一起，需要时间。此时，如果你觉得自己无法设计出如此复杂的程序，请不要担心。设计能够有效使用函数的程序需要时间，学生会逐渐掌握这一过程。本程序的目标是提供一个更复杂的示例，清晰地展示一些在较小示例中不明显的函数优势。（作为练习，尝试将此程序全部重写到 main 中，函数的优势将不言而喻！）下载示例并运行几次。虽然这里会给出解释，但请尝试弄清楚每个函数如何相互通信。有两条通信线路：函数用于完成其工作所接收的输入，以及返回值。函数以参数的形式接收输入。这是函数调用中括号内的项目名称。当函数完成时，它可能会向调用它的函数返回一个值。接收该值的函数随后有责任按其认为合适的方式使用这个值。

例如，getCards 函数接收一个整数。这个整数告诉它要给玩家多少张牌。然而，该函数的工作只是简单地返回这些牌的总点数。关于牌本身的具体信息实际上已经丢失。（如果你运行该程序，你会发现你永远不知道自己手里拿的是哪些具体的牌。）

oneCard 函数的任务更简单：它返回一张随机牌的点数。如你所料，一旦编写了这个函数，我们就可以通过根据需要调用一次或两次 oneCard 函数来轻松编写 getCards 函数。getCards 函数的性质足够通用，我们既可以用它来发初始牌，也可以用它来获取额外牌。让我们来看看这两个函数：

```python
# Pre-condition: n must be either 1 or 2.
def getCards(n):
    # We must have at least one card.
    total = oneCard()
    # Add a second card, if necessary.
    if n == 2:
        total = total + oneCard()
    return total
```

```python
# Returns a random blackjack card value, assuming
# all aces are worth 11 points.
def oneCard():
    card = random.randint(2, 14)
    # Numeric cards
    if card <= 10:
        return card
    # Face cards
    elif card <= 13:
        return 10
```

请注意，在 oneCard 函数中，我们通过一个 13 个值的范围内的随机数来模拟一张随机牌，以对应 13 种牌。然后，我们将每个数字分配给特定种类的牌。将 2 – 10 分配给相同的点数，11 – 13 分配给花牌，14 分配给 A 是最简单的。生成 1 到 13（包含两端）之间的随机数并将 A 分配给 1 也是同样有效的。事实上，任何每种牌被选中的概率为 1/13 的系统都是有效的。一旦我们做出选择，我们就计算相应的点数并返回它！

在 getCards 函数中，我们调用一次 oneCard 函数，然后使用 if 语句检查是否应该再次调用它。

让我们来看看完整的程序：

```python
# Arup Guha
# 8/13/2012
# Simplified Blackjack Example with Functions
import random

def main():
    name1 = input('Player #1, what is your name?\n')
    name2 = input('Player #2, what is your name?\n')
    score1 = getCards(2)
    score2 = getCards(2)
    if wantCard(name1, score1):
        score1 = score1 + getCards(1)
    if wantCard(name2, score2):
        score2 = score2 + getCards(1)
    printOutcome(name1, score1, name2, score2)

# Pre-condition: n must be either 1 or 2.
def getCards(n):
    # We must have at least one card.
    total = oneCard()
    # Add a second card, if necessary.
    if n == 2:
        total = total + oneCard()
    return total

# Returns a random blackjack card value, assuming
# all aces are worth 11 points.
def oneCard():
    card = random.randint(2, 14)
    # Numeric cards
    if card <= 10:
        return card
    # Face cards
    elif card <= 13:
        return 10
    # Ace!
    else:
        return 11

# Returns true iff name wants an extra card.
def wantCard(name, curscore):

    # Get the user's answer.
    print(name, ", your score is ", curscore, sep="")
    answer = input("Would you like another card(yes/no)?\n")

    # Return accordingly.
    if answer == "yes":
        return True
    else:
        return False

# Prints the outcome of a game between name1 and name2
# where they've scored score1 and score2, respectively.
def printOutcome(name1, score1, name2, score2):

    # Print final scores.
    print(name1, ", your score is ", score1, sep="")
    print(name2, ", your score is ", score2, sep="")

    # Lots of cases here. Go through each.
    if score1 > 21 and score2 > 21:
        print("Sorry, no one wins; both players busted.")
    elif score2 > 21:
        print(name1, "wins because", name2, "busted.")
    elif score1 > 21:
        print(name2, "wins because", name1, "busted.")
    elif score1 > score2:
        print(name1, "wins with a higher score than", name2)
    elif score2 > score1:
        print(name2, "wins with a higher score than", name1)
    else:
        print("Both", name1, "and", name2, "tie.")

# Call main!
main()
```




## 2.6 练习程序

- 1) 编写一个程序，实现华氏温度与摄氏温度之间的转换（支持双向转换）。程序应首先提示用户选择想要进行哪种转换。然后，程序应提示用户输入要转换的温度。最后，程序应输出转换后的适当温度。从摄氏度转换为华氏度的公式为：
F = 1.8°C + 32

- 2) Debbie 喜欢十位数字和个位数字相同的数。例如，Debbie 喜欢 133 和 812355，但不喜欢 137 或 4。编写一个程序，询问用户一个数字，然后打印 Debbie 是否喜欢该数字。

- 3) 编写一个程序，提示用户输入 2 条信息：（1）年龄，（2）持有的现金金额。根据这些输入，针对给定情况，程序应输出以下四种结果之一：

| 情况 | 输出 |
| :--- | :--- |
| A<21, M<100 | "距离你需要更多钱还有些时间。" |
| A<21, M>=100 | "你已经成功了！" |
| A>=21, M<100 | "你需要找份工作！" |
| A>=21, M>=100 | "你正走在正确的轨道上。" |

- 4) 奖学金根据学生的 SAT 分数和 GPA 发放。具体来说，根据这两项指标，使用以下公式计算综合得分：
(SAT score)/1000 + GPA

（注：公式指实数除法。）奖学金金额根据此综合得分确定，如下所示：

| 综合得分 (s) | 奖学金金额 |
|---|---|
| 4<s<5 | $1000 |
| 5<=s<6 | $2500 |
| s>=6 | $5000 |

编写一个程序，询问用户的 SAT 分数和 GPA，并打印他们获得的奖学金金额。

- 5) 编写一个双人猜数字游戏，两名玩家都猜一个 1 到 100 之间的数字。程序应随机生成“秘密数字”。获胜者确定规则如下：

如果两名玩家猜的数字相同，则第一名玩家获胜。

如果一名玩家的猜测比另一名玩家更接近，则该玩家获胜。

如果两名玩家的猜测偏差值相同，则猜出较小数字的玩家获胜。

例如，如果秘密数字是 71，两名玩家的猜测分别是 64 和 77，则猜 77 的玩家获胜，因为 | 77 - 71 | = 6 且 | 64 - 71 | = 7。或者，如果秘密数字是 45，两名玩家的猜测分别是 36 和 54，则猜 36 的玩家获胜，因为 | 45 - 36 | = 9，| 45 - 54 | = 9，且 36 小于 54。

- 6) “Computers R Us”的销售员根据销售业绩获得奖金。具体来说，他们每月前卖出的 10 台电脑每台奖金 $10，接下来的 10 台每台奖金 $20，之后每台电脑奖金 $40。例如，如果一名销售员卖出 15 台电脑，前 10 台赚 $100，接下来的 5 台赚 $100，总共 $200。或者，如果一名销售员卖出 22 台电脑，奖金为 $380。编写一个程序，询问用户卖出了多少台电脑，并打印当月的奖金。

- 7) 编写一个程序，计算用特定原材料可以制作多少壶柠檬水。要求用户输入制作一壶柠檬水所需的糖的茶匙数和柠檬的数量。接着，要求用户输入可用于制作柠檬水的糖的总茶匙数和柠檬总数。利用这些信息计算可以制作的完整柠檬水壶数，并打印制作这些柠檬水后剩余的原材料（糖的茶匙数和柠檬数量）。

- 8) 两家竞争公司为购买麦片盒提供不同的批量购买计划。前 100 盒按一个价格点计价，接下来的 1000 盒按第二个价格点计价，之后的所有盒子按第三个价格点计价。要求用户输入两家公司的三个价格点以及想要购买的盒子数量。程序应打印出应该选择哪家公司以及购买费用是多少。如果两家公司价格相同，可任选其一。请参考下表中两家公司的价格点：

| 公司 | 前 100 盒价格 | 接下来的 1000 盒价格 | 剩余部分价格 |
|---|---|---|---|
| 1 | $2.99 | $1.99 | $1.50 |
| 2 | $2.50 | $2.25 | $1.75 |

如果从公司 1 购买 2000 盒麦片，费用为 100*$2.99 + 1000*$1.99 + 900*$1.50 = $3639。如果从公司 2 购买相同数量的盒子，费用为 100*$2.50 + 1000*$2.25 + 900*$1.75 = $4075。因此，在这种情况下，应选择公司 1。

- 9) 在 C 行星上，闰年出现在每个能被 7 整除的年份，但能被 35 或 77 整除的年份除外。（因此，C 行星上 0 年之后的前十个闰年是：7、14、21、28、42、49、56、63、84 和 91。）编写一个程序，提示用户输入一个年份（正整数），并打印该年份是否为 C 行星上的闰年。

- 10) 编写一个程序，判断 Anna 和 Bob 是否在餐厅同时出现过。分别询问用户 Anna 和 Bob 到达和离开餐厅的时间。（用户应以午夜后的分钟数回答，并假设两人当天到达和离开。）判断 Anna 和 Bob 是否在餐厅同时出现过，如果是，重叠了多少分钟。例如，如果 Anna 在午夜后 720 分钟到达，午夜后 800 分钟离开，Bob 在午夜后 600 分钟到达，午夜后 740 分钟离开，则他们在餐厅一起待了 20 分钟。（注：如果 Bob 离开的时间与 Anna 到达的时间相同，则他们不在餐厅同时出现。）

# 重复

![](img/bbbd8c71a6bd5bba7787e429c04163d6_74_0.png)

## 3.1 while 循环

### 动机

使用当前的工具集，多次重复一个简单的语句很乏味。我们目前能轻松重复的唯一内容是多次打印完全相同的消息。例如，

```
print("* I love programming in Python!\n"*10)
```

将产生以下输出：

```
I love programming in Python!
I love programming in Python!
I love programming in Python!
I love programming in Python!
I love programming in Python!
I love programming in Python!
I love programming in Python!
I love programming in Python!
I love programming in Python!
I love programming in Python!
```

想象一下，如果我们想为这个列表编号，以便打印：

- 1. 我喜欢用 Python 编程！
- 2. 我喜欢用 Python 编程！
- 3. 我喜欢用 Python 编程！
- 4. 我喜欢用 Python 编程！
- 5. 我喜欢用 Python 编程！
- 6. 我喜欢用 Python 编程！
- 7. 我喜欢用 Python 编程！
- 8. 我喜欢用 Python 编程！
- 9. 我喜欢用 Python 编程！
- 10. 我喜欢用 Python 编程！

现在，乘法运算符（*）已不再能让我们产生此输出。幸运的是，Python 为我们提供了多种通用的重复工具，我们只需指定想要重复的语句以及确定重复次数的方法即可。

### 定义

while 循环是 Python 中最简单的循环。循环语法如下：

```
while <Boolean expression>:
    stmt1
    stmt2
    ...
    stmtn
stmtn
```

执行方式如下：

- 1) 求值布尔表达式。
- 2) 如果为真
  - a) 按顺序执行 stmt1 到 stmtn。
  - b) 返回步骤 1。
- 3) 如果布尔表达式为假，则跳过循环并继续执行 stmtA。

重复的关键在于，如果布尔表达式为真，在完成 while 内部的语句后，我们会再次检查布尔表达式，而不是继续执行。（在 if 语句中，我们会继续执行。）

### 流程图表示

以下是表示下面代码段的流程图：

```
while <Boolean expression>:
    stmt1
    stmt2
stmt3
```



## 我热爱C语言编程，一遍又一遍（10次）

![](img/bbbd8c71a6bd5bba7787e429c04163d6_77_0.png)

现在，使用while循环，我们可以更简洁地编写代码，以编号列表的形式打印十次“I love programming in Python!”。

我们首先意识到，必须利用循环结构使其能够“计数”。也就是说，在循环的每一次运行中，我们必须有某种方式来“记住”已经打印了多少次消息。为此，我们将使用一个整数作为计数变量。在任何时刻，它都只表示我们打印了多少次消息。

让我们看看完成此任务的程序：

```
def main():
    count = 1
    NUM_TIMES = 10
    while count <= NUM_TIMES:
        print(count,",", "I love programming in Python!", sep="")
        count = count + 1
main()
```

在程序开始时，我们的变量如下：

```
count 1 NUM_TIMES 10
```

因此，while条件为真，进入循环。当我们打印时，count的值为1，因此得到第一行输出：

- 1. 我喜欢用Python编程！

接下来，我们执行这一行

```
count = count + 1
```

左边等于2，因此，count将被设置为2：

```
count 2 NUM_TIMES 10
```

由于这是一个while循环，且没有更多缩进的语句，我们回到顶部检查布尔条件是否为真。由于count小于或等于NUM_TIMES，我们第二次进入循环，这次打印：

- 2. 我喜欢用Python编程！

随后，我们将count递增到3。现在，让我们在循环顶部且count等于10时继续执行：

```
count 10 NUM_TIMES 10
```

现在，由于布尔条件仍然为真，我们进入循环。然后打印：

- 10. 我喜欢用Python编程！

接下来，我们将count递增到11。当我们回到循环顶部时，布尔条件不再为真！因此，在打印出所需输出后，我们退出循环。

或者，以下变体也可以：

```
def main():
    count = 0
    NUM_TIMES = 10
```

```
while count < NUM_TIMES:
    count = count + 1
    print(count,". I love programming in Python!", sep = "")
```

```
main()
```

重要的是要意识到，问题可以有多种解决方法，即使是像这样简单的问题也是如此。在我们的原始解决方案中，我们使用了基于1的计数系统，将计数变量从1开始。在第二个示例中，我们发现如果更改循环中语句的顺序，就必须调整count的初始值 并 更改布尔条件。

所有这些都表明，在处理循环时，注意细节和一致性非常重要。将count从0或1开始都可以，但代码的其余部分必须与此起始值保持一致。（注意：在某些情况下，我们会发现基于0的计数系统更自然，而在其他情况下，我们会偏好基于1的系统。）

一般来说，详细检查这个程序后，应该很清楚，我们可以使用相同的通用结构来执行任意一组语句指定次数：

```
count = 1

while count <= NUM_TIMES:
    # Insert code to be repeated here.
    count = count + 1
```

其中NUM_TIMES设置为代码块要重复的次数。

## 使用循环打印不同的数字模式

在前一个程序中，我们使用循环变量从1计数到10。现在，考虑一下如何计算所有不超过100的正偶数。解决这个问题的一种方法是使用一个变量从1计数到50，但在打印数字时将值乘以2，因此不打印1、2、3、...、50，而是打印2、4、6、...、100：

```
count = 1
while count <= 50:
    print(2*count)
    count = count + 1
```

另一种技术是让count等于正在打印的值，然后直接打印count。这意味着count必须从2开始，并且每次循环都要给count加2：

```
count = 2
while count <= 100:
    print(count)
    count = count + 2
```

现在，考虑编写一个代码段来打印所有小于100的正奇数。我们可以采用与上述几乎相同的技术。在两种情况下，我们都必须打印比之前打印的数字小1的数字。以下是两种解决方案：

```
count = 1
while count <= 50:
    print(2*count-1)
    count = count + 1
```

```
count = 1
while count <= 100:
    print(count)
    count = count + 2
```

最后，考虑编写一个代码段来打印以下数字序列，每行一个：

2, 4, 8, 16, ..., 1024

在所有先前的示例中，我们都会向前一项加上一个常数以得到下一项。在本示例中，我们需要将前一项乘以2以得到下一项。这导致了以下解决方案：

```
count = 2
while count <= 1024:
    print(count)
    count = 2*count
```

## 示例：将1到100的数字相加

现在让我们看一个稍微困难一点的示例，它在循环内部使用计数变量。

考虑将1、2、3、4、...、100这些数字相加。如果你要手动完成这项任务，你会从0开始一个计数器，加上1得到1，然后加上2得到3，然后加上3得到6，然后加上4得到10，以此类推。

让我们使用while循环来自动化这项任务。

我们需要一个类似于前一个示例中count的计数变量。但是，我们还需要一个跟踪运行总和的变量。让我们将此变量称为sum。任何保持运行总计的变量都称为累加器变量。累加器变量背后的想法至关重要。它在许多实际程序中被使用。

让我们看看解决这个问题的程序，并仔细跟踪前几个步骤：

```
def main():
    MAX_TERM = 100

    sum = 0
    count = 1

    while count <= MAX_TERM:
        sum = sum + count;
        count = count + 1;

    print("The total is ",sum,".", sep="")

main()
```

在程序开始时，在循环开始之前，内存如下所示：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_81_0.png)

最初，while循环的布尔表达式为真，因为count（为1）小于或等于MAX_TERM。现在我们遇到了关键的代码行：

```
sum = sum + count;
```

目前，sum为0，count为1，相加得到1。然后将此值存回变量sum：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_81_1.png)

接下来，我们将count增加1，因此现在我们的图示如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_81_2.png)

然后我们再次检查布尔表达式，发现它为真。此时，我们已将1加到总数中，准备加上2。现在，我们遇到了这一行

```
sum = sum + count;
```

这次sum为1，count为2，相加得到3。此值存入sum。然后，在这一行之后，我们给count加1，使其变为3：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_82_0.png)

现在，我们已将1和2相加，正等待加上下一个数字3。布尔表达式仍然为真，因此我们将sum和count相加得到6，然后将sum更改为6。随后，我们给count加1，使其变为4：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_82_1.png)

此时，希望可以看出规律。在每次循环迭代结束时，sum表示从1到count-1的所有数字之和，而count是下一个要加到sum中的值。累加器变量背后的关键思想是：你必须将其初始化为0，然后每次想要向其中添加内容时，都使用以下格式的一行：

```
<accum var> = <accum var> + <expr to add in>;
```

无论哪个变量是累加器变量，都是使用赋值语句来设置的。它被设置为该变量的旧值加上需要添加的任何值。

在我们的示例中，如果在最后一次循环迭代之前，变量的状态如下所示：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_82_2.png)





现在，我们去检查布尔表达式，发现 count 仍然小于或等于 MAX_TERMS（两者都是 100），因此我们最后一次进入循环。我们将 sum 和 count 相加得到 5050，然后将 count 更新为 101：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_83_0.png)

现在，当我们检查布尔表达式时，它为假。我们退出循环并打印 sum。

为了更好地理解这个示例，添加一行：

```
print("count =",count,"sum =", sum)
```

作为循环体的最后一行，并根据需要调整 MAX_TERM：

```
while count < MAX_TERM:
    sum = sum + count;
    count = count + 1;
    print("count =",count,"sum =", sum)
```

当程序无法正常工作时，插入像这样的简单打印语句可以帮助发现问题。这个寻找错误的过程称为调试。虽然插入打印语句不是调试的理想方式，但它是最简单的方法，并推荐给初学者。关于调试稍后会有更多说明。在这个特定示例中，打印是为了帮助理解，以便我们可以看到每个变量在每次循环迭代结束时等于多少。

现在，考虑修改此程序，使其计算数字 1, 3, 5, ..., 99 的和。我们只需将 MAX_TERM 改为 99，并按如下更改循环：

```
while count < MAX_TERM:
    sum = sum + count
    count = count + 2
```

这里的关键区别是，count 不再表示循环运行了多少次。相反，count 仅表示下一个要加的数字。

另一种方法按如下更改循环：

```
while 2*count-1 < MAX_TERM:
    sum = sum + (2*count - 1)
    count = count + 1
```

在这种方法中，count 跟踪循环运行了多少次，但当我们需要访问当前项时，我们使用一个关于 count 的表达式（2*count - 1），它等于该项。

如前所述，编程问题可以用多种不同的方式解决。像这些示例所示，熟悉在循环中操作计数变量很重要，这样程序员就可以解决不同类型的问题。

## 哨兵控制循环

我们迄今看到的每个循环都是计数循环。也就是说，使用一个变量来跟踪循环运行了多少次，并且循环在运行特定次数后终止。

现在考虑一个略有不同的问题：将一系列数字相加，直到输入 0。在这个问题中，0 被视为哨兵值，因为它代表结束循环的触发器。（循环退出不是因为它运行了特定次数，而是因为某个值，即哨兵值，已被触发。）

就像之前的问题一样，我们需要使用一个累加器变量 sum。我们还需要使用第二个变量来读取每个数字。让我们称这个数字为 number。现在，我们必须将每个值读入变量 number，直到该变量等于 0（这意味着只要 number 不等于 0，我们的循环就会运行）。让我们来看看程序：

```
def main():
    sum = 0
    number = int(input("Enter your list, ending with 0.\n"))
    while number != 0:
        sum = sum + number
        number = int(input(""))
    print("The sum of your numbers is ", sum, ".", sep="")
main()
```

让我们跟踪用户输入 7、5、14 和 0 的示例。在第一次输入后，变量的状态如下：

| number | 7 |
| --- | --- |
| sum | 0 |

由于 number 不是 0，循环被进入。将 sum 和 number 的当前值相加得到 7，我们将 sum 设置为 7。然后，我们读取下一个数字 5：

| number | 5 |
| --- | --- |
| sum | 7 |

再次，number 不是 0，因此我们再次进入循环。将 sum 和 number 相加得到 12，我们将 sum 设置为 12。然后我们将 14 读入 number：

| number | 14 |
| --- | --- |
| sum | 12 |

由于 number 不是 0，循环再次被进入，sum 和 number 相加得到 26，存储在 sum 中，下一个读入 number 的值是 0：

| number | 0 |
| --- | --- |
| sum | 26 |

现在，当我们检查布尔条件时，它被评估为假，循环退出。然后，sum 的值 26 被打印。

## 猜数字游戏示例

许多小孩子玩的一个常见游戏是猜一个 1 到 100 之间的数字。每次猜测后，选择秘密数字的人会告诉猜测者他们的猜测是太低还是太高。游戏一直持续到猜测者猜中数字。游戏的自然目标是尽量减少猜中数字所需的猜测次数。

在这个示例中，“计算机”将扮演生成秘密数字的人的角色，用户将是猜测者。我们将简单地输出猜中数字所用的猜测次数。

就像之前的示例一样，由于我们不知道循环会运行多少次，我们将检查触发条件以退出循环。特别是，只要用户的猜测不等于秘密数字，我们的循环就必须继续。

需要一个变量来存储秘密数字和用户的猜测。前一章讨论的 rand 函数将用于帮助生成随机数。

基本策略如下：

- 1) 生成一个秘密数字
- 2) 设置用户已进行的猜测次数
- 3) 循环直到用户的猜测等于秘密数字
  - a) 提示用户输入猜测
  - b) 读取一个猜测
  - c) 输出适当的消息
  - d) 更新猜测计数器
- 4) 输出用户猜中秘密数字所用的步数。

注意：在输入提示中，由于我们需要提供一个单字符串，可以使用 str 函数将其他类型转换为字符串，以帮助我们通过连接组合一个单字符串。此技术在下面程序的 while 循环内的第一行中使用。这是程序：

```
import random

def main():

    MAX_VAL = 100

    num_guesses = 0
    guess = -1

    secret = 1 + random.randint(1, MAX_VAL)

    while guess != secret:

        guess = int(input("Enter your guess.(1 to " +
                          str(MAX_VAL)+")\n"))

        if guess == secret:
            print("You win!")
        elif guess < secret:
            print("Your guess is too low. Try again!")
        else:
            print("Your guess is too high. Try again!")

        num_guesses = num_guesses + 1;

    print("You won with",num_guesses,"guesses.")

main()
```

这是第一个在循环内使用 if 语句的示例。由于 if 语句是常规语句，将其放在循环中完全没问题。在这个特定示例中，我们保证最初会进入循环，因为 guess 被设置为 -1，这保证不等于秘密数字，而秘密数字保证在 1 到 100 之间。

当我们读取第一个猜测时，需要决定向用户输出哪条消息。有三种可能性，因此我们使用带有多个分支的 if 来输出适当的消息。最后，我们在整个循环中使用 num_guesses 作为计数变量。当用户输入正确的猜测时，“You win!” 将被打印，总猜测次数将被更新，当再次检查布尔表达式时，循环将退出并打印正确的总猜测次数。

## 示例：使用标志控制循环重写猜数字游戏

另一种常用于控制循环的技术是标志控制循环。简单来说，标志是一个跟踪是否应进入循环的变量。使用标志的常见方法是在任务未完成时将其设置为 False，以指示循环应继续，然后在任务完成时将其设置为 True。这种通用技术可用于多种场景。

以下是使用标志控制循环重写的猜数字游戏。对该版本做了一些其他更改以精简：

```
import random

def main():
    MAX_VAL = 100

    num_guesses = 0
    guess = -1
    done = False

    secret = 1 + random.randint(1, MAX_VAL)

    while not done:
        guess = int(input("Enter your guess (1 to " +
                          str(MAX_VAL) + ")\n"))
        if guess == secret:
            done = True
        elif guess < secret:
            print("Your guess is too low. Try again!")
        else:
            print("Your guess is too high. Try again!")
```




```python
num_guesses = num_guesses + 1;
print("You won with", num_guesses, "guesses.")
main()
```

关键在于，当我们意识到已经做出正确猜测时，必须将标志 done 设置为 True，以指示循环现已结束。使用布尔变量控制循环运行的这种技术非常常见。

## 模拟的概念

既然我们可以多次重复语句并生成随机数，我们就有能力运行基本的模拟。计算机的一个实际用途是它们可以用来模拟现实生活中的事物。模拟的一个良好特性是它可以非常快速地完成，而且通常成本很低。例如，实际掷骰子一百万次需要花费大量时间，而实际进行军事训练演习在设备方面可能成本高昂。随着你学习更多编程工具，你将能够模拟更复杂的行为，以找到更多问题的答案。在本节中，我们将运行一个来自大富翁（Monopoly™）游戏的简单模拟。

大富翁棋盘上有 40 个方格，每当玩家掷出双倍点数时，他们就可以再掷一次。如果他们连续三次掷出双倍点数，他们就进监狱。还有几种其他会影响移动的方式，但这些更难模拟。假设我们想知道平均需要多少回合才能绕完棋盘。我们有工具来模拟这一点。我们将做的一个简化是：在连续三次掷出双倍点数时结束一回合，并且不把玩家送进监狱。我们做这个简化是为了让代码保持可管理。即使不添加复杂的代码，我们仍然能得到合理的结果。每当编写模拟时，我们都必须决定希望以多高的精度来进行模拟。如果需要极其准确的答案，我们必须花更多时间来确保模拟的细节与现实相符。但是，如果我们只是为了得到一个大概的数字（就像本模拟的情况一样），那么某些简化是合理的。（我们连续掷出三次双倍点数的情况相对罕见，所以即使我们的模型在这一点上不准确，也不会对整体结果产生太大影响。从技术上讲，我们大约每 216 次掷骰子就会连续掷出三次双倍点数，这不到 1% 的时间。）

对于我们的模拟，我们想要运行多次试验，因此将创建一个外部循环来遍历每次试验。在单次试验中，我们将累积骰子点数，直到总和达到 40。在运行试验期间，我们将计算每一回合。在该试验中所有骰子点数总和首次超过 40 的那一回合之后，我们停止试验并计算绕完棋盘所用的回合数。我们将此添加到一个变量中，并将使用这个总和来计算最终平均值。以下是完整的程序：

```python
# Arup Guha
# 7/6/2012
# Simulates how many turns it takes to go around a Monopoly board
# (without special squares...)
import random

def main():

    # Initialize necessary variables.
    i = 0
    NUMTRIALS = 100000
    numturns = 0

    # Run each trial
    while i < NUMTRIALS:

        # Set up one trip around the board.
        spot = 0
        turns = 0

        # Stop when we get around the board.
        while spot < 40:

            # Start this turn.
            turns = turns + 1

            # Make sure we don't go more than three times.
            doublecnt = 0
            doubles = True
            while doubles and doublecnt < 3:

                # Do this roll and update.
                roll1 = random.randint(1,6)
                roll2 = random.randint(1,6)
                roll = roll1 + roll2
                spot = spot + roll

                # Get out if we didn't get doubles.
                if roll1 != roll2:
                    doubles = False
                else:
                    doublecnt = doublecnt + 1

        # Update number of total turns.
        sumturns = sumturns + turns
        i = i + 1

    # Print out our final average.
    average = sumturns / NUMTRIALS
    print("Average is", average)

main()
```

注意：运行此代码时，完成需要几秒钟，因为模拟中进行了大量工作。同样重要的是要注意，由于 Python 是解释型语言，其运行速度比其他语言慢。在 C 语言中，一个可比拟的模拟不到一秒钟就能完成。

虽然这个程序比我们之前见过的程序更复杂，但如果你逐行拆解，其逻辑中并没有什么复杂之处。关键是将每个子任务分解为逻辑步骤，然后将这些步骤转换为代码。在这个程序中，我们有三层循环。最外层循环处理多次试验，中间循环处理单次试验，而最内层循环处理单个回合，该回合可能包含多次掷骰子，因为有双倍点数。在普通大富翁游戏中，当有人连续三次掷出双倍点数时，他们会去第 10 号方格，也就是监狱。从那里，他们会失去一回合，如果支付 50 美元，就可以重新开始掷骰子。如果我们忽略金钱后果，可以相对容易地模拟这一点：检查 doublecnt 是否为 3，在这种情况下将 spot 重置为 10，并给 turns 加上额外的 1。

提高编程技能的一个好方法是思考现实生活中的某个事件，看看是否能为其编写模拟。在这个程序中，我们发现平均而言，绕完大富翁棋盘大约需要 5.3 到 5.4 个回合！

## 3.2 for 循环

### 计数循环

while 循环是一种通用循环，可以使用计数变量运行指定次数，或者如果由其他条件控制，则运行未知次数。如果已知循环迭代次数，则 while 循环有时显得笨拙，因为确定它将运行多少次所需的信息分布在代码的三个不同位置：计数变量的初始化位置、布尔条件的检查位置以及计数变量的递增位置。

for 循环提供了一种语法，所有这些信息都在同一行中给出，因此程序员可以轻松地看到循环将如何被控制，而无需在代码中到处滚动。

for 循环的基本语法如下：

```
for <variable> in <range>:
    stmt1
    stmt2
    ...
    stmtn
```

可以用三种不同的方式指定范围。最简单的指定范围的方法是提供一个单一数字。例如，range(10) 表示整数集合 [0, 1, 2, ..., 9]。一般来说，range(n) 表示整数集合 [0, 1, 2, ..., n-1]。

该循环的工作方式如下：

变量被设置为范围中指定的第一个数字。然后，执行语句 stmt1 到 stmtn。接下来，变量被设置为范围中的第二个数字，语句 stmt1 到 stmtn 再次执行。循环以这种方式继续，直到变量按顺序被设置为范围中的每个数字，并且每次都运行了循环中的所有语句。以下是最简单的循环：

```
for i in range(10):
    print("I love programming in Python!")
```

如果我们想要一个从 1 开始的编号列表，可以执行以下操作：

```
for i in range(10):
    print((i+1), ". I love programming in Python!", sep="")
```

现在，我们可以简洁地表达求和程序，如下所示：

```python
def main():
    MAX_TERM = 100

    sum = 0
    for count in range(MAX_TERM):
        sum = sum + (count + 1)

    print("The total is ",sum,".", sep="")

main()
```

这里的所有关键逻辑与 while 循环版本相同，但代码更简洁，因为计数信息都在同一行中表示，更加紧凑。

显然，目前为止我们被迫让所有循环都从 0 开始，这有点局限。但是，我们可以通过添加第二个参数来指定不从 0 开始的范围：例如，表达式 range(a,b) 表示数字集合 {a, a+1, a+2, ..., b-1}。因此，range(2, 6) 表示值集合 {2, 3, 4, 5}。请注意，第一个值是包含的，意味着它包含在范围内，而第二个值是不包含的，意味着它不包含在范围内。虽然这看起来很奇怪，但这与我们直觉上认为所表示值的数量为 b - a 的概念一致。在给定的示例中，6 - 2 = 4，集合 {2, 3, 4, 5} 中正好有 4 个值，而集合 {2, 3, 4, 5, 6} 中有 5 个值。请注意，此规范与 random.randint 方法的规范不一致，后者允许两个端点都生成为随机数。有了 range 函数的这种额外灵活性，我们现在可以更自然地编写求和程序，如下所示：

```python
def main():
    MAX_TERM = 100
    sum = 0
    for count in range(1, MAX_TERM+1):
        sum = sum + count
    print("The total is ",sum,".", sep="")
main()
```

最后，考虑一种情况，我们想要将 1 到 99（包含）之间的奇数整数相加。在我们之前的解决方案中，我们只是在每次循环中将计数变量加 2。range 函数还允许通过添加第三个参数来指定等间距的整数。函数调用 range(a, b, c) 指定从 a 开始、步长为 c 且小于 b 的数字。步长只是指定为了得到下一个数字要添加什么。例如，range(12, 30, 4) 表示集合 {12, 16, 20, 24, 28}，而 range(30, 40, 2) 表示集合 {30, 32, 34, 36, 38}。使用这种 range 函数的形式，我们可以非常容易地将小于 100 的奇数相加：

```python
def main():
    MAX_TERM = 100
    sum = 0
    for count in range(1, MAX_TERM, 2):
        sum = sum + count
    print("The total is ",sum,".", sep="")
main()
```




既然我们已经指定了最通用的 range 函数，就可以编写一个简短的程序，允许用户输入这三个参数来求和：

```
def main():
    sum = 0
    start = int(input("Please the starting integer."))
    end = int(input("Please the end integer."))
    step = int(input("What is your step?"))
    for i in list(range(start,end+1,step)):
        sum = sum + i
    print("Total is",sum)
main()
```

请注意，由于 range 函数的工作方式以及用户对范围的直观理解，我们可以通过简单地将 end+1 传递给 range 函数来适应，以确保 end 的值会被包含在求和中。

## 菱形示例

考虑打印菱形的问题。让我们为正奇数定义菱形，其中该整数表示行数以及中间行的星号数量。以下是大小为 1、3、5 和 7 的菱形：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_93_0.png)

关键在于我们意识到这里并非只有一种模式在起作用。设计的第一个“半部分”遵循一种简单模式，而第二个半部分遵循另一种模式。因此，我们应该将工作分为两个循环。例如，如果 n 是 7，我们希望第一个循环打印设计的前四行，第二个循环打印最后三行。

我们还注意到，设计第一个半部分的空格数每行减少 1，第二个半部分每行增加 1。其次，第一个半部分的星号数每行增加 2，第二个半部分每行减少 2。

虽然编写此程序有很多方法，但我们将使用 for 循环的计数变量来表示每行的空格数。因此，第一个循环将“倒计数”，而第二个循环将“正计数”。此外，我们可以根据空格数为星号数创建一个公式，但更简单的方法是创建一个单独的变量来存储星号数，并在循环中相应地每次更新它。

此外，我们将在程序中添加少量的错误检查。如果用户输入偶数，我们将简单地告诉他们我们只制作奇数尺寸的菱形。

请注意，我们使用整数除法来确保空格数和星号数的准确结果，因为 range 函数需要整数才能正常工作。还请注意，range 中的步长可以是负数。这对我们很有用，因为我们希望按逆序遍历设计上半部分的空格值。当 n = 7 时，我们希望第一行有 3 个空格，第二行有 2 个空格，第三行有 1 个空格，第四行有 0 个空格。

巩固对循环理解的一个好练习是编写此程序，但不要使用 "*" 运算符来重复打印字符串。

```
# Arup Guha
# 6/27/2012
# Prints a diamond of star characters.

def main():

    carats = int(input("How many carats is your diamond?\n"))

    if carats%2 == 0:
        print("Sorry, we only make odd carat diamonds.")
    else:

        spaces = carats//2
        stars = 1

        # Print top part of diamond here
        for spaces in range(carats//2, -1, -1):

            # Print out spaces number of spaces.
            print(" "*spaces + "*"*stars)
            stars = stars + 2

        # New starting values for rest of the sequence.
        stars = carats - 2

# Print bottom part of the diamond.
for spaces in range(1, carats//2 + 1):
    # Print out spaces number of spaces.
    print(" "*spaces + "*"*stars)
    stars = stars - 2
main()
```

## 3.3 循环控制元素

### 动机

尽管我们学习了所有不同的循环元素，但偶尔循环很难设计，以便它们正确执行我们想要的操作。两个能帮助我们处理棘手循环情况的语句是 break 和 continue。

### Break

偶尔，我们可能在循环中，但遇到一种情况，我们想立即退出循环，而不是等到循环运行完毕。break 语句正是允许我们这样做。每当我们在循环内部遇到 break 语句时，它会立即将控制权转移到循环结束后的下一点。

显然，由于我们并不总是希望被跳出循环，因此 break 语句几乎总是出现在循环内部的 if 语句中。

### 使用 Break 的替代循环设计

有些程序员不喜欢在循环开始时检查循环条件。相反，他们设置每个循环如下：

```
while True:
    stmt1
    ...
    if <exit condition>:
        break
    stmt2
    ...
    if <<exit condition2>>:
        break
    stmt3
    ...
```

### 流程图表示

例如，请考虑以下代码段及其流程图表示：

```
while <<bool expr1>>:
    stmt1
    if <<bool expr2>>:
        break
    stmt2
```

stmt3

![](img/bbbd8c71a6bd5bba7787e429c04163d6_96_0.png)

### 质数测试示例

质数是指只能被 1 和它本身整除的数。测试一个数是否为质数的标准方法是尝试从 2 开始依次用每个数去除它，看是否有余数。如果这些数中的任何一个能整除它（即没有余数），那么该数就不是质数。

在以下程序中，我们将要求用户输入一个数字，然后确定它是否为质数。一旦我们找到一个能整除用户输入的数字的数，就不需要再尝试其他除法了。

```
def main():
    n = int(input("Please enter a number.\n"))
    # Try dividing this number by each possible divisor.
    isPrime = True
    for div in range(2, n):
        if n%div == 0:
            isPrime = False
            break
    # 2 is the smallest prime, so screen these out.
    if n < 2:
        isPrime = False
    # This number is prime, so print it.
    if isPrime:
        print(n,"is prime.")
    else:
        print(n,"is NOT prime.")
main()
```

这里的关键思想是，我们依次尝试用 2、3 等除以 n。如果我们找到一个小于 n 且能整除 n 的数，我们会立即 break。这意味着我们不再回到循环顶部将 div 设置为下一个值，而是立即跳到循环后的下一条语句（即 if 语句）。本质上，当 div 等于大于 1 且能整除 n 的第一个值时，我们就立即停止循环。如果我们从未找到这样的值，循环将运行完毕，isPrime 永远不会被设置为 false。

### Continue

continue 与 break 非常相似，区别在于它不是完全退出循环，而是简单地跳过当前循环迭代的其余部分并返回到循环顶部。如果输入值无法处理且需要新的输入值，这可能是所希望的。

### 流程图表示

例如，请考虑以下代码段及其流程图表示：

```
while <bool expr1>:
    stmt1
    if <bool expr2>:
        continue
    stmt2
stmt3
```

![](img/bbbd8c71a6bd5bba7787e429c04163d6_98_0.png)

请注意，与说明 break 用法的流程图相比，这个流程图只做了一处微小的更改。

### 读取有效测试分数示例

在以下示例中，我们将从用户那里读取前 n 个有效测试分数并计算它们的总和。每当用户输入无效分数时，我们将简单地忽略它。我们将使用 if 语句来筛选无效的测试分数，并在这些情况下使用 continue。

以下是程序：

```
def main():
    total = 0

    n = int(input("How many valid test score to enter?\n"))

    print("Enter your scores, one per line.")
    print("Invalid scores will be ignored.")
    count = 0

    while count < n:

        score = int(input(""))
        if score < 0 or score > 100:
            continue

        count = count + 1
        total = total + score;

    print("Your valid scores add to ",total,".", sep="")

main()
```

在这里，每当我们读取到无效分数时，我们就不处理它。也就是说，我们回到循环顶部，以便开始获取下一个分数的过程，而不计算这个分数。

## 3.4 Python Turtle

### Logo 龟

在 20 世纪 80 年代初，一种名为 Logo 的编程语言被创建出来，旨在让孩子们对编程产生兴趣。该语言允许程序员控制一只在屏幕上绘图的海龟。海龟拿着一支笔，可以向前移动，并可以向任何方向转动任意角度。海龟还可以抬起笔或放下笔。通过这种方式，可以绘制许多设计。Python 实现了 imple-


实现了其自身版本的海龟，以便初学者程序员可以在可视化显示中看到他们努力的成果。Python 的海龟比原始海龟提供更多选项，能够使用多种颜色、填充图形等。本节将仅简要介绍海龟。有关海龟命令的完整列表，请参阅以下网页：

http://docs.python.org/library/turtle.html

## 海龟入门

要使用海龟，必须执行以下导入语句：

```
import turtle
```

一个重要的提醒是，当我们执行此语句时，我们可以使用所有包含的 Python 海龟代码，但由于该文件名为 turtle.py，我们不能将文件命名为 turtle.py。因此，对于所有海龟程序，请选择与 turtle.py 不同的文件名。

每个海龟函数必须使用以下语法调用：

```
turtle.function(<parameters>)
```

以下是最简单的海龟函数列表：

- penup() - 提起海龟的笔。
- pendown() - 放下海龟的笔。
- forward(n) - 将海龟向前移动 n 个像素。
- right(n) - 将海龟的方向向右转 n 度。
- left(n) - 将海龟的方向向左转 n 度。

学习海龟的最简单方法是尝试示例。让我们看看四个示例。

## 正方形示例

正方形无非是向前走并向右转，重复 4 次。当然，每次向左转同样容易。标准转向当然是 90 度。

```
import turtle

def main():
    turtle.pendown()
    for cnt in range(4):
        turtle.forward(100)
        turtle.right(90)
main()
```

结果如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_101_0.png)

## 螺旋正方形示例

我们可以利用正方形的想法，但依次更改每条边的长度，使设计稍微复杂一些。这样做将使我们能够创建“螺旋正方形”设计：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_102_0.png)

我们在代码中需要做的唯一更改是更改边长，每次循环时增加 10。

```
import turtle

def main():
    side = 10
    n = int(input("How many sides do you want on your spiral square?\n"))

    turtle.pendown()
    for cnt in range(n):
        turtle.forward(side)
        turtle.right(90)
    side = side + 10

main()
```

## 山脉示例

在以下程序中，我们将允许用户输入想要的山脉数量，并打印出包含该数量山脉的山脉，所有山脉大小相等。为简单起见，每个山脉将呈倒置 V 形，山脉上下坡的斜率均为 45 度。（这意味着每个山脉顶点形成的角将为 90 度。）

由于海龟起始位于屏幕中央，我们首先需要移动到屏幕左侧，然后放下笔并从左到右绘制山脉。根据用户想要的山脉数量，我们将调整每个山脉的大小，使山脉范围从 x 值 -300 到正 300。在程序中，我们将有一个名为 size 的变量，它实际上将是一个三角形底边长度的一半。因此，如果我们有 n 个三角形，每个底边长度将为 600/n（因为我们需要整数来指定像素长度），side 将设置为 300/n。使用此变量，我们可以计算每个山脉每条边的长度为 side√2，因为山脉的斜坡可以视为 45°-45°-90° 三角形的斜边。

以下是程序：

```
import turtle
import math

def main():

    n = int(input("How many mountains do you want?\n"))

    # Moves turtle to the left end of the screen.
    turtle.penup()
    turtle.right(180)
    turtle.forward(300)
    turtle.right(180)
    turtle.pendown()
    step = 300/n

    for cnt in range(n):
        # Use the Pythagorean theorem here, or the 90-45-45 triangle.
        sidelength = step*math.sqrt(2)

        # Turn to go up the mountain and then forward.
        turtle.left(45)
        turtle.forward(sidelength)

        # Turn to go back down and go down.
        turtle.right(90)
        turtle.forward(sidelength)
        turtle.left(45)

main()
```

## 更高级的山脉示例

喜欢编程的学生往往不理解数学与编程的相关性。然而，计算机科学起源于 1970 年代和 1980 年代大学的数学系，两个领域之间的联系十分密切。计算机在自动化解决问题方面很有帮助，而有些问题和模式本质上是数学性质的。在此示例中，我们想要创建固定高度但可变宽度的山脉。为了正确做到这一点，我们将不得不运用一些三角学。

在前一个示例中，每个山脉的高度与宽度直接相关，这意味着无论用户输入什么，所有转弯的角度都相同。但是，如果高度和总宽度固定而山脉数量可变，那么我们就必须进行适当的角度计算。

关键是分解一个山脉。由于每个山脉都是对称的，我们实际上只需要看三角形的一半：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_105_0.png)

使用三角函数比率，我们发现 \(tan(angle) = \frac{height}{step}\)。使用反正切函数，可得 \(angle = atan(\frac{height}{step})\)。图中的峰值角是 angle 的余角。勾股定理可用于求山脉边的长度，因为直角三角形的另外两边已知。完整程序将在下一页中包含。

```
import turtle
import math

def main():
    n = int(input("How many mountains do you want?\n"))
    # Moves turtle to left end of the screen.
    turtle.penup()
    turtle.right(180)
    turtle.forward(300)
    turtle.right(180)
    turtle.pendown()

    # Setting our step size, for each side of the mountain.
    step = 300 // n
    height = 250

    for cnt in range(n):

        # Get angle and convert to degrees.
        angle = math.atan(height/step)
        angle = angle*180/math.pi

        # Calculate our side length.
        side = math.sqrt(step**2 + height**2)

        # Now we can draw one mountain.
        turtle.left(angle)
        turtle.forward(side)
        turtle.right(2*angle)
        turtle.forward(side)
        turtle.left(angle)

main()
```

这是在此更高级山脉程序中输入 10 作为山脉数量的结果：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_106_0.png)

## 3.5 练习程序

- 1) 编写一个程序，要求用户输入一个正偶数 n，并输出和 2+4+6+8+...+n，即所有不大于 n 的正偶数之和。

- 2) 编写一个程序，从用户处获取大于 1 的正整数 n，并打印该数字是完美数、盈数还是亏数。完美数是指其真因数（不包括其本身的能整除它的数）之和等于该数本身。盈数是指此和超过该数本身，亏数是指此和小于该数本身。例如，28 是完美数，因为 1 + 2 + 4 + 7 + 14 = 28；12 是盈数，因为 1 + 2 + 3 + 4 + 6 = 16；16 是亏数，因为 1 + 2 + 4 + 8 = 15。

- 3) 编写一个程序，允许用户玩猜数字游戏。在 1 到 100 之间选取一个随机数，然后提示用户猜测。对于第一次猜测，如果不正确，告知用户其猜测是“hot”。对于所有后续猜测，如果新猜测比旧猜测更接近秘密数字，则回答“hot”，否则回答“cold”。继续获取用户的猜测，直到猜中秘密数字为止。

- 4) 编写一个程序，要求用户输入两个正整数，即平行四边形的高和长，并在屏幕上打印该大小的星号平行四边形。例如，如果高为 3，长为 6，则将打印以下内容：

```
******
 ******
  ******
 ******
```

或者如果高为 4，长为 2，则将打印以下内容：

```
**
 **
  **
   **
  **
```

- 5) 编写一个程序，打印出所有整数有序三元组 (a,b,c)，其中 a < b < c 且 a+b+c = 15。（如果愿意，可以将和设为 15 以外的数，也可以让用户输入一个大于或等于 6 的整数。）每行应打印一个有序三元组。

- 6) 编写一个程序，提示用户输入一个正整数 n，并打印第 n 个斐波那契数。斐波那契数定义如下：

F₁ = 1, F₂ = 1 且 Fₙ = Fₙ₋₁ + Fₙ₋₂。





你的程序应该像手工计算一样计算数字，即将最后两个数字相加得到序列中的下一个数字：1+1 = 2，1+2 = 3，2+3 = 5，3 + 5 = 8，等等。

- 7) 使用海龟绘图编写一个程序，绘制螺旋三角形设计，类似于螺旋正方形。
- 8) 使用海龟绘图编写一个程序，询问用户想要5角星还是6角星并绘制该星形。为了扩展程序，允许用户输入任何大于或等于5的数字并绘制相应的星形。
- 9) 使用海龟绘图编写一个程序，绘制多条车道的跑道。你可以要求用户输入1到8之间的整数作为车道数量。跑道通常由两条直道和两侧的半圆组成。车道被包围在这两个形状之间。因此，6条车道的跑道应该有7个相似形状的图形，互相包围。
- 10) 使用海龟绘图编写一个程序，创建随机路径。每一步，随机选择要行走的像素数量，然后进行随机转向，角度在0到359度之间。允许用户选择海龟将走多少个随机步骤。调整你的程序，允许用户选择进一步指导随机行走的参数。如果这个想法让你感兴趣，请查找术语“随机游走（random walk）”。

# 字符串、列表、集合、字典和文件

## 4.1 字符串

### 字符串变量的使用

我们已经见过字符串，但由于已经接触了循环和索引变量，我们可以进一步了解字符串操作。初始化字符串变量最自然的方式是通过输入语句：

```
name = input('Please enter your name.\n')
```

在此示例中，用户输入的任何内容都将存储在 name 中。

一旦我们有一个存储在变量中的字符串，就有多种方法可以访问字符串的部分、检查字符串中的字母或操作字符串。

### 检查字母是否在字符串中

Python 提供了一种非常简单的方法来检查字母或任何其他字符是否在字符串中，即使用 in 运算符：

```
name = input('Please enter your name.\n')
```

```
if 't' in name:
    print('You have an t in your name.')
```

此操作的工作原理如下：

```
<character> in <string>
```

此表达式是一个布尔表达式，如果指定的字符在字符串中，则求值为 True，否则为 false。这不仅可用于检查字符，还可用于检查子字符串，即较大字符串中连续的字符序列。例如，表达式 'put' in 'computer' 求值为 true，因为 'computer' 的第四、第五和第六个字母是 'put'。

### 索引字符串 – 非负索引

字符串的常见操作是访问字符串中的一个字符。可以使用方括号完成此操作。如果 name 是字符串，则 name[0] 表示字符串中的第一个字符，name[1] 表示字符串 name 中的第二个字符，依此类推。此外，要查找字符串的长度，我们使用 len 函数，它将返回字符串中的字符总数。因此，从基本原理判断字符是否在字符串中的方法如下：

```
name = input("Please enter your name.\n")

flag = False
for i in range(len(name)):
    if name[i] == 't':
        flag = True
```

```
if flag:
    print("You have an t in your name.")
```

我们可以轻松使用索引来统计特定字符在字符串中出现的次数。以下是之前的代码段，已修改为打印用户输入的字符串中 't' 出现的次数：

```
name = input("Please enter your name.\n")

count = 0
for i in range(len(name)):
    if name[i] == 't':
        count = count + 1

print("You have an t in your name", count, "times.")
```

### 索引字符串 – 负索引

Python 还允许对字符串使用负索引，这是许多其他语言不支持的功能。如果将负整数作为索引传给字符串，Python 将从字符串末尾开始计数。例如，以下是字符串 hello 对应的索引：

| 索引 | -5 | -4 | -3 | -2 | -1 |
| 字符串 | 'h' | 'e' | 'l' | 'l' | 'o' |

虽然不要求使用负索引，但有时它们很有用，如果你想查找字符串末尾指定位置的字符。如果没有负索引，你就得自己使用 len 函数进行数学计算并相减。

以下是一个负索引简化程序的简单示例。在下面的程序中，我们将要求用户输入仅包含大写字母的字符串，并确定该字符串是否为回文。回文是正读反读都相同的字符串。

这里的关键策略是维护两个索引：一个从前面开始，从 0 计数；另一个从后面开始，从 -1 逆向计数。我们想检查前后对应的字符是否匹配。如果发现不匹配，我们立即知道字符串不是回文。我们可以在字符串中途停止。请记住，必须使用整数除法来确定该点，因为 range 函数只接受整数。

```
def main():

    word = input("Please enter a string, uppercase letters only.\n")

    back = -1
    isPal = True
    for i in range(len(word)//2):
        if word[i] != word[back]:
            isPal = False
            break
        back = back - 1

    if isPal:
        print(word,"is a palindrome.")
    else:
        print(word,"is not a palindrome.")

main()
```

### 切片字符串

切片是指获取给定字符串的子字符串。表示子字符串的显式方法是给出其起始索引和结束索引。在 Python 中，就像我们看到的 range 函数一样，切片中描述的值集不包括结束值。因此，起始索引是包含的，而结束索引是不包含的。假设字符串 word 设置为 "hello"，则切片 word[2:4] 将是 "ll"，切片 word[1:2] 将只是 "e"。

我们也可以使用负索引对字符串进行切片。以下 IDLE 记录应澄清同时指定两个索引时的切片规则：

```
>>> word = "PYTHONISCOOL"
>>> print(word[2:7])
THONI
>>> print(word[6:6])

>>> print(word[4:2])
>>> print(word[5:11])
NISCOO
>>> print(word[8:12])
COOL
>>>
>>> print(word[-7:-2])
NISCO
>>> print(word[-9:8])
HONIS
>>> print(word[-3:-7])
```

请注意，如果尝试切片字符串，而起始索引指向的位置在结束索引处或之后，则切片为空字符串，不包含任何字符。

字符串也可以只使用一个索引进行切片。如果只给出一个索引，Python 必须知道它是切片的开始还是结束。它假设省略的索引必须分别指字符串的开头或结尾。以下示例应澄清仅使用一个索引进行切片：

```
>>> print(word[8:])
COOL
>>> print(word[-6:])
ISCOOL
>>> print(word[:6])
PYTHON
>>> print(word[:-4])
PYTHONIS
>>>
```

### 字符串连接

我们之前简要地见过字符串连接。它通过加号 (+) 完成。如果两个字符串被“相加”，结果是将第一个字符串后跟第二个字符串粘合在一起。这在打印中很有帮助，尤其是在输入语句中，因为它只接受一个字符串作为参数。以下是一个利用字符串连接的简短示例：

```
first = input("Please enter your first name.\n")
last = input("Please enter your last name.\n")
full = first+" "+last
print(full)
```

为了让 Python 识别你想要进行字符串连接，两个操作数都必须是字符串。例如，如果你尝试执行 "hello" + 7，你将得到语法错误，因为字符串和整数不允许相加或连接。





## Pig Latin 示例

Pig Latin 是一种常见的儿童密码，用于（某种程度上）隐藏所说内容的含义。有许多变体，但此处实现的变体将使用以下规则*：

- 1) 对于以辅音开头且包含元音的单词，取第一个辅音簇，将其剪切并粘贴到单词末尾，然后在其后添加 "ay"。
- 2) 对于以元音开头的单词，在其后添加 "way"。
- 3) 对于没有元音的单词，保持原样，因为它们可能已经足够难以理解‡。

我们的第一项任务是查找第一个元音的索引（如果存在）。我们必须小心，避免发生索引越界错误，即尝试在无效索引处对字符串进行索引。我们通过先检查索引是否在适当范围内，再使用它对字符串进行索引来做到这一点。短路求值允许我们在一次检查中完成此操作。具体来说，如果带有 and 的布尔表达式的第一部分为 False，那么 Python 根本不会对表达式的第二部分求值。一旦我们确定了这个索引，我们就将工作分为上面概述的三种情况，适当地使用切片和字符串连接。

```
def main():
    VOWELS = "AEIOU"
    ans = "yes"

    # Allow multiple cases.
    while ans == "yes":

        mystr = input("Enter a word, all uppercase letters.\n")

        # Pig Latin Rule - Find first vowel
        index = 0
        while index < len(mystr) and (not mystr[index] in VOWELS):
            index = index+1

        # Just add "way" to words that start with a vowel.
        if index == 0:
            print(mystr+"WAY")
        elif index < len(mystr):
            print(mystr[index:] + mystr[:index] + "AY")
        else:
            print(mystr)

        ans = input("Would you like to translate another word?\n")

main()
```

外层循环允许用户测试多个单词。内层循环查找存储元音的第一个索引。请注意，我们本可以创建一个包含辅音的字符串来检查 mystr[index] 是否在其中，但由于输入元音更简短，因此选择了此路径并使用了 not 运算符。在三种情况中，都会进行适当的切片和连接操作以生成输出字符串。请注意，在第二种情况中，切片运作良好，因为我们能够在指定两个切片时使用相同的索引，从而“重组”单词，可以说是这样。

## 4.2 列表

### 创建空列表

列表是一系列项目。在 Python 中，列表是一个有序的项目序列，不一定是相同类型，但通常，大多数列表包含的所有项目都是相同类型。以下是如何在 Python 中创建一个空列表：

```
food = []
```

### 在列表末尾添加项目

要在列表末尾添加内容，可以使用 append 函数：

```
food.append("ham")
print(food)
```

这两行代码的结果如下：

```
['ham']
```

现在，让我们再添加几个项目：

```
food.append("cheese")
food.append("ice cream")
print(food)
```

这将打印出以下列表：

```
['ham', 'cheese', 'ice cream']
```

### 从列表中删除项目

要从列表中删除项目，请使用 remove 方法：

```
food.remove("ham")
print(food)
```

具体来说，这会删除括号中列出的项目的第一个实例，从而产生以下输出：

```
['cheese', 'ice cream']
```

为了更具体地说明这个问题，请考虑添加以下代码段：

```
food.append("ice cream")
food.append("cheese")
food.append("ice cream")
food.append("cheese")
food.remove("ice cream")
print(food)
```

这将产生以下输出：

```
['cheese', 'ice cream', 'cheese', 'ice cream', 'cheese']
```

请注意，现在很明显，“冰淇淋”的第一个出现已被删除。

与字符串一样，我们可以以完全相同的方式对列表进行索引：

```
print(food[0])
print(food[1])
print(food[-1])
```

将产生以下输出：

```
cheese
ice cream
cheese
```

具体来说，非负索引从列表开头开始计数，因此我们首先打印了列表中的前两个项目，而负索引从列表末尾开始计数，因此最后一行打印出了列表的最后一个元素。

### 在列表中搜索项目

在大多数编程语言中，你需要在列表中逐个搜索项目。为此，我们必须知道列表的长度。在 Python 中，我们可以使用 len 函数来确定列表的长度，就像我们使用 len 函数来确定字符串的长度一样。要在 Python 中实现此策略，我们可以执行以下操作：

```
item = input("What food do you want to search for?\n")
for i in range(len(food)):
    if food[i] == item:
        print("Found", item, "!", sep="")
```

在这个特定的代码段中，每次在列表中找到项目的副本时，我们都会打印一条语句。我们很容易就可以设置一个标志来跟踪该项目，并且只发出一条打印语句，如下所示：

```
item = input("What food do you want to search for?\n")
flag = False
for i in range(len(food)):
    if food[i] == item:
        flag = True

if flag:
    print("Found ", item, "!", sep="")
else:
    print("Sorry, we did not find ", item, "..", sep="")
```

这里的一个优点是，我们始终只有一条包含我们关心的信息的打印语句。第一种技术可能不产生输出，或产生多个输出。两者都可以轻松调整以统计项目在列表中出现的次数。

然而，Python 为我们使这项任务更加容易。我们不必自己遍历列表中的所有项目运行 for 循环，而是可以使用 in 运算符，就像我们对字符串所做的那样：

```
item = input("What food do you want to search for?\n")
if item in food:
    print("Found ", item, "!", sep="")
else:
    print("Sorry, we did not find ", item, "..", sep="")
```

in 运算符允许我们检查某个项目是否在列表中。如果给定列表中存在对象的实例，则该表达式的值为真，否则为假。

同样，就像字符串一样，我们可以对列表进行切片：

```
allfood = ["ham", "turkey", "chicken", "pasta", "vegetables"]
meat = allfood[:3]
print(meat)
```

此代码段的结果如下：

```
['ham', 'turkey', 'chicken']
```

因此，基本上我们看到，我们在字符串上学到的许多操作也适用于列表。编程语言的设计倾向于让你一旦学习了一些一般规则和原则，就可以将这些规则和原则应用于新的但相似的情况。这使得学习编程语言比学习普通语言容易得多，而普通语言需要更多的记忆。

如果需要，我们可以将列表中的特定项目赋值为新项目。使用我们的列表 meat，我们可以执行以下操作：

```
meat[0] = 'beef'
print(meat)
```

这将产生以下输出：

```
['beef', 'turkey', 'chicken']
```

此外，我们可以按如下方式赋值切片：

```
meat[:2] = ['ham', 'beef', 'pork', 'lamb']
print(meat)
```

在这里，我们获取切片 [:2] 并用上面列出的内容替换它。由于我们用 4 个项目替换了 2 个项目，列表的长度增加了 2。此代码段的结果如下：

```
['ham', 'beef', 'pork', 'lamb', 'chicken']
```

### del 语句

我们还可以使用 del 语句删除列表中的项目或切片，如下所示：

```
>>> del meat[3]
>>> print(meat)
['ham', 'beef', 'pork', 'chicken']
>>> meat.append('fish')
>>> meat.append('lamb')
>>> print(meat)
['ham', 'beef', 'pork', 'chicken', 'fish', 'lamb']
>>> del meat[2:5]
>>> print(meat)
['ham', 'beef', 'lamb']
```

### sort 和 reverse 方法

Python 允许我们使用 sort 方法对列表进行排序。sort 方法可以在列表上调用，列表将根据其中项目的自然顺序进行排序：

```
>>> meat.sort()
>>> print(meat)
['beef', 'ham', 'lamb']
```

然后我们可以按如下方式反转此列表：

```
>>> meat.reverse()
>>> print(meat)
['lamb', 'ham', 'beef']
```

### 使用列表存储项目频率

存储一些数据的一种紧凑方式是作为频率图表。例如，如果我们询问人们每天看多少小时电视，自然会对数据进行分组，并记录每天看 0 小时电视的人数、每天看 1 小时电视的人数等等。考虑读取这些信息并将其存储在大小为 24 的列表中的问题，该列表从 0 索引到 23。我们假设没有人每天看 24 小时电视！

我们首先需要按如下方式初始化列表：

```
freq = []
for i in range(24):
    freq.append(0)
```

此时，我们表示尚未收集任何关于看电视的数据。

现在，我们将提示用户输入被调查的人数，然后读取这些人每人观看的小时数。

关键逻辑如下：

```
hrs = input("How many hours does person X watch?\n")
freq[hrs] = freq[hrs] + 1
```



关键在于，我们使用观看时长作为数组的索引。特别是，当我们读到某人每天观看一定小时数的电视时，我们只需将相应的计数器加 1。以下是完整的程序：

```
def main():
    freq = []
    for i in range(24):
        freq.append(0)

    numPeople = int(input("How many people were surveyed?\n"))

    for i in range(numPeople):
        hrs = int(input("How many hours did person "+str(i+1)+" watch?\n"))
        freq[hrs] = freq[hrs] + 1

    print("Hours\tNumber of People")
    for i in range(24):
        print(i, '\t', freq[i])

main()
```

## 使用列表存储字母频率

假设我们想要存储消息中每个字母出现的次数。为了简化任务，让我们假设所有字母都是字母表中的字母。显然，一个大小为 26 的频率列表应该能帮助我们。我们需要 26 个计数器，每个最初都设置为零。然后，对于消息中的每个字母，我们只需更新相应的计数器。最合理的做法是让索引 0 存储 a 的数量，索引 1 存储 b 的数量，依此类推。

在内部，字符以数字形式存储，称为它们的 Ascii 值。'a' 的 Ascii 值碰巧是 97，但无需记住这一点。之所以重要，是因为解决这个问题需要在字母及其对应的整数值（0 到 25，包含两端）之间来回转换。以下两个函数可帮助完成此任务：

给定一个字母，ord 函数将其转换为对应的 Ascii 值。

给定一个数字，chr 函数将 Ascii 值转换为对应的字符。

这段简短的 IDLE 会话记录应能说明这两个函数的工作原理：

```
>>> ord('a')
97
>>> ord('c')
99
>>> ord('j')
106
>>> chr(102)
'f'
>>> chr(97)
'a'
>>> chr(122)
'z'
```

你会注意到，每个小写字母的 Ascii 值按数值顺序排列，从 97 开始。大写字母也是如此，从 65 开始。这意味着，如果变量 ch 中存储了一个小写字母，则可以按如下方式将其转换为 0 到 25 之间的对应数字：

```
ord(ch) - ord('a')
```

同样，给定一个 0 到 25 之间的数字 num，可以按如下方式将其转换为相应的字符：

```
chr(num + ord('a'))
```

本质上，ord 和 chr 是逆函数。

在下面的程序中，我们将要求用户输入仅包含小写字母的句子，并打印出每个字母出现次数的频率图表：

```
def main():
    # Set up frequency list.
    freq = []
    for i in range(26):
        freq.append(0)

    sentence = input("Please enter a sentence.\n")

    # Go through each letter.
    for i in range(len(sentence)):
        # Screen for lower case letters only.
        if sentence[i] >= 'a' and sentence[i] <= 'z':
            num = ord(sentence[i]) - ord('a')
            freq[num] = freq[num] + 1

    # Print out the frequency chart.
    print("Letter\tFrequency")
    for i in range(len(freq)):
        print(chr(i+ord('a')),'\t',freq[i])

main()
```

## 4.3 集合

### 集合与列表的区别

列表可以多次存储相同的项目，而集合只存储每个项目的一份副本。集合是标准的数学对象，具有相关运算（并集、交集、差集和对称差集）。Python 实现了每个标准运算，而从头开始实现这些运算需要编写相当多的代码行。

### 使用集合的动机

考虑这样一个问题：列出托马斯先生英语课或埃尔南德斯女士数学课中的每个学生。有些学生可能同时在两个班级，但没有必要将这些学生列出两次。将两个列表合并为一个，其中任何出现在任一列表中的项目只保留一份副本，这一想法与取两个集合并集的数学概念相同，其中每个班级是一个集合。同样，创建同时在两个班级中的学生列表，与取两个集合的交集相同。列出托马斯先生班级中但不在埃尔南德斯女士班级中的每个学生，就是两个集合之间的差集。请注意，顺序在这里很重要，就像常规减法一样。最后，对称差集是恰好在两个班级中的一个学生的集合。在不同的上下文中，可能希望找到两个集合之间任何这四个集合运算的结果。

### 初始化集合

可以按如下方式创建一个空集合：

```
class1 = set()
```

这将 class1 创建为一个空集合。

可以按如下方式用元素初始化集合：

```
class2 = set(["alex", "bobby", "dave", "emily"])
```

### 向集合添加项目

可以按如下方式添加项目：

```
class1.add('bobby')
class1.add('cheryl')
```

注意：集合可以存储任何东西，而不仅仅是字符串。只是使用字符串集合来说明集合方法最简单。

### 标准集合运算

下表显示了集合的四个关键运算符。假设 s 和 t 是任意集合。

| 运算 | 表达式 |
|---|---|
| 并集 | `s | t` |
| 交集 | `s & t` |
| 差集 | `s - t` |
| 对称差集 | `s ^ t` |

使用上面的两个集合变量，可以按如下方式评估每个运算：

```
>>> class3 = class1 | class2
>>> class4 = class1 & class2
>>> class5 = class1 - class2
>>> class6 = class2 - class1
>>> class7 = class1 ^ class2
>>> print(class3)
{'cheryl', 'dave', 'alex', 'bobby', 'emily'}
>>> print(class4)
{'bobby'}
>>> print(class5)
{'cheryl'}
>>> print(class6)
{'dave', 'alex', 'emily'}
>>> print(class7)
{'cheryl', 'dave', 'alex', 'emily'}
```

这些示例说明，集合不保证以任何特定顺序存储其元素。

## 4.4 字典

### 查找能力

普通字典是用户输入某个值（一个单词），并接收某个答案/翻译（一个定义）的字典。一对列表或列表对可用于维护字典，但 Python 包含一种特殊的字典类型来简化这种查找能力。列表必须由基于 0 的整数索引，而字典则用单词或任何你希望用来索引的东西来索引！要检索项目，只需用其对应的键对其进行索引。

### 初始化字典

可以按如下方式创建一个空字典：

```
phonebook = {}
```

可以按如下方式创建带有条目的初始字典：

```
phonebook = {"Adam":5551234, "Carol":5559999}
```

因此，一般来说，每个项目之间用逗号分隔，在每个项目中，键（输入值）首先出现，后跟冒号，然后是它映射到的值（输出值）。

### 向字典添加条目

可以按如下方式添加条目：

```
phonebook["Dave"] = 5553456
```

### 访问值

要访问存储在字典中的值，只需用相应的键对字典进行索引：

```
name = input("Whose phone number do you want to look up?\n")
print(name,"'s number is ",phonebook[name], sep="")
```

例如，如果输入 Carol 作为姓名，将得到以下输出：

```
Carol's number is 5559999
```

### 无效键错误

如果尝试以下操作：

```
print(phonebook["Bob"])
```

将得到以下错误：

```
Traceback (most recent call last):
  File "<pyshell#42>", line 1, in <module>
    phonebook["Bob"]
KeyError: 'Bob'
```

因此，重要的是不要尝试访问不存在的字典条目。以下是一段代码，用于确保不会发生无效访问：

```
def main():
    phonebook = {"Adam":5551234, "Carol":5559999}
    name = input("Whose phone number do you want to look up?\n")
    if name in phonebook:
        print(name,"'s number is ",phonebook[name], sep="")
    else:
        print("Sorry, I do not have a number for ",name,".",
              sep="")
main()
```

这种错误类似于字符串和列表的索引越界错误。可以通过在使用索引（或在这种情况下，键）来访问字典之前检查它来避免此类错误。

需要注意的是，尽管在这个扩展示例中刚刚使用字典将姓名与电话号码关联起来，但可以使用字典将任何一种类型的对象与另一种类型的对象关联起来。

### 更改字典条目

这可以通过赋值运算符按预期完成：

```
phonebook["Adam"] = 5557654
```

当 Python 发现已经存在 "Adam" 的条目时，它将简单地用新值 5557654 替换旧的对应值 5551234。





## 删除字典条目

虽然在普通字典中删除单词通常意义不大，因为单词不会轻易不复存在，但在许多情况下，从字典中删除条目是有意义的。例如，如果我们不再与某人是朋友，我们可能希望从电话簿中删除他们的条目。我们可以使用 del 命令来完成此操作。我们在关键字 del 后面跟上字典名称，并指定要删除的条目。以下在 IDLE 中的跟踪演示了 del 命令的用法：

```
>>> phonebook = {'Adam':5551234, 'Carol':5559999}
>>> phonebook['Bob'] = 5556666
>>> phonebook
{'Bob': 5556666, 'Carol': 5559999, 'Adam': 5551234}
>>> phonebook['Adam'] = 5557654
>>> phonebook['Adam']
5557654
>>> del phonebook['Adam']
>>> phonebook
{'Bob': 5556666, 'Carol': 5559999}
```

## 4.5 从文件读取输入

### 动机

到目前为止，我们一直从键盘读取所有输入。但想象一下，如果你想读取 1000 个食物项目并将它们全部放入列表中！手动输入所有这些信息会非常乏味。其次，大量信息已经以各种文件类型的形式电子化存在。在本节中，我们将学习如何从标准文本文件读取信息。（注意：你可能使用的许多常见文件，例如 Word 文档或 Excel 电子表格，都不是文本文档。它们有自己复杂的文件格式。文本文件是你可以在简单的文本编辑器中创建的文件，只需输入普通按键，无需任何特殊功能，例如加粗文本、不同字体等。）

### 打开文件

要在 Python 中打开文件，你只需使用 open 函数。以下代码打开文件 numbers.txt 以供读取：

```
myFile = open("numbers.txt", "r")
```

需要注意的是，这只有在你要读取的文件与你的 Python 程序位于同一目录下时才有效。如果不是，则还需要在双引号内提供文件的完整路径。

文件打开后，Python 提供了两种读取文件内容的方式。第一种方法（也是大多数情况下会使用的方法）是逐行读取文件。读取单行的方法是 readline 方法。

假设文件 numbers.txt 的第一行有一个整数 n，表示文件中随后出现的值的数量。在此行之后，将有 n 行，每行一个数字。目前，让我们假设我们的目标只是将文件中的所有数字相加（第一行除外，因为它表示数字的数量）。

readline 函数返回存储整行内容的字符串。因此，为了真正读取文件第一行上的值，我们需要按如下方式调用两个函数：

```
numValues = int(myFile.readline())
```

Python 知道从哪里读取，是因为我们在之前初始化的文件对象 myFile 上调用了 readline 方法。这指示 Python 从指定文件读取一整行。由于这是文件打开后的第一次 readline 调用，它将读取文件的第一行。然后，我们将该字符串转换为整数，使用 int 函数。接着，它被存储在变量 numValues 中。

示例输入文件可能包含以下内容：

- 5
- 27
- 16
- 22
- 25
- 14

现在我们知道如何读取单独一行上的一个整数，我们可以适当地重复此任务来完成我们的程序，以便它将文件中的所有数字相加并将此数字打印到屏幕上：

```
def main():
    myFile = open("numbers.txt", "r")
    numValues = int(myFile.readline())

    sum = 0
    for i in range(numValues):
        num = int(myFile.readline())
        sum = sum + num
print("The total was ",sum,".",sep="")
myFile.close()
```

main()

运行此程序时，使用上面给出的示例文件作为 numbers.txt，我们得到以下输出：

总数为 104。

### 示例：从文件读取一行中包含多个项目

在前一个示例中，我们每行只能读取一个项目，因为我们被迫一次性读取整行。然而，在许多文本文件中，一行上包含多个项目。幸运的是，有一个字符串方法允许我们轻松读取一行中的多个信息，称为 split 方法。split 方法会将字符串“拆分”为单独的项目（每个项目必须由空格或制表符分隔），然后将所有项目以列表形式返回。

在尝试利用此功能的完整程序之前，让我们看看在 IDLE 解释器中输入的几行，以便我们可以理解 split 方法：

```
>>> sentence = "sally goes to the store."
>>> words = sentence.split()
>>> words
['sally', 'goes', 'to', 'the', 'store.']
>>> for i in range(len(words)):
...     print("word",i+1,"is",words[i])
...
word 1 is sally
word 2 is goes
word 3 is to
word 4 is the
word 5 is store.
>>>
```

因此，如果我们从文件中读取一行，其中包含多个项目，我们可以简单地拆分字符串并将内容存储到列表中。然后，我们可以逐个访问每个组件。我们需要担心的一个细节是，我们需要知道每个项目的类型，以便可以将其从字符串（即它在列表中存储的方式）转换为所需的任何类型。

让我们看看一个读取一行中包含多个信息的文件的程序：

考虑计算班级成绩的问题。通常，老师会有多个作业，每个作业占课程成绩的一定百分比。例如，如果作业占 20%，两次考试各占 25%，期末考试占 30%，而一名学生在这些作业中分别得了 90、80、100 和 85 分，我们可以按如下方式计算她的最终成绩：

```
.20*90+.25*80+.25*100+.30*85=85.95
```

基本上，我们将每个成绩（满分 100）乘以其相对权重，然后将结果相加。相对权重之和必须为 1（即课程成绩的 100%）。

在此问题中，我们假设一个班级有四名学生需要计算平均分。我们的输入文件将告诉我们每个成绩占多少百分比、班级中学生的人数以及每个学生的成绩。具体来说，输入文件格式如下：

输入文件的第一行有一个正整数 n，表示班级中的学生人数。输入文件的第二行将包含 4 个正实数，表示四个作业占课程成绩的比例。这些数字之间用空格分隔，并且每个数字保证加起来等于 1。接下来的 n 行，每行将包含 0 到 100 之间（含 0 和 100）的四个正整数，分别表示该学生四个作业的成绩。

考虑一个具有以下内容的输入文件：

```
5
.6 .1 .1 .2
100 50 70 80
85 90 90 90
78 100 100 100
83 0 100 95
99 92 45 88
```

此文件存储了五名学生的信息。第二个学生在第一个作业上得了 85%（占课程成绩的 60%），其余作业得了 90%。第三个学生在占班级成绩 60% 的作业上得了 75%，其余作业得了 100%，以此类推。

我们的任务是编写一个程序，打印出每个学生的课程平均分。输出应为每个学生包含一行，格式如下：

student #k: A

其中 k 是学生编号，从 1 开始，A 是他们在班级中的平均分。

让我们将任务分解为更小的部分：

- 1) 读取学生人数。
- 2) 读取每个作业的权重并存储到列表中（浮点数）。
- 3) 遍历每个学生
  - a) 读取所有成绩并存储到列表中（整数）。
  - b) 创建一个变量来存储他们的成绩并将其设置为零。
  - c) 遍历每个成绩：
    - i) 将此成绩乘以相应的权重并加到成绩中。
  - d) 打印出该学生的平均分。

为了此程序，我们将从文件 grades.txt 读取输入。现在我们已经规划了程序，让我们来看看它。

```
def main():

    myFile = open('grades.txt', 'r')

    # Read in the number of students and weights.
    numStudents = int(myFile.readline())
    weights = myFile.readline().split()

    # Go through each student.
    for i in range(numStudents):

        # Store their grades.
        allgrades = myFile.readline().split()

        # Add up each grade's contribution.
        grade = 0
        for j in range(len(weights)):
            grade = grade + float(weights[j])*int(allgrades[j])

        print("Student #",i+1,': "%.2f"%grade, sep="")

    myFile.close()

main()
```

请注意，由于列表存储的是字符串，我们必须将每个列表项分别转换为 float 或 int，以便正确执行所需的计算。





## 4.6 向文件写入

### 动机
虽然在 IDLE 窗口中查看滚动的信息通常已经足够，但有时将这些信息保存到文件中会更好。因此，在某些情况下，将程序处理的信息直接存储到文件中是可取的。输出文件的一个简单用例就是存储视频游戏的高分，例如。

### 打开和关闭文件

这与打开和关闭用于读取的文件非常、非常相似。唯一的区别在于打开步骤，你必须通过将 "w" 作为 open 函数的第二个参数来指示以写入模式打开文件：

```
outFile = open("results.txt", "w")
```

当以写入模式打开文件时，如果文件之前已存在，其内容将被清空，程序写入文件的任何内容都将放置在文件开头。本质上，以写入模式打开文件会擦除其先前的内容。

我们以与关闭输入文件完全相同的方式关闭输出文件：

```
outFile.close()
```

### 向文件写入

Python 通过提供一个将字符串写入文件的单一方法，使向文件写入保持简单：

```
file.write(<string>)
```

使用此方法的诀窍是每次只向文件提供一个字符串进行打印。还要意识到，虽然在 IDLE 屏幕打印之间会自动插入换行符，但它们不会在每个 write 方法之间插入到文件中。因此，程序员必须手动指示文件中打印的每个换行符。将各种项目写入文件的标准方法是频繁使用字符串连接（+）。这与我们为 input 方法获得不同提示的方式类似。

## 成绩示例扩展

我们将扩展成绩示例，使其将输出写入文件 "results.txt"。旧版本与这个版本之间的更改非常少：

```
def main():
    myFile = open("grades.txt", "r")
    outFile = open("results.txt", "w")

    # Read in the number of students and weights.
    numStudents = int(myFile.readline())
    weights = myFile.readline().split()

    # Go through each student.
    for i in range(numStudents):

        # Store their grades.
        allgrades = myFile.readline().split()

        # Add up each grade's contribution.
        grade = 0
        for j in range(len(weights)):
            grade = grade + float(weights[j])*int(allgrades[j])

        # Output the result.
        outFile.write("Student #"+str(i+1)+": %.2f\n" % grade)

    myFile.close()
    outFile.close()

main()
```

事实上，除了打开和关闭文件之外，关键更改是为 write 方法创建一个单字符串作为输入。最困难的部分是记得使用 str 函数将整数 (i+1) 转换为字符串。其他一切都与程序的先前版本相同。执行此程序时，假设 grades.txt 与 Python 程序本身位于同一目录中，results.txt 将出现在同一目录中并包含相应的内容。先前提供的输入文件对应的输出如下：

```
Student #1: 88.00
Student #2: 87.00
Student #3: 86.80
Student #4: 78.80
Student #5: 90.70
```

## 4.7 习题

- 1) 编写一个程序，提示用户输入两个字符串，并打印出匹配分数以指示单词的相似程度。如果两个字符串长度不同，则应打印分数 0。否则，如果两个字符串长度相同，则打印的分数应为相应位置相同的字符数。例如，"home" 和 "host" 之间的匹配分数应为 2，"paper" 和 "caper" 之间的匹配分数应为 4。

- 2) 编写一个程序，要求用户输入 10 个单词，并打印出字母顺序排在最前面的单词。

- 3) 编写一个模拟使用魔法八球的程序。你的程序应有一个预先编程的问题响应列表，存储在字符串列表中。要求用户输入一个问题，然后从你创建的列表中向用户呈现一个随机选择的响应。

- 4) 编写一个程序，读取包含测试分数的文本文件，并打印分数的直方图。文件格式如下：文件的第一行包含一个单个正整数 n，表示测试分数的数量。接下来的 n 行每行包含一个测试分数。这些测试分数中的每一个都将是小于或等于 100 的非负整数。直方图中应为文件中每个不同的测试分数设置一行，后跟每个该值的测试分数对应的一个星号。例如，如果文件中的测试分数为 55、80、95、95、95 和 98，则屏幕上的输出应如下所示：
55**
80**
95****
98*

- 5) 编写一个模拟，用户在其中收集棒球卡包。每个包包含一组 10 张卡片，每张卡片的编号从 1 到 100。在模拟中，让用户继续购买卡包，直到她收集齐所有 100 张不同的卡片。每组必须包含不同的卡片，但两组不同的卡包可能包含相同的卡片。

- 6) 生成一个包含小于 1000 且能被 15 整除的每个正整数的集合，以及第二个包含小于 1000 且能被 21 整除的每个正整数的集合。创建一个整数集合，该集合包含能被其中一个值、两个值或恰好一个值整除的整数。打印出这些结果集中的每一个的内容。

- 7) 编写一个允许用户添加电话簿条目、从电话簿中删除人员、更改条目的号码以及查找某人的电话号码的程序。加入适当的错误检查。

- 8) 编写一个程序，要求用户输入一组屏蔽词及其批准的替换词。（例如，"jerk" 可能会被替换为 "mean person"。）从用户处读取一个句子，并将修改后的句子写入屏幕，其中句子中的每个屏蔽词都被替换为批准的替换词。在给定示例中，句子 "he is such a jerk" 将被转换为 "he is such a mean person"。

- 9) 重写程序 #8，使其从文件 "censordictionary.txt" 读取屏蔽词和替换词列表，从输入文件 "message.txt" 读取要转换的句子，并将转换后的消息输出到文件 "safemessage.txt"。为所有三个文件创建适当的文件格式。

- 10) 以下问题摘自编程竞赛。该问题的输入应从文件 "dinum.in" 读取，输出应打印到屏幕。给出了确切的文件格式以及一些示例输入和对应的输出。

## 问题

UCF 有许多新的夏令营开始运营。随着新部门尝试开办自己的夏令营，消息传开说 UCF 已经有一个成立的计算机科学夏令营，即 BHCSI。其他夏令营需要的一种工具是为所有营员创建身份识别号码的工具。这些夏令营已委托 Arup 创建一个计算机程序，以自动分配身份识别号码的过程。Arup 自然决定，这将是他 BHCSI 学员的一个绝佳练习。对于每个涉及的夏令营，身份识别号码将按照学生报名参加夏令营的顺序分配。每个夏令营都有一个用于开始其学生身份识别号码的最小编号。每个后续编号将通过在先前分配的编号上加 11 生成，以便每个编号彼此之间间隔足够。分配完所有身份识别号码后，你的程序需要打印一个按字母顺序排列的每个学生及其身份识别号码的列表。

## 输入

输入文件的第一行将包含一个单个整数 n，表示正在为其分配身份识别号码的夏令营数量。对于每个夏令营，输入的第一行将包含整数 k (0 < k < 520)，表示该夏令营的学生人数。每个夏令营输入的第二行将包含一个单个正整数 minID，表示该夏令营所有学生的最小身份识别号码。（这是将分配给第一个报名参加夏令营的学生的号码。）接下来的


接下来的 k 行每行将包含一个仅由 1 到 19 个大写字母组成的单个姓名。这些姓名是班上所有学生的姓名，按他们报名参加夏令营的顺序排列。单个夏令营中的姓名保证唯一。

## 输出

对于每个夏令营，第一行将采用以下格式：

夏令营 #m:

其中 m 是夏令营的编号，从 1 开始。

以下 k 行应按字母顺序列出夏令营中的每个学生及其编号，中间用空格分隔。

每个夏令营的输出之间插入一个空行。

## 示例输入

```
2
8
2000
SARAH
LISA
ARUP
DAN
JOHN
ALEX
CONNER
BRIAN
10
100001
JACK
ISABELLA
HAROLD
GARY
FRAN
EMILY
DANIELLE
CAROL
BOB
ADAM
```

## 示例输出

```
Summer camp #1:
ALEX 2055
ARUP 2022
BRIAN 2077
CONNER 2066
DAN 2033
JOHN 2044
LISA 2011
SARAH 2000
```

```
Summer camp #2:
ADAM 100100
BOB 100089
CAROL 100078
DANIELLE 100067
EMILY 100056
FRAN 100045
GARY 100034
HAROLD 100023
ISABELLA 100012
JACK 100001
```

# C 语言概览

### 非常简要的概览

大多数入门编程书籍在第一章中会对计算机和计算机科学做非常广泛的概述。然而，在本书中，我们将采取不同的方法。我们的主要目标是学习 C 编程语言的语法，以及如何使用 C 解决表述清晰的问题。由于计算机无处不在，大多数大学生对硬件与软件的区别以及通常连接到个人计算机的各种外围设备都有初步了解。本简介将仅解释编写 C 程序所需要知道的内容。

从本质上讲，计算机处理许多简单的指令（每秒多达数百万条）。当这些简单的指令按适当的顺序排列时，就会出现相当复杂的行为。你玩过的任何视频游戏、使用过的任何文字处理程序或网页浏览器，都可以分解为数百万条执行基本算术并将数字从一个位置复制到另一个位置的简单指令。最终，计算机直接理解的这些简单指令是用 0 和 1 编码的，这是一种对任何人类来说都非常、非常难以学习的语言。

相反，已经开发出了许多计算机编程语言。这些语言（例如由 Dennis Ritchie 于 1972 年创建的 C 语言）包含人类更容易理解的命令和语法。但是，计算机语言在其原始格式中对计算机来说是无用的，因为计算机只理解其本机 **语言** 0 和 1。因此，创建计算机语言的人必须编写一个程序，将其计算机语言翻译成计算机理解的 0 和 1。这种翻译程序有一个特殊的名称：**编译器**。

因此，编写创建计算机应用程序（可运行的程序）的计算机程序的基本思想如下：

- (1) 在计算机编程语言（例如 C）中编写一组有序的指令。
- (2) 使用 C 编译器将这些指令翻译成计算机的本机语言。
- (3) 运行/执行计算机理解的这组新指令。

虽然你可以在普通文本文件中编写计算机程序，但大多数计算机程序员使用称为集成开发环境（IDE）的软件包。这些 IDE 为程序员提供一个用于编写程序的友好图形窗口、许多用户友好的下拉菜单以及许多出色的编程功能。重要的是要理解，IDE 与编译器 是两个独立的计算机程序。前者仅为程序员提供一个良好的编程环境，而后者则执行翻译到计算机本机语言的实际工作。翻译可以在没有 IDE 的友好用户界面的情况下完成，并且可以拥有一个没有将代码翻译成机器本机语言功能的 IDE。

为了简化事情，大多数可下载的 IDE 会提供除了 IDE 之外下载编译器的简单说明，或者只需让用户按一个按钮来下载两者。只要用户正确下载了 IDE 与编译器，大多数 IDE 都提供一个单一按钮来调用编译器，将其程序翻译成计算机可以理解的文件。

我们通常创建带有扩展名的文件。例如，为了表示文档使用 2007 年 Word 格式，我们在文件名中添加扩展名 .docx。我们使用 .c 扩展名来指定 C 程序。编译器将 .c 文件“翻译”成 .exe 文件，也称为可执行文件。可执行文件是计算机可以直接运行的文件，因为它们是用计算机的本机语言编写的。

因此，开发过程的高度简化版本包括在 IDE 中创建一个新的 .c 文件，保存它，编译它，然后运行编译器创建的可执行文件。如果你的程序中有语法错误，即你没有遵循 C 语言的规则，那么编译器会大致提示你这些错误的位置。你必须修复这些错误，编译器才会创建相应的可执行文件。与英语不同，在英语中我们仍然能理解语法不正确的句子，编译器根本无法翻译不遵循 C 语言所有语法规则的文件。

## 第一个 C 程序

大多数入门 C 书籍都以一个仅打印“Hello World！”的程序开始。让我们来看看该程序的一个略作修改的版本：

```
// Arup Guha
// 11/22/2010
// My Very First C Program!

#include <stdio.h>

int main() {
    printf("I love C programming!!!\n");
    return 0;
}
```

当我们编译此程序并运行可执行文件时，屏幕上将打印以下内容：

```
I love C programming!!!
```

现在，让我们将此程序分解为不同的组成部分，简要分析每一个。我们在这里只会给出简要的解释，在本书后面研究更复杂的程序时再添加细节。虽然这令人沮丧，但在初学时，更容易接受 C 语言的某些特性而不完全理解它们。然后，随着你学习更多特性，可以给出更好的解释，说明你当前使用的特性为何以这种方式工作。

### 注释

本程序的前三行是头注释的一部分。表示注释的一种方法是将两个正斜杠紧挨着放在一起（中间不带空格）。该行之后的所有字符都是注释的一部分。以下是我们程序中的注释：

```
// Arup Guha
// 11/22/2010
// My Very First C Program!
```

虽然编译器会忽略所有注释，但注释的作用是告知读取文件的人关于其中包含的程序的信息。特别是，头注释会告知读者谁编写了该程序、何时编写的，并简要说明程序的功能。根据程序是为班级还是公司编写，头注释中可能还会包含其他一般信息。

当我们查看更长的程序时，会看到注释散布在整个程序中，而不仅仅是文件顶部。

### 预处理器指令

以下预处理器指令将包含在我们几乎所有的程序中：

```
#include <stdio.h>
```

简单来说，预处理器指令是在程序编译之前出现的指令。#include 是一种特定的预处理器指令，允许程序员使用存储在标准 C 编译器随附库中的预先编写的 C 函数。不同的库有不同的名称，stdio.h 是标准输入/输出库的名称。（所有库都有始终以 .h 结尾的头文件。）包含 stdio.h 允许我们使用即将讨论的 printf 和 scanf 函数。




## 函数 main

每个 C 程序都需要一个名为 main 的函数才能执行任何操作。它标志着程序的开始。大多数简单的 C 程序只包含一个函数：main。函数有更通用的规则，但函数 main 始终如下开始：

```
int main() {

```

第一个单词 int 指的是函数的返回类型。函数名紧跟在返回类型之后，中间用空格分隔。两个括号表明 main 是一个函数，而不是变量。最后，左花括号表示函数 main 的开始。也可以将此左花括号放在下一行的最左侧：

```
int main() {

```

## 函数 printf

函数 printf 定义在 stdio.h 库中。它允许你将信息打印到屏幕上。在最简单的用法中，你输入 printf 后跟括号。在括号内，你放置所谓的字符串字面量。字符串字面量是由起始和结束双引号表示的字符序列。这些引号内的任何内容都会被原样打印，只有少数例外。以下是我们程序中的一行：

```
printf("I love C programming!!!\n");
```

双引号之间看起来有点奇怪的只有反斜杠及其后面的 n。实际上，这两个字符共同代表一个特殊字符的代码，称为换行符。换行符的作用是将光标（指示未来打印位置）移动到下一行，左对齐。因此，如果在这条语句后跟另一个 printf，第二个 printf 的内容将出现在下一行

```
I love C programming!!!
```

而不是出现在它的右侧。

## 返回值

函数有时会返回值。由于函数 main 表示它将返回一个 int，因此该函数必须返回某个整数。目前，只需始终在函数 main 的末尾复制以下行：

```
return 0;
```

基本上，这表示程序已成功完成。在这行之后，我们有一个右花括号来表示 main 的结束。这也标志着程序的结束。

## 目前自动“复制”的内容

一般来说，上面程序中的以下部分将成为你所有未来程序的一部分，因此，在所有这些原因完全清楚之前，现在最好简单地记住这些片段（或至少能够查找这些行），以备将来程序使用：

```
// Header Comment

#include <stdio.h>

int main() {
    // Put substantive part of your program here.

    return 0;
}
```

## C 的基本组件

## 6.1 变量

#### 数据类型

如前所述，最复杂的计算机程序只是存储数据，对该数据进行简单的算术和逻辑计算，然后更改存储数据的值。然而，与人类不同，计算机必须以标准且无歧义的方式存储数据。C 语言原生的原始数据类型有助于这种标准化。特别是，为了在 C 计算机程序中存储数据，你必须将其存储在 C 提供的原始数据类型之一中。在这些数据类型中，你最常用的是：

int, char, float, double

类型指定将存储什么样的信息。

例如，int 存储 -2^31 到 2^31 - 1 之间的整数。通常，大多数应用程序不会计算此范围之外的整数，因此此类型足以满足我们的目的。然而，必须注意的是，对于超过 10 位的非常大的整数计算，int 无法准确存储数据：

char 存储单个字符。字符包括键盘上的任何键，以及一些不一定可打印的“特殊”字符。所有字符在计算机内部都存储为 0 到 255 之间的整数。字符的数值称为其 ASCII 值。我们稍后会详细讨论这些。字符串（我们经常使用）从技术上讲不是原始数据类型，而是由多个 char 变量组成的序列。

float 和 double 类型以不同精度存储小数。具体来说，每种都以科学计数法存储一个数字，存储尾数和指数。因此，float 和 double 可以存储非常大或非常小的值，但只精确到几位小数。特别是，float 存储小数精度约为 6 位，而 double 存储小数精度约为 13 位。

#### 如何在程序中使用变量

要在程序中使用变量，必须首先声明变量。在程序中只应声明一次变量，即使可以多次使用它。以下是变量声明的示例：

```
int feet_in_mile;
```

执行此行后，计算机为整数变量分配空间。给该空间的名称是 `feet_in_mile`。这称为变量的标识符。

在我们的示例中，该语句的效果可以直观地表示如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_146_0.png)

这张图是执行上述代码行后计算机内部发生情况的模型。能够逐行跟踪计算机程序（也称为跟踪）是程序员的关键能力。保持计算机内部发生情况的可视化表示/模型，极大地帮助程序员进行跟踪。在本书中，每执行一步时，都会使用类似这样的图片来说明计算机内存中（大约）发生的情况。

基于这行代码，变量（方框）可以存储任何值。我们可以在下一行按如下方式初始化变量：

```
feet_in_mile = 0;
```

这告诉计算机取 = 右侧的值并将其存储在 = 左侧的变量中。此语句是赋值语句的示例，将在稍后详细讨论。与打印语句一样，赋值语句以分号结束。

执行此语句后的图片如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_146_1.png)

声明变量后，通常应初始化变量的值。这两个组件被分为两个步骤，以说明各自完成的任务，但这两件事可以在一步中完成，如下所示：

```
int feet_in_mile = 0;
```

一旦变量有了值，就可以在用于计算目的的语句中使用它。在我们检查有效标识符的规则、赋值语句以及如何打印变量值之后，我们将准备好查看第二个示例程序。

#### 有效标识符的规则

有效标识符（即可以分配给变量的名称）的规则如下：

- 1) 必须由字母、数字和/或下划线组成。
- 2) 第一个字符必须是字母或下划线。
- 3) 标识符区分大小写。因此，标识符 RATE 与标识符 rate 不同。
- 4) 不得是关键字。关键字是 C 语言中保留的具有特殊含义的单词。以下是一些关键字示例：char, int, float, return, 和 switch。以下是 C 中关键字的完整列表：

| auto | do | goto | return | typedef | _Complex* |
|------|----|------|--------|---------|-----------|
| break | double | if | short | union | _Imaginary* |
| case | else | inline* | signed | unsigned | |
| char | enum | int | sizeof | void | |
| const | extern | long | static | volatile | |
| continue | float | register | struct | while | |
| default | for | restrict* | switch | _Bool* | |

* 表示这些是 C99 中新增的关键字。其余的也是之前版本 C 中的关键字。（注：此列表摘自 K. N. King 所著《C Programming: A Modern Approach, Second Edition》第 26 页。此外，旧关键字可以通过以下链接验证：

http://www.itee.uq.edu.au/~comp2303/Lecs_C_ref/C/SYNTAX/keywords.html）

- 5) 虽然这不是一条规则，但良好的编程实践是选择指明变量功能的变量名。

## 6.2 赋值语句

#### 语法

从定义上讲，变量必须具有可变性。变量在 C 程序中改变值的一种方式是通过赋值语句。以下是几个变量声明后跟一个赋值语句的示例：

```
int dimes = 8;
int nickels = 6;
int totalcents;
totalcents = 10*dimes + 5*nickels; // Assignment statement
```

赋值语句的一般语法如下：

```
<var> = <expression>;
```

左侧变量的类型和右侧表达式的类型必须兼容。在上面的示例中，两者的类型都是 int。表达式的复杂度从单个数字（如 0）到包含许多变量、常量和算术表达式的任意复杂表达式（如 b*b - 4*a*c）不等。





## 赋值语句的求值方式

赋值语句的执行顺序如下：

- 1) 使用表达式中变量的当前值来确定右侧算术表达式的值。注意：该表达式中也可能包含常量。
- 2) 然后将此值存储在左侧的变量中。

在最后一条赋值语句之前，我们内存中的图景如下：

| dimes | nickels | totalcents |
|---|---|---|
| 8 | 6 | |

现在，此时我们必须求值赋值语句右侧的表达式，即：

```
10*dimes + 5*nickels
```

由于 dimes 当前等于 8，nickels 等于 6，我们必须求值表达式：

```
10*8 + 5*6
```

该表达式等于 80 + 30，使用标准运算顺序（将在稍后介绍），结果为 110。

然后，我们将右侧变量 totalcents 的值更改为该值 110。执行此最后一条赋值语句后，我们的图景如下：

| dimes | nickels | totalcents |
|---|---|---|
| 8 | 6 | 110 |

## 自增语句

现在，让我们再看一个包含赋值语句的示例：

```
int age;
age = 20;
age = age + 1;
```

第一条语句后的内存图景如下：

| age |
|---|
| |

第二条语句给 age 赋值：

| age |
|---|
| 20 |

最后一条语句在数学上看起来令人困惑，但在 C 语言中却非常合理。它被称为自增语句。在当前时刻，age 为 20，因此表达式 age + 1 与 20 + 1 相同，求值结果为 21。然后，我们只需将左侧变量（age）的值更改为 21。我们的最终图景如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_149_0.png)

请注意，值 20 不再存储在任何地方。

## 6.3 打印变量和表达式的值

### 类型的百分号代码

在我们的第一个程序中，我们只打印直接输入的字符。例如，如果我们想打印上一个示例中变量 age 的值，以下代码：

```
int age;
age = 20;
age = age + 1;
printf("age");
```

将原样打印出单词“age”，而不是打印数字 21。

为了在 C 语言中打印变量的值，我们只需使用与变量类型对应的格式代码。%d 是 int 类型的格式代码。以下是最常见格式代码的表格：

| 类型 | 格式代码 |
| :--- | :--- |
| int | %d |
| char | %c |
| float | %f |
| double | %lf（用于 printf，%f 也可用） |

### 打印单个变量的值

要使用这些代码，我们像平常一样创建 printf，但在希望打印变量值的位置，放入其对应的百分号代码。但是，这并未告诉计算机打印哪个变量或表达式。我们通过关闭双引号，然后加上逗号，再加上要打印的变量或表达式来实现这一点。要完成语句，必须添加右括号和分号。以下是仅打印变量 age 值的 printf：

```
printf("%d", age);
```

以下是一个更友好的打印，在较大的打印中输出 age 的值：

```
printf("She is %d years old.\n", age);
```

假设此代码行紧随之前给出的前三行代码，其输出为：

她 21 岁。

### 在一个 printf 中打印多个表达式的值

一般来说，可以用这种方式打印任何表达式的值，而不仅仅是简单变量。此外，可以在单个 printf 中打印多个表达式的值。

请参考以下示例，它正是这样做的：

```
int age_jane, age_john;
age_jane = 21;
age_john = age_jane - 2;
printf("Jane is %d, John is %d, together they are %d.\n",
       age_jane, age_john, age_jane+age_john);
```

在此示例中，第二行代码后的图景如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_150_0.png)

第三行代码后，我们计算 age_jane - 2，即 21 - 2，或 19，并将 age_john 设为此值，此时：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_150_1.png)

最后，打印时，结果为：

简 21 岁，约翰 19 岁，两人合计 40 岁。

请注意，每个百分号代码对应控制字符串之后按顺序包含的每个表达式。（注：双引号中的项目称为控制字符串。）每个表达式的类型必须与相应百分号代码指示的类型匹配，这一点非常重要。如果这些类型不匹配，计算机将错误地解释存储的信息，并且很可能会显示错误的值。最后请注意，逗号（双引号内的逗号除外）分隔了 printf 函数的每个参数。printf 的参数是 printf 用于完成其任务的不同信息片段。上面最后一条打印语句有四个参数：双引号中的控制字符串、表达式 age_jane、表达式 age_john 和表达式 age_jane+age_john。

现在我们有足够的工具来构建一个新程序。

## 6.4 第二个示例程序 – 英尺到英里转换

### 程序

```
// Arup Guha
// My Second C Program
// 8/26/04
// Computes the number of feet in a mile

#include <stdio.h>

int main(void) {
    int feet_in_mile, yards_in_mile;
    int feet_in_yard;

    // Initialize variables.
    yards_in_mile = 1760;
    feet_in_yard = 3;

    // Calculate result and output answer.
    feet_in_mile = yards_in_mile*feet_in_yard;
    printf("Mile = %d Feet.\n", feet_in_mile);
    return 0;
}
```

### 程序说明

程序的前两行声明了 main 函数的所有变量。在这两行之后，我们的图景如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_152_0.png)

接下来的两行是赋值语句，用于初始化变量 yards_in_mile 和 feet_in_yard。执行这两行后的图景如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_152_1.png)

然后，我们求值表达式：

```
yards_in_mile*feet_in_yard
```

该表达式求值为 1760*3，使用各自变量的当前值。简化此数值表达式得到 5280。最后，此值存储在 feet_in_mile 中。

此步骤后的图景如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_152_2.png)

运行此行的最终结果是以下输出：

```
Mile = 5280 Feet.
```

### 执行顺序和变量初始化的重要性

当 C 程序执行时，main 中的所有语句都按编写顺序执行。重新排序相同的语句可能会导致程序行为的差异，就像重新排序烹饪步骤会对你制作的饼干产生不利影响一样。例如，想象把一个空锅放进烤箱，烘烤锅 15 分钟，把锅从烤箱中取出，然后才往锅里放入一些鸡蛋、面粉和糖。最终产品将与你母亲过去制作的饼干不太相似。同样的理念适用于计算机程序。如果算术表达式的组件尚未设置为适当值，你就无法正确求值该表达式。

请参考以下示例，它只是重新排序了前一个程序中的语句：

```
#include <stdio.h>

int main(void) {
    int feet_in_mile, yards_in_mile;
    int feet_in_yard;

    feet_in_mile = yards_in_mile*feet_in_yard;

    yards_in_mile = 1760;
    feet_in_yard = 3;

    printf("Mile = %d Feet.\n", feet_in_mile);
    return 0;
}
```

从图形上看，前两行后我们有以下内容（与前一个程序一样）：

| feet_in_mile | yards_in_mile | feet_in_yard |
| :---: | :---: | :---: |
| | | |

接下来到达赋值语句时，我们被要求求值表达式

```
yards_in_mile*feet_in_yard
```

不幸的是，这两个变量都没有明确定义的值。理论上，它们可能等于 -2^31 到 2^31 - 1 之间的任何值。正如你所想象的，将两个随机值相乘会得到另一个随机值。然后，这个随机值被赋给变量 feet_in_mile。例如，如果这些随机值分别为 21 和 15（顺便说一句，这种情况极不可能），那么在这条语句结束时，我们的图景将如下所示：

| feet_in_mile | yards_in_mile | feet_in_yard |
| :---: | :---: | :---: |
| 315 | 21 | 15 |

在这条语句之后，我们执行接下来的两条语句：

```
yards_in_mile = 1760;
feet_in_yard = 3;
```

这将把我们的图景更改如下：

| feet_in_mile | yards_in_mile | feet_in_yard |
| :---: | :---: | :---: |
| 315 | 1760 | 3 |



请注意，交换这两条语句的顺序不会影响该程序的最终结果。我们本可以在原程序中交换这两条语句，并仍然得到正确的结果。这突出了这样一个概念：某些语句集的顺序至关重要，而另一些语句集的顺序则并非如此。特别是，这两条语句互不依赖，而第三条语句（`feet_in_mile = yards_in_mile*feet_in_yard;`）依赖于另外两条。

此场景中最后一行产生的输出为：

Mile = 315 Feet.

通常，正如本例所示，初始化变量（在已知其初始值时）是一种良好的做法。原因在于，在初始化变量之前，其中可能存储任何随机值。通过初始化变量，你可以确切地知道该变量在程序中任何一点的求值结果。

在本程序的原始版本中，我们先声明变量，然后再初始化它们。如`feet_in_mile`示例所示，这两个步骤可以合并为一步。因此，原程序中的以下行：

```
int feet_in_mile, yards_in_mile;
int feet_in_yard;
yards_in_mile = 1760;
feet_in_yard = 3;
```

可以替换为

```
int feet_in_mile, yards_in_mile=1760;
int feet_in_yard=3;
```

如果进行此替换，程序员出现本例中所示错误的可能性会更小。

## 6.5 常量的使用

### 如何定义常量

“变量”一词暗示了可变性。然而，大多数人都会同意，一码中的英尺数在短期内不会改变。事实上，这个量确实是一个常量，即不会改变的量。为了使代码更易读，并防止常量值在程序运行过程中发生变化，C语言通过预处理器指令 #define 提供了定义常量的功能。以下是如何使用该指令来定义一码中的英尺数和一英里中的码数：

```
#define YARDS_IN_MILE 1760
#define FEET_IN_YARD 3
```

### #define 的工作原理

从字面上看，#define 的作用是在将程序发送给编译器之前，将常量名称的每个出现替换为其后面的常量值，即查找并替换。你永远无法直观地看到替换了这些值的程序，但这确实是编译器接收到的内容。顺便提一下，初学者在定义常量时常见的错误是在不应该加分号的地方加了分号：

```
#define YARDS_IN_MILE 1760;
#define FEET_IN_YARD 3;
```

在许多情况下，这个额外的字符可能会阻止程序编译。请想象一下表达式

```
YARDS_IN_MILE*FEET_IN_YARD
```

使用上面错误的定义，这将被翻译为

```
1760;*3;
```

这在语法上是不正确的。

你还会注意到，常量标识符名称全部大写。虽然这不是强制性的，但这是大多数程序员遵循的标准惯例。如果你遵循此惯例，那么在浏览长程序时，很容易看出哪些标识符指的是变量，哪些指的是常量。

### 为何使用常量

以下是在程序中使用常量而非直接使用字面量（如 3）或将值存储在变量中的原因列表：

- 1) 理解 FEET_IN_YARD 的含义比理解 3 更容易，因为 3 可能指代许多不同的概念。
- 2) 你可以保证常量的值在整个程序运行过程中不会改变，而变量可能会改变，如果程序员不够小心的话。
- 3) 如果出于某种原因，常量在程序执行之间发生了变化，你可以在程序顶部的单个位置更改其值。这种情况的一个例子是编写一个棋盘大小为 8x8 的跳棋程序，然后想看看如果棋盘大小为 10x10，游戏会是什么样子。

在 C99 中，关键字 const 也可用于声明常量。语法略有不同，因为它包含常量的类型、用于赋值的等号和分号。以下是一个示例：

`const double PI = 3.14159;`

## 6.6 从用户读取输入：scanf

### 如何使用 scanf

我们已经讨论了如何将格式化信息打印到屏幕上，但除非我们能从用户处读取信息，否则这并不十分有用。一旦我们能够获取用户输入，我们编写的程序就可以根据用户的特定信息做出反应，而不是始终做完全相同的事情。

当你从键盘读取信息时，必须将其读入变量。具体来说，你必须将其读入变量的地址。（这就是变量在内存中存储的位置。）

为此，你必须指定正在读取的信息类型，以及要将信息读入的变量名。例如，以下行将读取一个整数到变量 number 中（假设它已声明为 int）：

```
scanf( "%d", &number);
```

number 前面的 & 表示“地址”。这只是说将用户输入的任何内容存储到 number 所在的内存地址中。省略 & 很可能会导致程序崩溃!!!

你也可以一次读取多个信息。以下行将出生月份和日期读取到整数变量 month 和 day 中，假设它们已声明。

```
scanf( "%d%d", &month, &day);
```

当用户输入这些信息时，他们必须用空格分隔输入内容。让我们使用能够从用户读取信息的附加功能来编辑我们的第二个程序：

### 编辑后的第二个程序

```
// Arup Guha
// My Second C Program, edited
// 9/2/03
// Computes the number of feet user ran.
```

```c
#include <stdio.h>

#define YARDS_IN_MILE	1760
#define FEET_IN_YARD	3

int main(void) {
    // Initialize necessary variables.
    int feet_in_mile, num_miles;
    feet_in_mile = YARDS_IN_MILE*FEET_IN_YARD;

    // Prompt for and read in the user input.
    printf("How many miles did you run?\n");
    scanf("%d", &num_miles);

    // Calculate and print out the miles ran.
    printf("You ran %d feet.\n",
           feet_in_mile*num_miles);

    return 0;
}
```

该程序运行和之前一样，计算变量 feet_in_mile。此第二行代码后的图像如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_157_0.png)

因此，num_miles 当前未初始化。

现在，用户将看到一条提示消息，要求输入他们跑了多少英里。

scanf 语句将等待，直到用户输入一些信息并按下回车。完成此操作后，用户输入的值将存储在变量 num_miles 中。

注意：如果用户没有输入正确类型的信息，scanf 的行为可能不符合预期。一个好的练习是尝试运行一个期望整数输入的程序，但实际上输入一个浮点数或字符串，看看会发生什么。

假设用户输入了 3，现在我们的图像如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_157_1.png)

在最后的 printf 语句中，将打印出一个整数。请注意，尽管我们没有变量来存储用户跑的总英尺数，但我们仍然可以将该信息显示到屏幕上，因为我们被允许打印任何表达式的值。

此次程序运行的最终输出将是：

You ran 15840 feet.

## 6.7 输出格式问题

### 输出中错误百分号代码的影响

现在，请考虑下面的程序，它在单个 printf 语句中打印多个表达式的值。（注意：time 是 double，rate 是 int，且 rate*time 是 double。）

```
// Arup Guha
// 2/15/2010
// Calculates the total distance the user ran.
#include <stdio.h>

int main(void) {
    // Declare necessary variables.
    int rate;
    double time;

    // Prompt for and read in the user input.
    printf("How fast(mph) did you run?\n");
    scanf("%d", &rate);
    printf("How many hours did you run?\n");
    scanf("%lf", &time);

    // Print out the distance ran.
    printf("You ran %lf hours at %d mph for %lf miles.\n",
           time, rate, rate*time);

    return 0;
}
```

如果使用了错误的代码，输出是不可预测的!!! 另外，如果代码的顺序不正确，输出也是不可预测的。





如果我们将前一个程序中的最后一个 printf 改为这样：
```
printf("You ran %f hours at %f mph for %d miles.\n",
 time, rate, rate*time);
```

并且我们输入 6 作为速度，2 作为跑步的小时数，产生的输出是：
You ran 2.000000 hours at 0.000000 mph for 1076363264 miles.

由于小时使用了正确的百分码，因此打印准确。但是，最后两个值打印不正确，因为两者都使用了错误的百分码。如本示例所示，使用错误的百分码可能会产生非常不准确的值。如果你看到极大或意外的值，那么要么某个变量未初始化，要么你在某个地方使用了错误的百分码。（注意：如果你在自己的计算机上运行此示例，mph 和 miles 可能会打印出不同的值。）

## 格式化浮点数和双精度浮点数的输出

有许多工具可以使 printf 生成的输出看起来整洁有序。我们不会列出这些选项的完整列表，而只考虑如何将 float 或 double 打印到指定的小数位数。不要使用常规的格式说明符 %f 或 %lf，而是在百分号和第一个字母之间放置一个小数点，后跟您希望打印的小数位数，如下所示：

- %.2f 或 %.2f（用于两位小数）。

对百分码的这些调整会自动适当地对输出进行四舍五入。例如，以下语句的输出：

```
printf("2.45499 rounded is %.2f.\n", 2.45499);
printf("2.455 rounded is %.2f.\n", 2.455);
```

是
2.45499 rounded is 2.45.
2.455 rounded is 2.46.

## 转义序列

在第一章中，提到了一个特殊字符，即换行符。为了打印它，使用反斜杠来指示特殊字符，后跟字符 n。以下是几种特殊字符的代码，称为转义序列：

| 字符 | 转义序列 |
|---|---|
| 警报（铃声） | `\a` |
| 退格 | `\b` |
| 反斜杠 | `\\` |
| 新行 | `\n` |
| 制表符 | `\t` |

例如，以下语句的输出

```
printf("Roses are red\b,\nViolets are blue,\n\tHow are you?");
```

是

```
Roses are red,
Violets are blue,
	How are you?
```

第一个转义序列是 \b，它将光标向后移动一个位置。然后逗号会覆盖这个位置。第二个转义序列 \n 将光标移动到第二行，单词 "Violets" 将打印在那里。在随后的 \n 转义序列之后，\t 将光标向前移动到行上的第 9 列。（制表符始终将光标移动到列表 1、9、17、25 等中的下一个可用列。该列表是 8 的倍数加 1。）制表符有助于使文本输出中的图表整齐对齐。最后，如果需要打印反斜杠，一个是不够的，因为它表示一个转义序列。因此，需要第二个反斜杠。

## 6.8 C 中的算术表达式

### 简介

算术表达式由数值常量、算术运算符和数值变量组成。求值时，它们会简化为一个单一值。以下是一个没有变量的算术表达式示例：

```
3.14*10*10
```

该表达式的值为 314，即半径为 10 的圆的近似面积。同样，表达式

```
3.14*radius*radius
```

如果变量 radius 存储的值为 10，其值也将为 314。

您应该对数学课中学习的运算符 +、-、* 和 / 相当熟悉。考虑求值以下表达式：

```
3 + 7 - 12
6*4/8
10* (12 - 4)
```

这三个表达式的值分别为 -2、3 和 80。

请注意，最后一个表达式中的括号有助于确定求值顺序。对于前两个没有括号的表达式，您只需从左到右求值。

### 运算顺序

但是，计算机并不总是从左到右求值表达式。考虑以下表达式：

```
3 + 4*5
```

如果从左到右求值，这将等于 (3+4)*5 = 35

但是，乘法和除法的优先级高于加法和减法，就像您在之前的数学课中学到的那样。这意味着，在算术表达式中，您应该先从左到右扫描一遍，只执行乘法和除法。完成此操作后，您应该再次从左到右处理表达式，执行所有加法和减法。因此，3+4*5 首先求值为 3+20，然后求值为 23。

考虑这个表达式：

```
3 + 4*5 - 6/3*4/8 + 2*6 - 4*3*2
```

首先扫描一遍并执行所有乘法和除法：

```
3 + 20 - 1 + 12 - 24
```

现在，从左到右执行所有加法和减法：

```
10
```

如果您不希望以这种方式求值表达式，可以简单地添加括号（具有最高优先级）来指示哪些计算应首先执行。（这就是我们在 10* (12 - 4) 中首先计算语法的方式。）

目前，我们的优先级图表有三个级别：首先是括号，其次是乘法和除法，最后是加法和减法。

### 整数除法

在 C 中，除法是一种可能无法按您想象的方式工作的运算。当两个整数相除时，C 编译器始终会使结果求值为另一个整数。特别是，如果除法有余数或小数部分，则直接丢弃。例如：

```
13/4 evaluates to 3
19/3 evaluates to 6
```

同样，如果表达式中包含参与除法的整数变量，其结果也为整数。例如，在这段代码中，y 被设置为 2。

```
int x = 8;
int y = x/3;
```

但是，如果我们执行以下操作，

```
double x = 8;
double y = x/3;
```

y 将等于 2.666667（约）。

C 决定是执行整数除法（如第一个示例）还是实数除法（如第二个示例），取决于操作数的 TYPE。如果两个操作数都是 int 类型，则执行整数除法。如果任一操作数是 float 或 double，则执行实数除法。编译器将没有小数点的常数视为 int，将带有小数点的常数视为 float。因此，表达式 13/4 和 13.0/4 分别求值为 3 和 3.25。

在考虑整数除法时，如果没有在单个语句中考虑所有单独步骤，代码段的输出可能会令人困惑。考虑以下情况：

```
int x = 8;
double y = x/3;
```

虽然看起来 2.666667 应该存储在 y 中，但实际上会是 2.0。其原因是每个赋值语句都有两个步骤：

- (1) 求值等号右侧的表达式。
- (2) 将左侧变量设置为该值。

由于 x 是 int，3 也是 int，在执行步骤 (1) 时，得到的值为 2。在步骤 (2) 中，当我们将此值存储在 double 中时，它在存储到 y 时会被“转换”为 2.0。问题是，在尝试将值存储到 y 之前，我们已经“丢失”了答案的小数部分。

以下是一个简单的修复方法，可以执行实数除法：

```
int x = 8;
double y = x/3.0;
```

### 强制类型转换

解决此问题的另一个简单方法是使用所谓的强制类型转换。强制类型转换是指您希望表达式暂时被视为不同于其自身的类型。强制类型转换的语法是将类型放在括号中，直接位于被转换的表达式前面。这里，我们将 x 转换为 double：

```
int x = 8;
double y = (double)x/3;
```

在此情况下，x 的类型不会改变。但是，为了除法的目的，x 充当 double，从而确保执行实数除法。

注意：强制类型转换的运算顺序高于除法，因此转换发生在除法之前。

如果我们写成：

```
int x = 8;
double y = (double)(x/3);
```

y 将被设置为 2.0，因为除法会在转换之前发生。

虽然看起来我们似乎总是希望执行实数除法，但事实并非如此。许多问题需要整数除法，而不是实数除法。随着我们看到更多问题，会发现这两种除法在解决问题中都是必不可少的。程序员的工作是确定每个具体情况需要哪种除法，然后确保她编写的代码能正确执行该类型的除法。在大多数情况下，必须小心确保发生实数除法。通常，当需要整数除法时，程序员无需采用上述所示的更改类型即可正确执行。后面包含的取模部分将有几个示例程序，其中使用整数除法而不是实数除法。

### 示例：澄清整数除法和实数除法的问题

```
// Arup Guha
// 8/29/05
```



```c
// Short program to illustrate the difference between
// integer and real arithmetic in C and how to do a real
// division with int variables.

#include <stdio.h>

int main(void) {
	int grade1 = 75;
	int grade2 = 80;

	// Calculate the average in 7 separate ways.
	int average1 = (grade1+grade2)/2;
	int average2 = grade1 + grade2/2;
	int average3 = grade2 + grade1/2;
	double average4 = (grade1+grade2)/2;
	double average5 = (double)(grade1+grade2)/2;
	double average6 = (grade1+grade2)/2.0;
	double average7 = (double)((grade1+grade2)/2);

	// Print out the result of each.
	printf("Ave #1 = %d\n", average1);
	printf("Ave #2 = %d\n", average2);
	printf("Ave #3 = %d\n", average3);
	printf("Ave #4 = %.1f\n", average4);
	printf("Ave #5 = %.1f\n", average5);
	printf("Ave #6 = %.1f\n", average6);
	printf("Ave #7 = %.1f\n", average7);

	system("PAUSE");
	return 0;
}
```

```
Ave #1 = 77
Ave #2 = 115
Ave #3 = 117
Ave #4 = 77.0
Ave #5 = 77.5
Ave #6 = 77.5
Ave #7 = 77.0
```

第一个平均数计算整数除法，然后将该整数赋值给变量 average1。接下来的两个赋值语句，遵循运算顺序，产生了严重错误的结果，因为只有 grade2 和 grade1 分别被 2 除，而不是总和全部被 2 除。第四个平均数计算的问题是，右侧表达式是由整数除法决定的整数表达式，因此在将值赋给 average4 之前，整数 77 只是被转换为 77.0。第五和第六个平均数概述了解决问题的两种主要方法：使用强制类型转换，或将字面值设为 double 以便计算。最后一次尝试展示了在进行强制类型转换之前计算除法的问题——除法是整数除法，将 77 强制转换为 double 只是将其转换为 77.0。

## 取模运算符（%）

对于从未编程过的你们来说，唯一的新运算符是取模运算符，它由百分号（%）表示。该运算符仅定义于整数操作数。定义如下：

```
1285 = 2
1966 = 1
1497 = 0
198200 = 19
```

取模运算符的优先级与乘法和除法相同。

以下是三个使用取模运算的表达式求值示例：

```
(1) 3 + 10*(16/7) + 2/4
    3 + 10*2 + 2/4          (clearing parentheses)
    3 + 20 + 0              (*, /, %)
    23                      (+, -)

(2) 3.0/6 + 18/(15944*2)
    3.0/6 + 18/(312)
    3.0/6 + 18/5            (clearing parentheses)
    0.5 + 3                 (*, /, %)
    3.5                     (+, -)

(3) 24/(1 + 203 + 4*5 + 6 * 3108) .
    24/(1 + 2 + 0 + 6 + 7)  (doing *, /, % in the parentheses)
    24/16                   (doing +, - in the parentheses)
    1                       (using integer division)
```

这些表达式的值分别为 23、3.5 和 1。

由于它是新的，许多人不自然地看到取模在问题求解中的用途。但是，如前所述，它在解决许多问题时很方便。以下是可以使用取模轻松解决的问题示例：

- (1) 给定某人的身高（英寸）；将其转换为英尺和英寸。
- (2) 给定自午夜以来经过的总小时数，确定当前时间（军用时间）。
- (3) 给定一个整数，确定它是奇数还是偶数。
- (4) 给定一个整数，确定其最后一位数字。
- (5) 给定披萨片的总数和要分享的人数，确定如果每个人必须获得相同数量的片，并且我们想要最小化剩余片数，那么剩余的片数。

以下是解决每个问题的简短程序：

```
(1)
#include <stdio.h>
int main() {
    int height, feet, inches;
    printf("Enter your height in inches.\n");
    scanf("%d", &height);
    feet = height/12;
    inches = height%12;
    printf("You are %d feet, %d inches tall.\n", feet, inches);
    return 0;
}
```

当我们除以 12 时，得到我们身高的整数英尺数。如果我们身高 68 英寸，重要的是我们至少 5 英尺高，但不到 6 英尺。整数除法完美解决了这个问题。要确定剩余英寸数，除以 12 的余数就是答案。

```
(2)
#include <stdio.h>
int main() {
    int hours, time;
    printf("How many hours has it been since midnight?\n");
    scanf("%d", &hours);
    time = hours%24;

    printf("In military time, it is %d hours.\n", time);

    return 0;
}
```

军用时间基于午夜后经过的小时数这一概念。取模运算符只是让我们即使过了很多天也能得到正确答案，因为它只关心除以 24 后剩余的小时数。

```
(3)
#include <stdio.h>

int main() {
    int number, odd;

    printf("Enter a non-negative integer.\n");
    scanf("%d", &number);

    odd = number%2;

    printf("odd is %d\n", odd);
    printf("If this is 0, the original number was even.\n");
    printf("Otherwise the original number was odd.\n");

    return 0;
}
```

偶数除以 2 余 0。奇数除以 2 余 1。

```
(4)
#include <stdio.h>

int main() {
    int number, digit;

    printf("Enter a non-negative integer.\n");
    scanf("%d", &number);

    digit = number%10;

    printf("The last digit of your number is %d.\n", digit);

    return 0;
}
```

当我们除以 10 时，剩余部分就是最后一位数字。顺便说一句，除以 10 的整数除法会产生除了最后一位数字之外的“数字其余部分”。例如，1748/10 的结果是 174，291/10 的结果是 29。当我们尝试对整数中的各位数字求和时，这个事实会很有用。

```
(5)
#include <stdio.h>
int main() {
    int slices, people, perperson, leftover;
    printf("Enter the total number of slices.\n");
    scanf("%d", &slices);
    printf("Enter the total number of people.\n");
    scanf("%d", &people);

    perperson = slices/people;
    leftover = slices%people;

    printf("Everyone gets %d slices.\n", perperson);
    printf("There will be %d slices leftover.\n", leftover);

    return 0;
}
```

再次我们看到，整数除法和取模运算密切相关。所涉及的两个数的整数除法给出了每个人得到的整数片数，因为那些无法被整除的“剩余”片数（小数部分）基本上被忽略了。同样，取模运算忽略了被均匀分配的片数，并分离出剩余的片数。事实上，在计算机硬件内部，每次计算整数除法时，相应的取模运算也会被计算！如果你还记得小学时学过长除法，余数总是在除法的最后一步自然计算出来。（它是最终写下的那个小于除数的数字。）

## 6.9 调用预先编写的 C 函数

## 函数规范

你已经使用过几个预先编写的 C 函数（stdio 库中的 printf 和 scanf）。一般来说，每个 C 函数都有一个关于如何调用它的规范。规范的重要部分包括：

- 1) 函数名。
- 2) 函数接受的每个参数的类型和顺序。
- 3) 函数的返回类型。

对于 printf，第一个参数是字符串，其他参数是可选参数，其类型对应于 printf 语句指定要打印的变量。Printf 返回一个表示打印字节数的整数，但通常来说，这不是我们需要知道的值。如果函数的返回类型是 void，或者我们不需要使用函数返回给我们的信息，我们通常会在单独一行上调用函数，就像通常调用 printf 一样。

## rand 函数

stdlib 库中的一个有用函数是 rand 函数。该函数接受 0 个参数并返回一个整数。具体来说，返回的整数是 0 到 32767（2^15 - 1）之间的随机整数。

例如，如果你想选取 1 到 100 之间的随机整数，可以这样做：

```
int x = 1 + rand()%100;
```

任何非负整数对 100 取模都会返回 0 到 99 之间（包含）的值。在此基础上加 1 会得到 1 到 100 之间（包含）的整数。

## 使用 rand 的示例程序

```
// Arup Guha
// 2/25/2010
// Program that prints out a random number in the range
// [1,100].

#include <stdio.h>

int main() {

    int x = rand()%100 + 1;
    printf("%d\n", x);
    return 0;
}
```

多次运行此程序会产生完全相同的结果。原因是不存在真正的随机数。相反，C 中的随机数生成器被称为伪随机数生成器。它使用一个公式来“计算”下一个随机数。但是，为了使用该公式，它



必须有一个起始值，称为种子。不幸的是，如果没有给出种子，就像这里的情况一样，每次使用的种子都相同。

## 为随机数生成器设置种子

要让我们 C 程序中的随机数在不同运行同一程序的时间点之间真正看起来是随机的，我们必须做两件事：

- 1) 在程序开头显式地为随机数生成器设置种子。
- 2) 为程序的每次不同执行使用不同的值来设置种子。

一个想法是让用户在程序开始时为随机数生成器输入一个初始种子。虽然这是问题的一个解决方案，但最终，每次运行程序时都要想出一个新的随机数会让人感到厌烦。

更好的解决方案是根据时间为随机数生成器设置种子。时间库中有一个名为 time 的函数，当给定 0 作为其输入参数时，返回自 1970 年 1 月 1 日以来经过的秒数。为了使用这个语句，必须包含库 time.h。（注意我们已经为函数 printf 和 scanf 包含了 stdio.h。）例如，运行语句

```
printf("time(0) currently = %d\n", time(0));
```

在 2010 年 2 月 25 日下午运行时，该语句产生的输出是 1267133747。（理论上，你可以确切地算出该语句执行的时间，但我想你有更好的事情要做！）

每次运行该语句时，都会返回不同的值。因此，我们可以使用 time(0) 作为随机数生成器的种子。

用于为随机数生成器设置种子的函数是 srand，它接受一个整数参数作为输入。由于 srand 是 void 类型，我们将单独一行调用它，如下所示：

```
srand(time(0));
```

在任何使用 rand 函数的程序的 main 函数开头附近包含这一行，将确保程序的不同执行产生不同的伪随机数。

## 使用 rand 的改进示例

```
// Arup Guha
// 2/25/2010
// Program that prints out 5 random numbers in the range [1, 100].

#include <stdio.h>
#include <time.h>

int main() {
    srand(time(0));

    printf("%d\n", rand()%100 + 1);
    printf("%d\n", rand()%100 + 1);
    printf("%d\n", rand()%100 + 1);
    printf("%d\n", rand()%100 + 1);
    printf("%d\n", rand()%100 + 1);

    return 0;
}
```

每次运行该程序时，都会打印出 1 到 100 之间的五个随机数。而且，每次执行时，数字都会与上次执行不同。如果删除 `srand(time(0))` 语句，那么程序的每次执行都会产生完全相同的五个“随机”数。请注意，我们只调用一次 srand，从那时起，可以多次调用 rand。

## 数学库简介

在编写进行计算的程序时，一个有用的工具是预先编写的数学函数。数学库（可以通过包含 <math.h> 使用）存储了许多有用数学函数的定义。以下是该库中三个最常用函数的列表：

```
// Returns the absolute value of x.
int abs(int x);

// Returns x raised to the power y.
double pow(double x, double y);

// Returns the square root of x.
double sqrt(double x);
```

这些列表称为函数原型。它们与函数实际调用的方式不同。特别是，如果你想使用这些函数之一，只需使用带括号的函数名。你放入函数调用括号中的内容可以是任何与指定类型匹配的表达式。例如，以下是语法上有效的代码行：

```
double number = sqrt(17);
```

请注意，我们必须使用函数名 sqrt，并且必须有括号。括号中的内容可以是任何 double 类型的表达式。（从技术上讲，我们给函数的数字必须是非负的，因为负数的平方根在实数系统中不存在。）该表达式可以包含变量，也可以不包含。其次，请注意，函数调用并非单独一行。其原因是函数返回一个需要以某种方式使用的值。在上述语句中，函数的返回值（约为 4.123）被存储到变量 number 中。

以下是对 sqrt 函数稍微复杂一点的调用示例：

```
double a = 5, b = 12;
double hypotenuse = sqrt(a*a + b*b);
```

在这个例子中，我们看到传递给 sqrt 函数的参数不必是简单的表达式或变量。它可以是任何类型为 double 的表达式，可以任意复杂。在这里，我们将 sqrt 的返回值存储到变量 hypotenuse 中。（很明显，这里的意图是 a 和 b 都是直角三角形两条直角边的长度。）

现在，考虑一个更复杂的示例，它在单行代码中包含多个函数调用：

```
double a = 1, b = 4, c = -21;
double x1 = (-b + sqrt(pow(b,2) - 4*a*c)) / (2*a);
```

让我们逐一了解该语句中所有内容的求值顺序：

- 1) 首先求值 pow 函数调用。这将返回值 16。
- 2) 然后求值表达式 4*a*c 以得到 -84。
- 3) 从此，计算机可以将整个表达式 pow(b, 2) - 4*a*c 求值为 100。这是随后传递给 sqrt 函数的值，sqrt 函数返回 10。
- 4) 返回值 10 与 -b 的值 -4 相加，得到 6。
- 5) 然后分母求值为 2。
- 6) 这两个值 6 和 2 相除得到 3。
- 7) 最后，这个值被赋给变量 x1。

这段代码试图计算一元二次方程的一个根。

基本上我们在这里看到的是，任何返回值的函数调用都可以位于接受该函数返回类型的表达式的任何部分。函数运行，其返回值被替换到结果表达式中以继续求值。

函数调用不能做的一件事是：

```
sqrt(c) = sqrt(a*a+b*b);
```

赋值语句的左边 必须是 变量。函数调用 不是 变量。

现在让我们看看两个使用这些数学库函数的示例程序。

## 示例程序 - 价格是对的 版本 1

```
// Arup Guha
// 2/26/2010
// A small example utilizing random number generation and
// the math function abs.

#include <stdio.h>
#include <time.h>
#include <math.h>

int main() {
    int guess, diff, secret_num;

    // Seed the random number generator.
    srand(time(0));

    // Create the secret number.
    secret_num = rand()%100+1;

    // Get both guesses.
    printf("What number do you guess(1-100)?\n");
    scanf("%d", &guess);

    // Compute how far off each guess is.
    diff = abs(guess-secret_num);

    // Output the result.
    printf("Your number was %d. ", guess);
    printf("The secret number was %d.\n", secret_num);
    printf("You were off by %d.\n", diff);

    return 0;
}
```

在这个例子中，我们为随机数生成器设置种子，然后生成 1 到 100 之间的一个随机数。然后，我们读取用户的猜测，并计算它与秘密数字之间差值的绝对值。这个值存储在 diff 中，然后被打印出来。再次注意，传递给 abs 的输入参数可以是任意复杂的表达式。在这里，该参数是 guess-secret_num，即我们想要其绝对值的表达式。

顺便说一句，我们可以通过更改最后的打印语句来完全避免使用变量 diff：

```
printf("You were off by %d.\n", abs(guess-secret_num));
```

## 示例程序 - 距离

```
// Arup Guha
// 2/26/2010
// This program calculates the distance between two points
// on the Cartesian plane.

int main() {

    double x1, y1, x2, y2;

    // Get the coordinates of the two points.
    printf("Enter the coordinates of the first point.\n");
    scanf("%lf%lf", &x1, &y1);

    printf("Enter the coordinates of the second point.\n");
    scanf("%lf%lf", &x2, &y2);

    // Calculate the distance between the two points, using
    // the standard formula.
    double dist = sqrt(pow(x1-x2, 2) + pow(y1-y2, 2));

    // Print out the result.
    printf("The distance between (%lf,%lf) and ", x1, y1);
    printf("(%lf,%lf) is %lf.\n", x2, y2, dist);

    return 0;
}
```

在这个例子中，请注意我们想要计算 (x1 - x2)^2。因此，传递给 pow 函数的两个参数必须是 x1 - x2 和 2。两次 pow 调用的结果相加，然后发送给 sqrt 函数。这个返回值存储在 dist 中。

本质上，函数非常灵活。它们会完全按照你的要求去做。如果你想找到 x1^2 的值，pow 可以帮忙。如果你想找到


(y2 – y1)^2 的值，pow 依然可以帮你。关键在于，当你调用函数时，需要向其传递适当的参数，以帮助你解决任何问题。

显然，本节展示的所有函数都可以在许多不同的上下文中用于解决许多不同的问题，只要程序员针对当前任务适当地调用它们即可。

## 6.10 错误类型

在查看了几个示例程序后，了解我们可能犯的错误类型很重要。我们可以将它们分为三种方式：

- 1) 编译时错误：当你的程序没有使用正确的语法时会发生这种情况，意味着你**没有**遵循 C 编程语言的规则。当这种情况发生时，当你尝试编译时，编译器会生成一组错误消息。以下是编译器错误消息的示例。

| 行 | 在函数 'main' 中 |
| :--- | :--- |
| 11 | 缺少终止 " 字符 |
| 12 | ';' 标记之前出现语法错误 |

以下行收到了此错误消息，该行是通过从前一个程序的第 11 行删除第二个双引号创建的。

```
printf("Enter the coordinates of the first point.\n");
```

请注意，错误消息指示检测到错误的行。有时，此行号和错误消息具有误导性，因为错误发生得更早，但由于编译器无法读取你的想法，它会报告文件中肯定有错误的第一个位置。在此特定情况下，错误消息是准确的：唯一的问题是缺少终止双引号字符。

通常，如果发生编译错误，程序员必须查看错误周围的行，看看能否找出自己哪里做错了，使用打印的错误消息作为线索。

- 2) 运行时错误：你的程序可以编译，但在运行时，在某些情况下会突然终止，这也称为崩溃。一个例子是运行时尝试除以零的程序，或者 scanf 中缺少了取地址符。

运行时错误特别令人沮丧的地方在于，它们并不总是发生。你的程序可能正常运行并完成五十次，然后在第 51 次时可能会崩溃。一旦发现一个错误，记住导致运行时错误的输入用例非常重要，以便可以重现并最终修复它。知道哪个输入用例导致了运行时错误，使程序员能够确定运行了哪些代码行，以及在发生错误时每个变量等于多少。

- 3) 逻辑错误：你的程序可以编译并执行而没有异常终止，但并不总是产生所需的结果。这些是最常见的错误。程序中的某个步骤在逻辑上只是不正确的，导致程序在某些情况下产生不准确的答案。这些错误只能通过手动查找不正确的用例、逐步执行每个步骤，并确定程序中第一个错误步骤出现在哪里来追踪。

例如，请考虑以下用于求解一元二次方程一个根的错误代码行：

```
double a = 1, b = 4, c = -21;
double x1 = (-b + sqrt(pow(b,2) - 4*a*c)) / 2*a;
printf("One root is %lf.\n", x1);
```

运行这段代码时，我们发现正确答案 3 确实被打印出来。

但是，尝试以下用例时：

```
double a = 2, b = -5, c = -3;
double x1 = (-b + sqrt(pow(b,2) - 4*a*c)) / 2*a;
printf("One root is %lf.\n", x1);
```

这段代码打印出

一个根是 12.000000.

手动解决问题后，你会发现这段代码应该产生的根是 x = 3。

进一步分析后，你意识到分子 12 计算正确，但不知何故，分母（应该是四）看起来实际上是一。一旦你关注这个分母，你就会意识到表达式的末尾：

/2*a

将分子除以 2，然后之后将结果乘以 2，因为除法和乘法的运算顺序相同，我们只是从左到右进行。

有两种可能的更正：

- (1) /(2*a)
- (2) /2/a

这是逻辑错误及其追踪方法的一个示例。请注意，只要你尝试了 a = 1 的用例，你就永远不会发现这个逻辑错误。事实上，这些是最常见的尝试用例。通常，程序中的大多数错误都存在于不太常见的用例中。为你的所有程序创建许多多样化的测试用例非常非常重要，以便你可以捕获在典型用例中可能不出现的逻辑错误。

## 6.11 零散事项

### 自增和自减运算符

形式为

```
<var> = <var> + 1;
<var> = <var> - 1;
```

的赋值语句，分别向变量的值加 1 或减 1，非常常见，因此两者都有以下简写表示法：

```
<var>++;
<var>--;
```

例如，要表示向变量 age 加 1（如前所述），我们可以简单地执行以下语句：

```
age++;
```

需要注意的是，以下两个表达式

```
age+1
age++
```

**不**等效。前者**不**更改 age 的值，而后者会更改。

为了看清这种差异，请考虑以下两个代码段：

```
Segment 1
```

```
int age = 20;
printf("Next year I will be %d.\n", age+1);
printf("Now I am %d\n", age);
```

### Segment 2

```
int age = 20;
printf("Next year I will be %d.\n", age++);
printf("Now I am %d.\n", age);
```

片段 1 的输出是

```
Next year I will be 21.
Now I am 20.
```

而片段 2 的输出是

```
Next year I will be 20.
Now I am 21.
```

这种差异的原因是，当打印 age++ 时，首先发生的是对 age 求值并打印，这就是为什么打印出 20。在语句的最后，age 被设置为 age+1，使其变为 21，因此在随后的语句中打印 age 时，会打印出 21。

当打印 age+1 时，age 永远不会改变。变量 age 的值在两个语句中都保持为 20。改变的是打印了两个不同表达式的值。

最后，可以在完整语句执行**之前**进行自增和自减，如以下示例所示：

```
++age;
--age;
```

这两者都翻译为相同的长形式：

```
age = age + 1;
age = age - 1;
```

差异在于它们被包含在更大的语句中时：

### Segment 3

```
int age = 20;
printf("Next year I will be %d.\n", ++age);
printf("Now I am %d.\n", age);
```

此代码段的输出是

```
Next year I will be 21.
Now I am 21.
```

在此处，我们在打印 age 的值之前对其自增，因此 age = age+1 执行，将 age 改为 21，然后我们打印 age 的值，此时其为 21。

经验丰富的 C 程序员喜欢将自增和自减运算符嵌入到更大的语句中，但如前面的示例所示，这样做会引入许多出错和混淆的机会。对初学者的一个好建议是仅在单行代码中使用自增和自减运算符。这些运算符也应在 for 循环中使用，for 循环将在两个章节后介绍。

### 关于赋值运算符的说明

执行赋值语句后，该语句本身会返回一个值，该值与语句中变量被设置的值完全相同。由于此规则，C 中级联赋值语句在语法上是有效的，如下所示：

```
int x = y = 0;
```

此外，此语句的执行顺序是从右到左，而不是通常的从左到右（这是所有其他运算符的情况）。因此，此语句首先将 y 设置为 0，在 y = 0 执行后。此操作的结果是返回值 0，这就是 x 随后被设置的值。

作为第二个示例，以下代码段的输出

```
int x, y, z = 4;
x = y = z + 3;
printf("%x = %d, y = %d, z = %d\n\r", x, y, z);
```

是

x = 7, y = 7, z = 4

也就是说，z+3 求值为 7，y 被设置为 7。由于表达式 (y = z+3) 的值也设置为 7，因此 x 随后被设置为 7。

### 字符常量和字符串常量

术语“字面量”指的是表示特定类型的单个值的方式。我们程序中的大多数字面量值将是 int 字面量或 double 字面量，它们只是表示为常规数字。int 字面量的示例是 3、9、1232132323 和 -9887。double 字面量的示例是 3.14、9.82321 和 19223.23。

要引用字符常量，相关字符必须用单引号括起来。（如果没有引号，编译器会认为该表达式是变量名。）因此，小写 p 表示为 'p'。其他字符常量的示例有：'9'、'@'、'm'、'Q'、'?'、'^' 和 '\n'。




字符串字面量用双引号表示，如我们之前所见。目前，我们将只在打印语句中使用字符串字面量。当我们学习到字符串章节时，它们还将用于其他目的。

## 6.12 程序风格与文档

### 注释

如前所述，注释会被编译器忽略，但其目的是让程序的作者和其他阅读程序的人都更容易阅读。每个 .c 文件的开头都应该有头注释。此外，C 程序的主体部分中也应该包含注释，解释程序的每个部分的作用。一个经验法则是每五到十行代码至少有一条注释。（这条规则很可能因预期受众而异。更有经验的程序员可能比经验不足的程序员更偏好更少的注释。）

注释让程序员在长时间未查看代码时能快速重新熟悉自己的代码。它们还能让项目中的新程序员更快地了解程序的当前状态。在行业中，通常有多人参与同一程序的开发，并且一个人会接替另一个转岗的人负责程序的一部分。

对于任何运行方式不寻常或当前代码可能存在问题的代码段，都应始终包含额外的注释。后者的注释至关重要，以便项目中的未来程序员确切知道哪些地方无法工作，从而可以着手修复这些问题，而不是不得不自己重新发现这些问题。最后，一种标准做法是给自己留下注释，指明未完成程序需要添加哪些代码。

除了已讨论的允许单行注释的注释样式外，我们还可以制作多行注释。为此，请使用以下相邻符号表示注释的开始：

```
/*
```

在这两个符号之后的所有内容都是注释，只有使用相同符号的逆序才能终止：

```
*/
```

本书中所有完整的程序示例都将包含注释。两种注释样式（单行和多行）都将被使用。

### 编程风格

编程风格指的是你如何布局代码。虽然我们还没有看到太多 C 语言结构，但列举编程风格的几个常见元素是有益的：

- 1) 在代码中包含足够的空白，使其易于阅读。空白是指分隔不同代码段的空行。您会注意到，在迄今所示的每个示例程序中，都使用空行将每几行代码直观地分隔成各个部分，每个部分执行指定的子任务。
- 2) 缩进相应花括号 { } 之间的所有代码。到目前为止，我们的程序只有一组花括号，但很快将包含许多。一旦出现这种情况，在每组花括号之间缩进相同数量的空格就至关重要。还有其他一些需要缩进的情况，我们将在学习相应结构时指出。目前，如果您只需记住在所有匹配的花括号组之间缩进的规则，那么 90% 的程序都会得到正确的缩进，甚至更多。
- 3) 使用头注释，指明作者姓名、日期和程序的简要描述。这样做的理由不言而喻。打开 C 文件时，应始终对其有一些基本了解。
- 4) 为每个主要代码块添加简要描述其功能的注释。这里通常使用带有两个正斜杠的短单行注释即可。
- 5) 为变量赋予有意义的名称，以便轻松确定它们旨在存储什么信息。虽然输入像 test_score 这样的有意义变量名可能要多花 1 或 2 秒，但最终将节省您数小时的时间来弄清楚 a、b、c、d、e 和 f 是什么。
- 6) 在适当的时候使用常量（#define），并全部使用大写字母。程序员能够在代码段中直观地识别常量总是件好事。此外，使用常量可以增强其他可读性问题，并使某些程序更改变得容易得多。
- 7) 保持风格一致。

### 关于空白与编译的说明

您可能已经注意到，编译器有时会忽略空白，而有时空白又很重要。为了理解空白何时会影响程序的含义，我们需要了解编译器如何将程序分解为标记。标记是程序中的单个元素。以下是标记的示例：

- 变量名
- 关键字
- 花括号
- 字符串字面量
- 运算符
- &

读取时，这些元素会自然地被分隔开。当标记之间没有分隔符（如逗号）时，需要在标记之间使用空白。例如，定义变量时，可以省略空格：

```
int num,val;
```

逗号是分隔符，表示标记的结束。这意味着逗号不能成为变量名的一部分。

由于 & 本身就是一个标记，我们可以选择在其周围使用空白，也可以不使用。以下两种方式都是有效的：

```
scanf("%d", &num);
scanf("%d" , &num);
```

由于运算符是标记，当其他标记由运算符分隔时，不需要空白。因此，以下两种方式都是有效的：

```
val=num+1;
val = num + 1;
```

最后，正如您可能想象的那样，不能在变量名中插入空白。因此，以下方式无效：

```
v a l = num + 1;
```

从风格上讲，运算符之间留出空格可以使代码更易于阅读。因此，val = num + 1; 比 val+=num+1; 更受推荐。

## 6.13 常见编程错误

- 1) 使用迄今讨论过的语句，最常见的错误可能是：

未终止的字符串或字符常量

这意味着您忘记了用闭合引号匹配打开的引号。

- 2) 对初学者来说，另一个非常常见的错误是在语句末尾忘记分号。这个看似简单的错误会产生出人意料的各种编译器错误消息。其原因是编译器认为当前语句正在继续。

- 3) 对 printf 和 scanf 使用不正确的百分号代码可能会导致一些非常奇怪的结果。如果您得到的结果严重偏离，那么您的计算可能是正确的，但某个百分号代码不正确。double 类型的百分号代码尤其令人困惑。double 的正确字符代码是 %lf，但 printf 对于 double 可以使用字符代码 %f。这很棘手，因为如果使用 %f 而不是 %lf，scanf 在读取 double 时可能无法始终正常工作。

- 4) 将值读入变量时忘记 &。编译器不会捕获此错误，程序通常会崩溃。

- 5) 未初始化变量的值。如果未为变量赋值，则它可能被设置为任何随机值。如果随后在算术表达式中使用该变量，该表达式的值可能不是程序员所期望的。最好为每个创建的变量赋予某个初始值，无论是通过设置值还是直接从用户读取。

- 6) 未按正确顺序执行语句。本章前面给出了一个经典示例，我们在设置存储码数和码数到英里数的变量值之前，就试图计算一英里有多少英尺。

- 7) 混淆何时会发生整数除法与实数除法。重要的是要思考哪种除法类型能正确解决您想要解决的问题，以及如何确保计算机执行该特定除法。如果需要整数除法，两个操作数都必须是整数。如果需要实数除法，两个操作数中至少有一个必须是 double 或被强制转换为 double。其次，结果也必须存储在 double 中。

- 8) 在 #define 语句中意外放置分号。此错误的后果（通常是语法错误）之前已讨论过。

- 9) 在需要定义变量时未定义，或在不需要时定义额外变量。在某些情况下，初学者只会声明用户将输入的变量，然后陷入困境。在许多这种情况下，只需要一个额外变量来存储值。然而，其他时候，初学者会为计算出的每个值创建新变量，这在许多情况下是不必要的。例如，如果我们计算一个储蓄账户在两年内产生单利的金额，可以只执行以下操作：

```
double money = 1000, rate = .03;
money = money*(1+rate);
money = money*(1+rate);
```





请注意，我们不需要为一年后的金额和两年后的金额创建新变量。我们可以计算一年后会有多少钱：

```
money *= (1+rate)
```

然后将变量 money 设置为这个新金额，以便在代码段中的第二条语句执行后，money 存储账户一年后的金额。

在这种情况下，第二行将更新该信息以显示两年后的金额：

基本上，在资金累计两年利息后，无需知道两年前账户里有多少钱。（如果出于某种原因你确实需要知道这一点，那么就需要使用不同的变量。）

## 6.14 练习程序

每一章都将包含一组 10 个练习程序，以帮助学生巩固本章的概念。这些问题描述不会像入门编程课程中典型的评分作业那样具体。相反，这些问题的目的是给学生一些编写程序的简单想法，并让学生填补问题描述中的空白。此外，与其严格按照问题中的规格执行，不如应该对问题描述进行额外的更改和/或补充，以创建所需的程序。

这些问题的示例解答将于 2013 年初在以下网站提供：http://www.cs.ucf.edu/~dmarino/ucf/transparency/cop3223/book/

- 1) 编写一个程序，提示用户输入圆的面积，计算该圆的半径并将其打印出来。

- 2) 编写一个程序，提示用户输入笛卡尔平面上两个 x 坐标不同的点，并计算并输出这两点之间的斜率。你可以假设输入的两个点具有不同的 x 坐标。

- 3) 编写一个程序，询问用户他们的时薪、每周工作的小时数、夏季工作的周数，以及单个视频游戏的价格。输出如果他们将所有收入都用于购买视频游戏，他们可以购买的视频游戏总数，以及他们将剩下的钱。（后一个值必须严格小于游戏的价格。）假设所有输入均为正整数。

- 4) 编写一个程序，询问用户每加仑汽油的价格、汽车中当前的汽油加仑数、汽车每加仑能行驶的英里数以及公路旅行的长度（英里），并计算并打印出用户为完成公路旅行需要额外花费在汽油上的金额。（你可以假设用户需要购买一些汽油才能完成旅行。）

- 5) 编写一个程序来估算直圆柱体中果冻豆的总数。特别是，用户必须输入圆柱体的半径和高度，以及果冻豆的半径（我们假设它是球体）。为简化起见，假设单个果冻豆占据的体积仅仅是它所能放入的立方体的体积。（因此，如果果冻豆的半径为 2 个单位，那么它在罐子中占据的总体积为 8 个立方单位。）你应该输出一个关于罐子中有多少果冻豆的猜测。你的猜测不必是整数。（如果你想增强程序，可以输出最接近实际值的整数。）

- 6) 想象一条双向直线铁路和两列从相反方向驶来的火车。你需要计算这些火车并排行驶需要多长时间（分钟）。你还将计算每列火车在此之前行驶了多少英里。编写一个程序来读取距离（英里）、火车速度（英里/小时），并输出相遇时间（分钟）和每列火车行驶的距离（英里）。

- 7) 编写一个程序来计算购买赛季足球门票的费用。询问用户他们想要的上层看台门票数量（每场 25 美元）和下层看台门票数量（每场 50 美元），接着是赛季场次和销售税（以百分比输入）。输出所有门票的总费用，包括税费。

- 8) 编写一个程序来计算可以存储在拇指驱动器上的图片数量。要求用户输入拇指驱动器可以存储的数据量（千兆字节），以及每张图片的长度和宽度（像素）。假设每个像素占用 3 字节的存储空间。（实际上情况并非如此，因为大多数图片都以压缩格式存储。）将答案作为整数输出。

- 9) 研究选举人票是如何计算的，查找最新的人口普查数据，并利用这些数据编写一个选举人票计算器。你的计算器应该询问用户其所在州的人口，并输出该州应获得的选举人票数量。由于实际过程与其背后的纯粹数学理论相比存在一些微小例外，你的程序偶尔会与实际分配相差 1 张选举人票。

- 10) 编写一个程序，提示用户输入二次方程 ax^2 + bx + c = 0 的系数 a、b 和 c，并计算该方程的两个实根。你可以假设用户输入的 a、b 和 c 的值会导致方程有两个不同的实根，即用户将输入满足 b^2 > 4ac 的值，且 a 不等于 0。

# 选择结构 – If 语句，Switch 语句

## 7.1 条件表达式

### 简介

到目前为止，我们已经学习了如何编写按照给定顺序执行相同指令序列的程序。这使我们能够编写接受用户不同输入以解决特定问题的程序。不幸的是，有许多任务无法使用完全相同的一组指令来完成。

作为一个简单的例子，考虑计算杂货店中商品的总成本。某些商品，例如新鲜蔬菜，不征税，而其他商品，例如一袋薯片则需要征税。基本上，根据商品的类型，使用两种不同的公式来确定商品的成本。

允许我们根据某些选择执行不同命令集的 C 语句称为 if 语句。if 语句的关键部分是条件表达式。这些表达式类似于算术表达式，但始终求值为 0（代表假）或 1（代表真）。（注意：通常，条件表达式被称为布尔表达式。在此解释中选择“条件”而非“布尔”术语的原因是，C 语言不具有布尔类型，而其他编程语言则具有。C 语法的这一差异确实导致 C 与其他语言之间程序运行方式的差异。因此，我认为使用“条件表达式”比“布尔表达式”更合适，以免与不存在的布尔类型混淆。）

### 关系运算符

条件表达式的关键构建块之一是关系运算符。（一些教材将这些称为关系运算符和相等运算符。）基本上，这些运算符允许你比较两个表达式。六个关系运算符如下：

| 运算符 | 符号 | 功能 |
|---|---|---|
| == | 等于 | 确定两个操作数是否相等。 |
| != | 不等于 | 确定两个操作数是否不相等。 |
| > | 大于 | 确定第一个操作数是否大于第二个操作数。 |
| >= | 大于或等于 | 确定第一个操作数是否大于或等于第二个操作数。 |
| < | 小于 | 确定第一个操作数是否小于第二个操作数。 |
| <= | 小于或等于 | 确定第一个操作数是否小于或等于第二个操作数。 |

对于以下示例，假设有以下变量声明和初始化：

```cpp
int x = 7, y = 3, z = 15;
char ch_1 = 'f', ch_2 = 'h';
```





利用这些变量声明，使用关系运算符的以下表达式具有以下值：

| 表达式 | 值 |
| :--- | :--- |
| x*y > z | 1（真，因为 21 > 15） |
| x*y - 2*y == z | 1（真，因为 x*y - 2*y = 21 - 6 = 15 且 z = 15 相等。） |
| z - y >= 2*x | 0（假，因为 z - y 为 12，而 2x 为 14。） |
| ch_1 == ch_2 | 1（真，因为两个字符不同。） |
| z%x < y | 1（真，因为 z%x = 15%7 = 1 且 y 为 3） |
| x+1 <= z/y | 0（假，因为 x+1 为 8，而 z/y 为 5。） |

## 使用 == 时的常见错误

如你所料，由于我们已经介绍了一个等号（用于赋值），许多初学者程序员有时会混淆使用一个等号和两个等号。不幸的是，在大多数情况下，编译器不会捕获这个常见错误，因为在大多数情况下，当你用一个等号替换两个等号（或反之）时，相应的错误代码通常仍能编译。

简而言之，区别如下：

一个等号，无论出现在程序的何处，都会将其左侧变量的值更改为其右侧表达式的值。

双等号不会更改任何值。相反，它会对其左侧和右侧的表达式进行求值，检查它们是否为相等表达式。如果相等，整个表达式本身求值为 1（真）；如果不相等，则求值为 0（假）。

一旦介绍了 if 语句，将进一步讨论此错误及其后果。

## 7.2 简单 if 语句

### 基本语法

最基本的 if 语句语法如下：

```
if (<conditional expression>)
    stmt1;
```

该语句的执行方式如下：

- 1) 求值条件表达式。
- 2) 如果为真，则执行 stmt1。
- 3) 如果不为真，则跳过 stmt1 并继续执行下面的代码。

### 流程图表示

可视化 C 语句的一个好方法是通过称为流程图的图表。有一组描述流程图语法的规则，但就我们的目的而言，只需要其中最基本的规则。具体来说，常规语句将放在矩形框中，是/否决策将显示在菱形中。控制流将用箭头描绘，从一个框或菱形移动到另一个。

与以下代码段对应的流程图如下：

```
stmt0;
if (<expr>)
    stmt1;
stmt2;
```

如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_190_0.png)

### 示例程序：含税或不含税的成本

这里有一个利用 if 语句的程序，用于模拟杂货店商品的支付：

```c
#include <stdio.h>
#define TAX_RATE 0.07

int main() {
    double cost;
    int taxable;

    printf("What is the cost of your item?\n");
    scanf("%lf", &cost);
    printf("Is this a taxable item (1 - yes, 0 - no)?\n");
    scanf("%d", &taxable);

    if (taxable == 1)
        cost = cost*(1 + TAX_RATE);

    printf("Your total cost was $%.2f.\n", cost);
    return 0;
}
```

让我们快速考虑一下针对两组不同输入值跟踪此程序的过程。

假设我们第一次运行程序时，用户为商品成本输入 10，为是否为应税商品输入 1。随后的内存图如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_191_0.png)

此时，我们来到 if 语句。这里，我们检查表达式 taxable 是否等于 1。由于它是，表达式被求值为 1，即 true，我们继续执行 if 语句内部的语句：

```
cost = cost*(1 + TAX_RATE);
```

这会执行右侧请求的计算，并将表达式的当前值获得为 10.70。（执行的计算是 10*(1 + 0.07)，使用正确的运算顺序求值等于 10.70。）然后赋值语句（带一个等号）将变量 cost 的值更改为 10.70：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_191_1.png)

在随后的语句中，将打印出值 10.70。

现在，考虑第二种情况，两个用户输入分别为 10 和 0。我们的初始图如下：

cost [10] taxable [0]

当我们到达 if 语句时，将进行不同的求值。表达式 taxable 等于 0 并不等于 1。因此，if 语句中的表达式求值为 0，即 false。这意味着 if 内部的语句被跳过，我们继续执行下一条语句，该语句只是打印出：

您的总成本为 $10.00。

### 单等号的陷阱

现在，想象编写这个完全相同的程序，只是在条件表达式中使用一个等号而不是两个等号：

```
if (taxable = 1)
    cost = cost*(1 + TAX_RATE);
```

如果你运行这个略有不同的版本，你会发现我们之前讨论的第一个测试用例运行正确。但是，如果你分别输入 10 和 0，程序仍然会打印出总成本为 $10.70。推理如下：

在我们到达 if 语句之前，图像如我们所料：

cost [10] taxable [0]

当执行到达 if 语句时，表达式的求值方式是运行语句

```
taxable = 1
```

从技术上讲，此语句将等号右侧求值为 1，然后 *更改* 左侧变量 taxable 为此值。

cost [10] taxable [1]

此更改后，赋值语句返回值 1，即左侧变量被赋予的值。此值 1 被解释为 true。事实上，除了 0 之外的所有值都被解释为 true。由于这种解释，我们继续执行语句

```
cost = cost*(1 + TAX_RATE);
```

将 cost 更改为 10.70。

理解 C 语言的这一细微差别并彻底测试你的程序非常重要，因为有人很容易就写出带有这个微小错误的程序，为 taxable 输入 1 运行一次，然后得出程序正常工作的结论。

## 7.3 if-else 语句

### 基本语法

在上一节中，如果某个特定条件为真，我们执行一条语句，如果不为真，则什么都不做。但是，根据某事是否为真，可能必须采取一种行动或另一种行动。例如，考虑一名小时工的情况。如果她一周工作少于 40 小时，她会获得正常的小时工资。但是，如果她工作超过 40 小时，她为超过 40 小时的部分获得 1.5 倍工资（多 50%）。根据她工作了多少小时，我们必须实现一个公式或另一个公式。

具体来说，我们想检查她是否工作超过 40 小时。如果是，我们想进行一种计算。如果不是，我们想进行另一种计算。

以下是 if-else 语句的语法：

```
if (<conditional expression>)
    stmt1;
else
    stmt2;
```

该语句的执行方式如下：

- 1) 求值条件表达式。
- 2) 如果为真，则执行 stmt1。完成后，跳过 stmt2。
- 3) 如果不为真，则执行 stmt2。

### 流程图

考虑以下代码段的流程图：

```
stmt0;
if (<expr>)
    stmt1;
else
    stmt2;
stmt3;
```

![](img/bbbd8c71a6bd5bba7787e429c04163d6_194_0.png)

有了这个语句，我们可以编写一个执行之前描述的工资计算的程序。

### 工资计算示例

我们需要用户提供两个输入：

- 1) 他们的小时工资率
- 2) 他们工作的小时数

对于本示例，我们假设加班（工作超过 40 小时）获得 1.5 倍工资，并将其声明为常量。

提示输入后，我们将使用 if 语句来确定是应使用加班公式还是常规公式。

以下是两个公式：

- 1) 加班工资 = (小时工资)*40 + (1.5* 小时工资)*(工作小时数 - 40)
- 2) 正常工资 = (小时工资)*(工作小时数)

基本上，在第一个公式中，我们知道员工前 40 小时工作的报酬。然后，我们必须计算他们加班时间的报酬，



是每周工作总时数减去40后的部分。这部分工资必须乘以他们的时薪和加班系数，1.5。

现在我们已经完成了规划，让我们来看看完成的程序：

```
#include <stdio.h>

#define OVERTIME_RATE 1.5
#define REGULAR_WEEK 40

int main() {
    double hourly_pay, week_pay;
    int hours_worked;

    // Get the user input.
    printf("What is your hourly pay?\n");
    scanf("%lf", &hourly_pay);
    printf("How many hours did you work this week (int)?\n");
    scanf("%d", &hours_worked);

    // Overtime case.
    if (hours_worked > REGULAR_WEEK)
        week_pay = hourly_pay*REGULAR_WEEK +
        OVERTIME_RATE*hourly_pay*(hours_worked - REGULAR_WEEK);

    // Regular case.
    else
        week_pay = hourly_pay*hours_worked;

    // Output your result.
    printf("Your total pay for the week is $%.2f\n", week_pay);

    return 0;
}
```

## 7.4 复合布尔表达式

### and, or

有时我们可能希望基于多个条件来规定某段代码的执行。例如，为了获得驾驶执照，一个人必须年满16岁，并且在学校的平均绩点达到2.0或更高。我们可以使用逻辑连接词and和or来创建更复杂的布尔表达式。这两者都被称为布尔运算符，因为两个操作数都被视为布尔值。下面是一个图表，展示了它们在C语言中的符号及其定义：

| 布尔运算符 | C 符号 | 含义 |
|---|---|---|
| AND | && | 仅当 B1 和 B2 都为真时，B1 && B2 才为真。 |
| OR | || | 只要 B1 和 B2 中至少有一个为真，B1 || B2 就为真。 |

通常，真值表用于展示 && 和 || 的工作原理：

| B1 | B2 | B1 && B2 |
|---|---|---|
| 0（假） | 0（假） | 0（假） |
| 0（假） | 1（真） | 0（假） |
| 1（真） | 0（假） | 0（假） |
| 1（真） | 1（真） | 1（真） |

| B1 | B2 | B1 \|\| B2 |
|---|---|---|
| 0（假） | 0（假） | 0（假） |
| 0（假） | 1（真） | 1（真） |
| 1（真） | 0（假） | 1（真） |
| 1（真） | 1（真） | 1（真） |

这两者都遵循英语中的直观定义。有时产生混淆的唯一原因是，在英语中，当我们说"I will go to the beach OR study"这样的陈述时，通常意味着我们会恰好做其中一项任务。然而从逻辑上讲，做这两项任务同时保持陈述的真实性也是可能的。因此，在C语言中对或（or）表达式求值时，如果两个分量都为真，则整个表达式被视为真。此外，如果传递给 && 或 || 的操作数不是布尔类型，则所有非零值都被解释为真，而0被解释为假。

### 使用示例

回到我们之前的示例，假设我们有一个整数变量age和一个双精度变量gpa，分别存储这些值。以下代码段将打印出持有这些变量中存储凭据的学生是否可以驾驶：

```
if (age >= 16 && gpa >= 2.0)
    printf("You may earn a license to drive.\n");
else
    printf("Sorry you don't qualify to drive.\n");
```

考虑一个奖学金，其要求是GPA至少为3.5，或者SAT成绩（满分2400）达到1800或更高。假设我们有变量gpa（double）和sat（int）声明用于存储个人的相应值。以下代码段将打印出学生是否符合奖学金资格：

```
if (gpa >= 3.5 || sat >= 1800)
    printf("You qualify for the scholarship.\n");
else
    printf("Sorry you don't qualify for the scholarship.\n");
```

### 复合表达式中的常见错误

不可避免地，程序中会出现需要对某个变量同时检查下限和上限的情况。例如，某个棒球联盟可能只录取14到16岁（含）之间的球员。在数学上，我们甚至可以写14 <= age <= 16。虽然众所周知，在数学上这意味着age在14到16之间（含），但在C语言中，类似的表达式并不表示这个意思。以下是编写该表达式的正确方式：

```
if (age >= 14 && age <= 16)
    printf("You can play in the league.\n");
else
    printf("Sorry, you can't play in the league.\n");
```

通常，学生会写出以下错误的表达式：

```
14 <= age <= 16
```

这类似于数学课上的类似语句。

以下是C编译器对该表达式的求值方式：

由于两个符号相同，根据优先级，它首先求值表达式14 <= age。

无论age等于什么，这个表达式要么为真（1），要么为假（0）。无论哪种情况，该表达式都必须简化为以下两个之一：

0 <= 16   1 <= 16

如你所见，这两个表达式始终为真。因此，如果你运行以下代码段

```
if (14 <= age <= 16)
    printf("You can play in the league.\n");
else
    printf("Sorry, you can't play in the league.\n");
```

无论age的值如何，“You can play in the league.” 总会被打印出来。

### 运算符优先级

虽然不常见，但你可以检查多于两个条件表达式，并使用&&和||将它们串联起来。在这样做时，要牢记这些运算符的优先级。特别是，&&的优先级高于||。

因此，如果假设A、B和C都是条件表达式，

A || B && C 等价于 A || (B && C)，并且

A && B || C 等价于 (A && B) || C。

### 非运算符

&&和||都是二元运算符，意味着它们接受两个操作数。另一个常见的布尔运算符是非（NOT），由感叹号(!)表示，它接受其右侧的一个操作数。正如英语所指示的，该运算符会否定其前面表达式的值。例如，表达式

!(age >= 16) 在逻辑上等价于表达式

age < 16

由于非是一元运算符，其优先级高于&&和||。

以下是一个使用非运算符的程序：

```c
#include <stdio.h>

int main() {
    int hr, min;
    int penalty = 0;

    // Get the turn in time.
    printf("What time (hr, min) did you turn in your homework?\n");
    scanf("%d%d", &hr, &min);

    // Assess the penalty if the homework wasn't turned in by 8:30.
    if ((hr < 8 || (hr == 8 && min <= 30)))
        penalty = 15;

    // Print out penalty points.
    printf("You had %d penalty points on your homework.\n",
        penalty);

    return 0;
}
```

对于这个程序，如果作业在8:30或之前提交，则被视为按时提交。我们可以通过检查hr是否小于8，或者hr是否正好为8且min是否小于或等于30来检查此条件。但是，如果我们想要作业迟交的要求，我们只需要这个条件的逻辑相反，这可以通过在检查作业是否按时提交的布尔条件前面放置非（!）来实现。这个表达式可以不用非来编写，但在某些情况下，你可能会发现使用非来构建布尔表达式更容易。

## 7.5 复合语句/语句块

### 动机

也可能出现这种情况：如果某个条件为真，我们希望执行一组语句，而不仅仅是一条语句。然而，从技术上讲，C语言只允许if语句的if子句和else子句中包含一条语句。为了“绕过”这条规则，另一种C语言结构允许我们将一组语句视为一条。这被称为复合语句或语句块。要指定一个语句块，只需在块的开头放置一个左花括号({)，在语句块的末尾放置一个右花括号(})。

### 年龄示例

考虑以下情况：当你满十六岁时，你可以驾驶，并且宵禁延长至晚上10点。以下代码使用语句块实现了这一想法：

```
int curfew = 8, drive = 0, age;
printf("How old are you?\n");
scanf("%d", &age);
if (age >= 16) {
    drive = 1;
    curfew = 10;
}
```

在这个代码段中，如果用户输入的年龄为16岁或以上，则if语句被触发，相应块中的每条语句都会被执行，将drive设置为1，curfew设置为10。还要注意，块中的两条语句都有缩进。虽然这在语法上不是必须的，但这是良好的风格，并增强了代码的可读性。本章末尾将更多地讨论这一点。

同样，如果这个if关联了一个else，那么这个else也可以有自己的语句块。请注意，这不是必须的。else也允许内部只有一条语句。

### 忘记花括号会发生什么？

C语言的常规语法规则决定了这个问题的答案。让我们来看一下没有花括号的前一个示例：

```
if (age >= 16)
    drive = 1;
    curfew = 10;
```

在这个代码段中，语句curfew = 10; 不在if语句内部。相反，它是在if语句结束后的第一条语句。特别是，无论发生什么，它都将始终被执行。以下是这两段代码的两个独立流程图：



![](img/bbbd8c71a6bd5bba7787e429c04163d6_201_0.png)

请注意，缩进与实际执行差异无关。其唯一目的是让代码对其他人来说更易读。然而，花括号至关重要。很多时候，程序员本打算加上花括号却将其省略。在某些情况下，代码最终无法编译，程序员发现了问题。然而，也有相当多的情况是代码可以编译（如上所示），但在执行时运行方式不同。在这种情况下，省略花括号会让16岁以下的年轻人晚点宵禁。

一个良好的默认规则是，在编写自己的程序时，始终使用花括号。无论如何，理解当花括号意外省略或不需要时会发生什么非常重要，因为程序员不断阅读其他程序员编写的代码。

## 7.6 Empty Statement

### Definition

如果存在程序员想要放置一条语句，但又不希望该语句执行任何操作的情况，那么空语句满足这些要求。它仅仅是一个分号。在几乎所有情况下，带有空语句的代码都可以重写为不包含它的更简洁形式。在本书中包含这一节的最重要原因是，学生经常将无意的空语句引入他们的代码，导致代码执行方式与他们预期的不同。

### Example of “Correct” Use

首先，让我们看看程序员有意使用的空语句示例：

```
if (hours < 2000)
    ;
else
    bonus = 1;
```

在这种情况下，程序员打算检查变量hours是否小于2000。如果是，则不执行任何操作。如果不是，则bonus设置为1，表示员工获得奖金。这段代码按程序员的意图正常工作。然而，下面的等效语句更直接，在不使用空语句的情况下完成相同任务：

```
if (hours >= 2000)
    bonus = 1;
```

### Common Error Regarding the Empty Statement

与空语句相关的最常见错误是其无意包含，如下例所示，与之前展示的示例非常相似：

```
if (age >= 16); {
    drive = 1;
    curfew = 10;
}
```

事实上，这段代码与之前展示的原始版本的唯一区别是插入的分号。这个微小的细节完全改变了这段代码的含义。现在，if子句内部的唯一语句是空语句。因此，如果age大于或等于16，我们执行“无操作”作为后果。在做完“无操作”后，我们进入一个无论什么情况都会执行的语句块。展示计算机如何解释这段代码的流程图应该能澄清情况：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_203_0.png)

从逻辑上讲，这种情况下的正确缩进如下：

```
if (age >= 16)
    ;
{
    drive = 1;
    curfew = 10;
}
```

本质上，分号在if内部，但语句块是紧随if之后的语句。

## 7.7 Nested If Statements

### Definition

“嵌套”一词在计算机编程语境下的意思是将一个结构放在另一个结构中。因此，嵌套if语句是指if子句内部的语句本身也是一个if语句。不需要新规则来确定嵌套if语句的行为。只需按照if语句的原始规则按正确顺序执行即可。每当有多个条件需要检查且有多个结果时，就会使用嵌套if语句。

### Example

在以下示例中，我们来看看乘坐游乐设施的条件。通常，有身高要求（必须身高48英寸）。还必须持有票。在以下示例中，只有当顾客同时满足两个要求时，才允许乘坐游乐设施。否则，会打印出相应的错误消息：

```
if (height >= 48) {
    if (ticket == 1)
        printf("Enjoy the ride!\n");
    else
        printf("Please buy a ticket.\n");
}
else {
    printf("Sorry, you are not tall enough. ");
    printf("Please wait until next year!\n");
}
```

如果身高小于48，那么很明显，第一组花括号之间的所有内容都会被跳过，并出现以下输出：

Sorry, you are not tall enough. Please wait until next year.

（无论是否为矮小顾客购买了票，都会发生此输出。）

如果身高为48或更高，则进入if子句的主体。在这里，我们评估变量ticket的值。如果ticket为1，表示已购买票，则输出为：

Enjoy the ride!

否则，如果身高足够但没有票，则会出现以下输出：

Please buy a ticket.

### Flow Chart

以下是与这段代码对应的流程图：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_204_0.png)

如你所想象，尽管本示例中的嵌套仅为第2级，但嵌套可以进行任意多级。然而，通常嵌套超过四五次属于不良风格。如果发生这种情况，通常来说，问题有一个更高效、更易读的解决方案。

### Implicit Nesting – Multiple Options

在许多情况下，我们可能不止有基于变量的两个选项，而是有几个选项。例如，根据课程中的百分比，可以获得A、B、C、D或F。（通常，A => 90，B => 80，C => 70，D => 60。）从技术上讲，我们可以使用与选项数量减一等价的嵌套if来处理这种情况。以下是一段根据课程百分比打印用户成绩的代码：

```
int perc;

printf("How was your percentage in the class?\n");
scanf("%d", &perc);

if (perc >= 90) {
    printf("You got an A!\n");
} else {
    if (perc >= 80) {
        printf("You got a B!\n");
    } else {
        if (perc >= 70) {
            printf("You got a C.\n");
        } else {
            if (perc >= 60) {
                printf("You got a D.\n");
            } else {
                printf("You got a F.\n");
            }
        }
    }
}
```

很明显，这种设置可以用于容纳任意数量的选项。本质上，这段代码将继续检查每个条件，直到找到满足的条件。当发生这种情况时，将执行该选项对应的代码，然后执行继续到相应if语句的末尾，再到顶层if语句的末尾。在给定示例中，所有花括号都是不必要的，因为每个子句中只有一条语句。（看看你能否说服自己这一点。）

这种设置非常常见，通常被描述为单个if语句，而不是多重嵌套的if语句，尽管在编译器眼中，根据真正的规则，它是一个多重嵌套语句。（也就是说，对于if-else if-else...else语句，没有一套新规则。）

然而，缩进似乎有点不自然，因为从逻辑上讲，我们认为每个选项（A、B、C、D、F）都在同一层级。因此，这种嵌套if集合的典型缩进如下：

```
if (perc >= 90) {
 printf("You got an A\n");
}
else if (perc >= 80) {
 printf("You got a B\n");
}
else if (perc >= 70) {
 printf("You got a C.\n");
}
else if (perc >= 60) {
 printf("You got a D.\n");
}
else {
 printf("You got an F.\n");
}
```

一般来说，这种嵌套if通常被呈现为一种不同的if语句，具有以下一般语法：

```
if (<bool expr $1>)
 stmt1;
else if (<bool expr $2>)
 stmt2;
else if (<bool expr $3>)
 stmt3;
...
else
 stmtn;
```

执行此语句的方式如下：

按顺序求值每个布尔表达式，直到找到第一个为真的表达式。执行与该分支关联的代码，并继续执行到if语句的末尾。如果没有任何布尔表达式求值为真，则执行stmtn；并继续。





因此，在此设置中，提供的 n 个选项中**恰好有一个**选项会被执行。省略 else 选项是完全有效的。在这种情况下，如果所有布尔表达式求值均为 false，则 if 内部的任何语句都不会被执行。可以包含任意数量的“else if”。实际上，这些中的每一个都仅仅表示一层嵌套。

大多数程序员将这种语句视为带有多个选项的语句，而不是带有多层嵌套的语句。无论你如何构思它，给出的两组规则都是等价的，代码始终以相同的方式执行。最后，任何语句都可以替换为一组语句。这对于我们将看到的所有未来结构都成立。

## 7.8 The Matching Else Problem

### Description

一旦引入嵌套，如果程序员省略了花括号并且每个 if 和 else 子句只有一条语句，就会出现问题。特别是，在某些情况下我们可能不需要任何操作，因此 else 子句可能少于 if 子句。如果以嵌套方式设置如下：

```
if (<bool exp #1>)
    if (<bool exp #2>)
        stmt1;
    else
        stmt2;
stmt3;
```

我们现在引入了歧义。特别是，else 是与出现的第一个 if 绑定，还是与第二个 if 绑定？很容易看出两者都会导致有效但不同的程序执行。然而，在指定编程语言时，所有语句都需要无歧义。在这种情况下，规则是 else **始终**与最内层的 if 匹配。（因此，如果我们有三个嵌套的 if 和只有一个匹配的 else，此规则同样适用，等等。）在上面所示的框架中，缩进表明了这一点，但即使使用以下缩进（或任何缩进），该规则仍然成立：

```
if (<bool exp #1>)
    if (<bool exp #2>)
        stmt1;
    else
        stmt2;
stmt3;
```

### Chart Explaining Behavior

在每种情况下，stmt3 都会在最后执行，因为它不在任何 if 中。下表概述了该代码的行为，具体取决于 stmt1、stmt2 或两者都不执行的情况：

| 布尔表达式 #1 | 布尔表达式 #2 | 执行的内容 |
|---|---|---|
| 0 (假) | 0 (假) | 无 |
| 0 (假) | 1 (真) | 无 |
| 1 (真) | 0 (假) | stmt2 |
| 1 (真) | 1 (真) | stmt1 |

## 7.9 Short-Circuit Evaluation

### Motivation

在复合布尔表达式的情况下，只需查看更大表达式中的第一个子句，即可确定整个表达式的真假。例如，如果变量 b 等于 0，那么以下表达式：

```
(b != 0 && -a/b > 0)

(b == 0 || a/b >= 10)
```

分别可以被求值为 false 和 true，而无需查看第二个子句 a/b > 0 和 a/b >= 10。事实证明，编译器所做的正是如此！

在这种情况下，这样做是有益的，因为如果我们尝试在 b 为 0 时求值 a/b，我们会收到运行时错误，因为除以 0 是不可能的。这种情况是短路求值最实际的用途。在两种情况下，如果编译器不实践短路求值，就必须使用嵌套 if 语句结构。

### Example

考虑一个程序，它从直线方程 Ax + By = C 中读取系数 A、B 和 C 后，打印出直线斜率是否为正。使用此方程的直线斜率为 -A/B，前提是 B 不等于 0。我们将使用与上面所示第一个表达式完全相同的表达式来确定哪些直线具有正有限斜率：

```
#include <stdio.h>

int main() {
    double a, b, c;
    printf("Enter a, b and c from your line equation.\n");
    scanf("%lf%lf%lf", &a, &b, &c);

    if (b != 0 && -a/b > 0)
        printf("Your line has positive finite slope.\n");
    else
        printf("Your line does NOT have positive finite slope.\n");

    return 0;
}
```

## 7.10 If Statement Example: Age

### The Problem

考虑在给定某人的生日和当前日期的情况下确定其年龄的问题。通常，计算只需用当前年份减去出生年份。但这并不**总是**有效。举几个例子后，你会发现，只要某人的生日尚未到来，此计算就是不正确的。例如，如果你的出生日期是 1988 年 12 月 4 日，而当前是 2009 年 11 月 9 日，那么你并不是 2009 - 1988 = 21 岁，而是 20 岁。特别是，如果当年的生日尚未到来，则应从年份差的原始计算中减去一。

这导致了解决该问题的以下思路：

- (1) 首先猜测当前年份减去出生年份。
- (2) 然后，如果确定用户今年的生日尚未到来，根据需要调整此猜测。

### The Solution

有了这个草图后，我们可以检查一个解决此问题的程序：

```
#include <stdio.h>

#define CUR_YEAR 2009
#define CUR_MONTH 11
#define CUR_DAY 9

int main() {
    int day, month, year, age;

    printf("Enter your birth month, day and year.\n");
    scanf("%d%d%d", &month, &day, &year);

    // Initial guess for the age.
    age = CUR_YEAR - year;

    // The birth month hasn't happened yet.
    if (month > CUR_MONTH)
        age--;

    // It's this month, but not yet.
    else if (month == CUR_MONTH && day > CUR_DAY)
        age--;

    printf("You are %d years old.\n", age);
    return 0;
}
```

## 7.11 If Statement Example: Price Is Right Guessing Game

### The Problem

在《价格猜猜看》中，参赛者试图猜测物品的价格，且不能超过其实际价格。在这个程序中，两个用户将尝试猜测一个在 1 到 100 之间（包含 1 和 100）随机选择的整数的值，而不是猜测物品的价格。获胜者将是猜测值最接近随机数且不大于它的人。我们假设两个用户输入的猜测值互不相同。要复习生成随机数，请参阅第 6.9 节。

### The Solution

让我们来看看下面解决此问题的程序。如果我们想提供每个玩家如何获胜（无论是默认获胜还是正当获胜）的详细信息，则结果有五种可能性。当另一名玩家猜测过高时，一名玩家默认获胜。

```c
#include <stdio.h>
#include <time.h>

int main() {

int guess1, guess2, secretNum;

srand(time(0));
secretNum = rand()%100 + 1;

printf("Player 1, enter your guess(1-100).\n");
scanf("%d", &guess1);

printf("Player 2, enter your guess(1-100).\n");
scanf("%d", &guess2);

// Calculate difference from the secret number.
int diff1 = secretNum - guess1;
int diff2 = secretNum - guess2;

printf("The secret number was %d\n", secretNum);

// Both “bust”
if (diff1 < 0 && diff2 < 0)
    printf("Both of you guessed too high and lost.\n");

// Player 2 busts
else if (diff2 < 0)
    printf("P1 won because P2 guessed too high\n");

// Player 1 busts
else if (diff1 < 0)
    printf("P2 won because P1 guessed too high\n");

// Player 1 wins regularly.
else if (diff1 < diff2)
    printf("Player 1, you won!\n");

// Player 2 wins regularly.
else
    printf("Player 2, you won\n");

    return 0;
}
```

注意：此程序可以修改为在没有 diff1 和 diff2 变量的情况下工作。你能做到吗？

## 7.12 If Statement Example: Leap Year

### The Problem

闰年的当前定义如下：

- (1) 必须能被 4 整除。

但是，有些年份符合此标准但**不是**闰年。这些年份是：

- (2) 能被 100 整除，但不能被 400 整除。

因此，2000 年后能被 4 整除但**不是**闰年的年份列表从：2100、2200、2300、2500、2600、2700 和 2900 开始。

现在，让我们设计一个程序，提示用户输入一个年份，并打印出该年份是否为闰年。

我们可以创建一个用作标志的变量，以跟踪某年是否为闰年。如果是，则将标志设置为 true；如果不是，则设置为 false。然后，我们可以使用标志的值来打印相应的消息。

设置此类标志时使用的一种标准技术是将其设置为默认值，然后仅在必要时更改它。例如，我们可以将标志初始化为 true，假设读取的年份将是闰年，并且只有在找到相反证据时才更改它。

使用上面的大纲，有两种情况“证明”某年**不是**闰年。我们可以使用两个单独的 if 语句来检查这些情况。

特别是，我们必须考虑如何构建一个布尔表达式来测试整除性，因为每个标准都直接涉及整除性。虽然我们可能认为除法运算符是测试整除性的理想运算符，但我们很快就会意识到，我们并不关心 4 能进到年份中多少次。相反，关键在于此除法的余数。如果余数为 0，则该年份


能被四整除，否则不能。一般来说，以下布尔表达式当且仅当整数n能被整数k整除时为真：`n%k == 0`。

### 解决方案

现在，让我们看看解决这个问题的程序：

```
#include <stdio.h>

#define TRUE 1
#define FALSE 0

int main() {
    // Assume that the year entered is a leap year.
    int year;
    int flag = TRUE;

    printf("Please enter a year.\n");
    scanf("%d", &year);

    // If 4 doesn't divide into year, it's NOT a leap year.
    if (year%4 != 0)
        flag = FALSE;

    // Divisible by 100, but not 400 -> NOT a leap year.
    if (year%100 == 0 && year%400 != 0)
        flag = FALSE;

    // Print out the result, based on flag.
    if (flag)
        printf("%d is a leap year.\n", year);
    else
        printf("%d is NOT a leap year.\n", year);

    return 0;
}
```

### 替代方案

诱人用单个if语句设计这个程序。虽然可以做到，但必须特别注意布尔条件的构建方式。无论如何构建，都必须同时使用与（&&）和或（||）。

使用单个布尔表达式解决这个问题有几种方法。其中一种如下所示：

```
#include <stdio.h>

int main() {
    // Assume that the year entered is a leap year.
    int year;

    printf("Please enter a year.\n");
    scanf("%d", &year);

    // All the requirements FOR a leap year.
    if ((year%4 == 0) && (year%100 != 0 || year%400 == 0))
        printf("%d is a leap year.\n", year);
    else
        printf("%d is NOT a leap year.\n", year);

    return 0;
}
```

这种方法的优点是程序更简洁。缺点是单个布尔表达式中的逻辑越复杂，程序员出错的可能性就越大。此外，程序员使用的表达式越复杂，另一名程序员阅读她的代码时就越难理解。

随着程序员经验的增加，她使用更复杂的表达式是很自然的。但是，程序员应始终注意平衡程序的可读性与简洁性。同样，不必要地包含额外的代码行通常会模糊程序的含义，也应避免。

### 常见错误

初学者常见的语法错误之一是为else子句提供布尔表达式：

```
if ((year%4 == 0) && (year%100 != 0 || year%400 == 0))
    printf("%d is a leap year.\n", year);
else ((year%4 == 0) || (year%100 == 0 && year%400 != 0))
    printf("%d is NOT a leap year.\n", year);
```

由于else子句应该包含所有其他情况，因此无需指定布尔表达式。因此，这是不正确的语法。我们可以通过将此子句更改为“else if”子句来修复语法。虽然这修复了语法错误，但更好的编程实践是尽可能不指定布尔表达式。如果你只使用else子句，出错的机会就更少。如果你使用

## 7.13 if语句示例：一个盒子能否放入另一个盒子中？

### 问题

问题如下：给定一个盒子的尺寸 W1xL1xH1，是否存在一种旋转方式，使其能放入尺寸为 W2xL2xH2 的第二个盒子中。

起初，你可能会认为理想的解决方案就是检查以下三个条件：

- (1) W1 <= W2
- (2) L1 <= L2
- (3) H1 <= H2

但你很快就会意识到，这只考虑了第一个盒子的一种可能方向，另一种方向可能可行。

经过一些思考，很明显我们需要比较两个盒子的最小尺寸、第二小的尺寸和最大的尺寸。本质上，我们需要先对三个尺寸进行排序，然后才能进行比较。我们将声明六个新变量来存储排序后的信息（而不是更改给定盒子的原始长度、宽度和高度）。

虽然手动做这件事很容易，但你会很快发现这项任务（对两组三个值进行排序，然后比较三对值）相当乏味。本书后面将介绍数组和函数，这将使这变得更容易。

### 一段有用的代码

首先，让我们看看一段处理此排序问题的代码，然后我们将看看解决此问题的完整程序：

```
int W, L, H;
// Assume these values get initialized here.
// int small, middle, big;

// Assign small.
small = H; // Pick a default and change it if necessary.
if (W < L && W < H)
    small = W;
else if (L < H)
    small = L;

// Same technique as before.
big = H;
if (W > L && W > H)
    big = W;
else if (L > H)
    big = L;

// Trick: subtract out what we've assigned from whole sum.
middle = W + L + H - small - big;
```

### 解决方案

```
#include <stdio.h>
int main() {
    // Lots of variables!
    int W1, L1, H1, W2, L2, H2;
    int S1, M1, B1, S2, M2, B2;

    printf("Please enter the dimensions of the box1.\n");
    scanf("%d%d%d", &W1, &L1, &H1);
    printf("Please enter the dimensions of the box2.\n");
    scanf("%d%d%d", &W2, &L2, &H2);

    // Assign small.
    S1 = H1; // Pick a default and change it if necessary.
    if (W1 < L1 && W1 < H1)
        S1 = W1;
    else if (L1 < H1)
        S1 = L1;

    // Same technique as before.
    B1 = H1;
    if (W1 > L1 && W1 > H1)
        B1 = W1;
    else if (L1 > H1)
        B1 = L1;

    // Trick: subtract out what we've assigned from whole.
    M1 = W1 + L1 + H1 - S1 - B1;

// Do SAME for box #2
S2 = H2;
if (W2 < L2 && W2 < H2)
    S2 = W2;
else if (L2 < H2)
    S2 = L2;

B2 = H2;
if (W2 > L2 && W2 > H2)
    B2 = W2;
else if (L2 > H2)
    B2 = L2;

M2 = W2 + L2 + H2 - S2 - B2;

if (S1 <= S2 && M1 <= M2 && B1 <= B2)
    printf("The first box fits into the second.\n");
else
    printf("The first box does NOT fit into the second.\n");

return 0;
}
```

## 7.14 switch语句

### 简介

考虑一种情况：根据变量的值，我们想要考虑不同的选项。一种方法是形成一个大的嵌套if语句。在每个布尔表达式中，我们可以简单地检查变量是否等于某个特定值。使用这种结构的常见情况是处理用户的选择，即从1到n的数字，其中n是某个正整数。

switch语句为我们提供了一种替代方法来设置这种情况。与其说是嵌套结构，不如说这个语句真正封装了在多个选项中做出一个选择的想法。

### 基本语法

switch语句的基本语法如下：

```
switch (<controlling expression>) {
label1
<stmts1>
break;
label2
<stmt#>
break;
...
labeln
<stmtn>
break;
default:
<stmtsd>
}
```

虽然这看起来比我们迄今遇到的所有其他表达式都更复杂，但大多数程序员的意见是，它实际上比嵌套if语句更易于阅读和理解。

必须对每个标签提供进一步说明。每个标签由一个或多个以下形式的片段组成：

```
case <value>:
```

控制表达式必须求值为“离散”类型。switch语句控制表达式最常用的两种类型是int和char。语法上不允许使用double。

该语句的执行方式如下：

- 1) Evaluate the controlling expression.
- 2) Find the label that corresponds to this value, if it exists.
- 3) Execute the set of statements associated with the value.
- 4) When the break statement is hit, skip ahead to the end of the switch statement.
- 5) If no such label exists, go to the default label and execute the statements associated with it.

注意：default标签不是必需的。在没有标签与控制表达式的值匹配且不存在default标签的情况下，switch主体中的任何代码都不会执行。

在大多数程序员使用switch语句的情况下，其意图是包含的多个代码块中恰好执行一个。出于这个原因，在教授switch语句时，它被作为语法的一部分来教授break语句。从技术上讲，这并不正确。可以省略所示的任何break语句，并且仍然是语法正确的语句。break语句的作用是从代码的当前点移动到switch结构的末尾。如果没有它，以下case的语句将执行。在少数情况下，这是可取的。就我们的目的而言，我们将始终包含break语句，并假设我们只是使用该结构根据表达式的值选择一组语句。




## 计算器示例

在下面的示例中，我们将编写一个程序，允许用户输入两个操作数和一个运算符，并完成所需的计算。为了读取字符同时忽略用户可能输入的额外空白字符（例如换行符），适当的 scanf 语句中 %c 字符代码前面将有一个空格。

```c
#include <stdio.h>

int main() {
    int op1, op2, answer;
    char operation; // Stores if the operation is valid or not.
    int worked = 1;

    // Get the numbers and operation from the user.
    printf("Enter the two integers for your calculation.\n");
    scanf("%d%d", &op1, &op2);

    printf("Enter the desired operation(+,-,*,/)\n");
    scanf(" %c", &operation);

    // Execute the appropriate operation.
    switch (operation) {
        case '+':
            answer = op1 + op2;
            break;
        case '-':
            answer = op1 - op2;
            break;
        case '*':
            answer = op1 * op2;
            break;
        case '/':
            answer = op1 / op2;
            break;
        default:
            printf("Sorry, that is not a valid operation.\n");
            worked = 0; // Marking that the operation is invalid.
    }

    // Output the result to the screen.
    if (worked == 1)
        printf("%d %c %d = %d\n", op1, operation, op2, answer);
    return 0;
}
```

在本示例中，switch 语句的表达式只是一个变量。（这通常是这种情况。程序员很少在那里放置复杂的表达式，尽管在语法上是有效的。）

此外，在本示例中，每个标签恰好包含一个 case。在未来的示例中，我们将看到如何在一个标签中处理多个 case。最后，除了 default 之外，每个 case 的代码量都是一行，尽管你可以随意编写任意多行而无需额外的花括号。请注意，default case 中的两行不需要额外的花括号。

应该非常清楚，根据 operation 的值，将选择四个 case 中的一个或 default。如果选择了四个 case 中的一个，将执行相应的单行代码，随后的 break 语句将执行转移到末尾的 if 语句。如果操作无效，我们有两个操作：打印错误消息并更改跟踪操作是否成功的变量。

最后，如果操作有效，我们将完整地打印出计算结果。

## Scrabble 示例

在流行的棋盘游戏 Scrabble 中，每个字母都有一个分值，范围从 1 到 10。在这个程序中，用户将输入一个字母，并打印出该字母在 Scrabble 中的分值。

```c
#include <stdio.h>

int main() {
    char letter;
    int pts = 0;

    // Get the letter.
    printf("Enter an uppercase letter please.\n");
    scanf("%c", &letter);

    // Find its point value and assign it.
    switch (letter) {
        case 'A':
        case 'E':
        case 'I':
        case 'L':
        case 'N':
        case 'O':
        case 'R':
        case 'S':
        case 'T':
        case 'U':
            pts = 1;
            break;
        case 'D':
        case 'G':
            pts = 2;
            break;
        case 'B':
        case 'C':
        case 'M':
        case 'P':
            pts = 3;
            break;
        case 'F':
        case 'H':
        case 'V':
        case 'W':
        case 'Y':
            pts = 4;
            break;
        case 'K':
            pts = 5;
            break;
        case 'J':
        case 'X':
            pts = 8;
            break;
        case 'Q':
        case 'Z':
            pts = 10;
    }

    // Print the score out; first case for plurals.
    if (pts == 1)
        printf("The letter %c is worth %d points.\n", letter, pts);
    else
        printf("The letter %c is worth 1 point.\n", letter);

    return 0;
}
```

这里的过程与执行转换表的操作没有区别。从语法上讲，关键在于，对于对应于同一个 case 或一组语句的每个项目，你都必须写出关键字 case，后跟该术语和一个冒号，这些应逐一列出，直到该情况的所有值都单独列出为止。（case 语句不允许列出一系列值，例如 'e' – 'q'。）一旦找到我们的 case，执行就会直接进入分配变量 pts 的相应语句，然后是 break 语句，它将我们带到末尾的 if 语句。

## 7.15 练习程序

这些问题的示例解答将于 2013 年初在以下网站上提供：http://www.cs.ucf.edu/~dmarino/ucf/transparency/cop3223/book/

- 1) 编写一个程序，实现华氏温度与摄氏温度之间的转换（双向皆可）。程序应首先提示用户选择想要进行哪种转换。然后，程序应提示用户输入要转换的温度。最后，程序应输出转换后的适当温度。从摄氏度转换为华氏度的公式为：F = 1.8°C + 32

- 2) Debbie 喜欢十位数字和个位数字相同的数字。例如，Debbie 喜欢 133 和 812355，但不喜欢 137 或 4。编写一个程序，询问用户一个数字，然后打印出 Debbie 是否喜欢该数字。

- 3) 编写一个程序，提示用户输入 2 条信息：（1）年龄，（2）持有的现金数额。根据这些输入，程序应针对给定情况输出以下四种结果之一：

| 情况 | 输出 |
|---|---|
| A<21, M<100 | "在你需要更多钱之前，你还有些时间。" |
| A<21, M>=100 | "你已经成功了！" |
| A>=21, M<100 | "你需要找份工作！" |
| A>=21, M>=100 | "你正在正轨上。" |

- 4) 奖学金根据学生的 SAT 分数和 GPA 发放。具体来说，根据这两项，使用以下公式计算综合得分：（SAT 分数）/1000 + GPA（注意：公式指的是实数除法。）奖学金金额基于此综合得分，如下所示：

| 综合得分 (s) | 奖学金金额 |
|---|---|
| 4 < s < 5 | $1000 |
| 5 <= s < 6 | $2500 |
| s >= 6 | $5000 |

编写一个程序，询问用户的 SAT 分数和 GPA，并打印出他们获得的奖学金金额。

- 5) 编写一个双人猜数字游戏，两名玩家都猜一个 1 到 100 之间的数字。程序应随机生成“秘密数字”。获胜者的确定方式如下：

如果两名玩家猜的数字相同，则第一名玩家获胜。如果一名玩家的猜测比另一名玩家更接近，则该玩家获胜。如果两名玩家的猜测偏差值相同，则猜较小数字的玩家获胜。

例如，如果秘密数字是 71，两名玩家的猜测分别是 64 和 77，则猜 77 的玩家获胜，因为 77 - 71 = 6 且 71 - 64 = 7。或者，如果秘密数字是 45，两名玩家的猜测分别是 36 和 54，则猜 36 的玩家获胜，因为 45 - 36 = 9，54 - 45 = 9，且 36 小于 54。

- 6) “Computers R Us”的销售员根据销售额获得奖金。具体来说，他们每月前 10 台电脑每台获得 $10，接下来的 10 台每台获得 $20，之后每台获得 $40。例如，如果一名销售员卖出 15 台电脑，前 10 台获得 $100，接下来的 5 台获得 $100，总共 $200。或者，如果一名销售员卖出 22 台电脑，他们将获得 $380 的奖金。编写一个程序，询问用户卖出了多少台电脑，并打印出当月的奖金。

- 7) 编写一个程序，计算用特定原材料可以制作多少壶柠檬水。要求用户输入制作一壶柠檬水所需的糖茶匙数和柠檬数量。接着，询问用户可用于制作柠檬水的糖茶匙总数和柠檬总数。使用这些信息计算可以制作的完整柠檬水壶数，并打印制作这些柠檬水后剩余的原材料（糖茶匙数和柠檬数量）。

- 8) 两家竞争公司为购买麦片盒提供不同的批量购买计划。前 100 盒按一个价格点计算，接下来的 1000 盒按第二个价格点计算，之后的所有盒子按第三个价格点计算。要求用户输入两家公司的三个价格点以及他们想要购买的盒子数量。程序应打印出应该选择哪家公司以及购买费用是多少。如果两家公司价格相同，可以任选其一。请参考下面显示的两家公司的价格点：

| 公司 | 前 100 盒价格 | 接下来的 1000 盒价格 | 剩余盒子价格 |
|---|---|---|---|
| 1 | $2.99 | $1.99 | $1.50 |
| 2 | $2.50 | $2.25 | $1.75 |

如果我们从公司 1 购买 2000 盒麦片，花费为 100*$2.99 + 1000*$1.99 + 900*$1.50 = $3639。如果我们从公司 2 购买相同数量的盒子，花费为 100*$2.50 + 1000*$2.25 + 900*$1.75 = $4075。因此，在这种情况下，我们应该选择公司 1。

- 9) 在 C 行星上，闰年出现在每个能被 7 整除的年份，但不能被 35 或 77 整除的年份除外。（因此，C 行星上 0 年后的前十个闰年是：7、14、21、28、42、49、56、63、84 和 91。）编写一个程序，提示用户输入一个年份（正整数），并打印出该年份是否是 C 行星上的闰年。

- 10) 编写一个程序，判断 Anna 和 Bob 是否同时在餐厅。分别询问用户 Anna 和 Bob 到达和离开餐厅的时间。（用户应以午夜后的分钟数回答，并假设两人当天到达和离开。）判断 Anna 和 Bob 是否同时在餐厅，如果是，重叠了多少分钟。例如，如果 Anna 在午夜后 720 分钟到达，午夜后 800 分钟离开，Bob 在午夜后 600 分钟到达，午夜后 740 分钟离开，他们在餐厅一起待了 20 分钟。（注意：如果 Bob 离开的时间正好是 Anna 到达的时间，则他们不算同时在餐厅。）




# 重复

## 8.1 while 循环

### 动机

使用当前工具集，多次重复一条简单语句非常乏味。目前我们打印十次 'I love C Programming!' 的唯一方法如下：

```
printf("I love C Programming!");
printf("I love C Programming!");
printf("I love C Programming!");
printf("I love C Programming!");
printf("I love C Programming!");
printf("I love C Programming!");
printf("I love C Programming!");
printf("I love C Programming!");
printf("I love C Programming!");
printf("I love C Programming!");
```

使计算机强大的部分在于其快速重复许多指令的能力。但是，显然，像上面这样手动多次复制指令集会让任何人都讨厌 C 语言。幸运的是，C 语言为我们提供了多种重复工具，我们只需指定想要重复的语句以及确定重复次数的方式。

### 定义

while 循环是 C 语言中三种循环中最简单的一种。循环语法如下：

```
while (<Boolean expression>)
stmt;
```

其执行方式如下：

- 1) 求值布尔表达式
- 2) 如果为真，执行该语句，然后返回步骤 1。
- 3) 否则，继续执行 while 语句之后的内容。

重复的关键在于，如果布尔表达式为真，在完成语句后，我们会再次检查布尔表达式，而不是继续执行。（在 if 语句中，我们会继续执行。）

在上一章中，我们介绍了语句块。在 while 循环体中包含单条语句的情况非常罕见。因此，我们编写的几乎所有 while 循环实际上都如下所示：

```
while (<Boolean expression>) {
    stmt1;
    stmt2;
    ...
    stmt_n;
}
```

如前一章所述，在本应使用花括号时省略它们会导致代码运行方式与预期不同。不幸的是，即使省略了花括号，代码通常仍能编译。有些 C 程序员在编写的每个 while 循环（和其他循环）中始终使用语句块，即使循环体只包含一条语句。

使用上面所示的框架，我们执行以下操作：

- 1) 求值布尔表达式。
- 2) 如果为真，按顺序执行 stmt1 到 stmtN，然后返回步骤 1。
- 3) 否则，继续执行 while 语句之后的内容。

### 流程图表示

下面是表示以下代码段的流程图：

```
while (<Boolean expression>) {
    stmt1;
    stmt2;
}
stmt3;
```

![](img/bbbd8c71a6bd5bba7787e429c04163d6_229_0.png)

### 十次输出 "I love C Programming"

现在，借助 while 循环，我们可以更简洁地编写打印十次 "I love C Programming" 的代码。

我们首先意识到，必须利用循环结构使其能够“计数”。也就是说，在循环的每次运行中，我们必须有某种方式来“记住”已经打印了多少次消息。为此，我们将使用一个作为计数变量的整数。在任何时刻，它都只表示我们打印了多少次消息。

让我们看看完成此任务的程序：

```
#include <stdio.h>

#define NUM_TIMES 10

int main() {
    int count = 0;

    while (count < NUM_TIMES) {
        printf("I love C Programming!\n");
        count = count + 1;
    }

    return 0;
}
```

现在，让我们跟踪一下我们的程序。在开始时，内存图如下所示：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_230_0.png)

此时，count 小于 NUM_TIMES，因此布尔表达式求值为真，我们继续进入循环并打印

```
I love C Programming!
```

紧接着，我们需要更改 count 以表示我们已经打印了一次消息。此时 count 为 0，因此 count + 1 求值为 1。于是，我们将 count 改为 1：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_230_1.png)

接下来，由于我们到达了循环体的末尾，我们回到循环顶部并检查布尔表达式。这次，count 为 1，仍然小于 NUM_TIMES。因此，我们第二次进入循环，第二次打印短语，然后更改 count。这次 count 为 1，因此 count + 1 求值为 2，于是我们将变量 count 改为 2。希望到现在你会注意到，任何形式的语句

```
<var> = <var> + 1;
```

都只是给变量加一。从此，我们回到检查布尔表达式，并以同样的方式继续。最终，我们会得到如下输出：

```
I love C Programming!
I love C Programming!
I love C Programming!
I love C Programming!
I love C Programming!
I love C Programming!
I love C Programming!
I love C Programming!
I love C Programming!
I love C Programming!
```

此时变量 count 等于 9。此时，我们检查布尔表达式，发现 count（即 9）小于 NUM_TIMES。然后我们第十次打印消息。接着，我们将 count 从 9 改为 10：

```
count [ 10 ]
```

此时，当我们检查布尔表达式时，它为假，因为 count（即 10）不小于 NUM_TIMES。因此，我们退出循环并继续执行 return 0 语句，该语句终止程序。

总的来说，详细检查这个程序后，应该很清楚我们可以使用相同的通用结构来执行任意一组语句指定次数：

```
int count = 0;
while (count < NUM_TIMES) {
    // Insert code to be repeated here.
    count = count + 1;
}
```

其中 NUM_TIMES 设置为代码块要重复的次数。

### 带有变体的 "I love C Programming"

想象一下，我们不想每次都输出相同的字符串，而是希望将列表作为编号列表打印出来。也就是说，输出的前几行将如下所示：

- 1. I love C Programming!
- 2. I love C Programming!

我们的程序只需做非常微小的调整。事实上，我们可以对 printf 语句做如下微小更改：

```
printf("%d. I love C Programming!\n", count++);
```

关键思想是，现在，由于这一行中有一个基于变量的表达式，在不同的循环迭代中，会打印出略有不同的内容。特别是，第一次循环时，count 为 0。表达式 count+1 求值为 1，这正是被打印的内容。

请注意，在 printf 中仅写出表达式 count+1 并不会实际更改 count 的值。相反，count 保持为 0，但我们打印的不是 count，而是比当前 count 值大一的值。语句

```
count = count + 1;
```

在下一行中仍然需要才能实际更改 count。

请注意，这不是解决问题的唯一方法。考虑以下程序，它与上述想法略有不同，但仍能输出正确的编号列表：

```
#include <stdio.h>

#define NUM_TIMES 10

int main() {
    int count = 1;

    while (count <= NUM_TIMES) {
        printf("%d. I love C Programming!\n", count);
        count = count + 1;
    }

    return 0;
}
```

或者，以下第三种变体也可以：

```
#include <stdio.h>

#define NUM_TIMES 10

int main() {
    int count = 0;

    while (count < NUM_TIMES) {
        count = count + 1;
        printf("%d. I love C Programming!\n", count);
    }

    return 0;
}
```

重要的是要意识到，问题可以用不同的方式解决，即使是像这样简单的问题。在我们的原始解决方案中，我们使用了基于 0 的计数系统，将计数变量从 0 开始。因为我们的计数变量从 0 开始，但输出从 1 开始，所以我们必须调整输出到屏幕上的值（count + 1）。在第二个示例中，我们选择使用基于 1 的计数系统，以便可以直接输出 count。最后，在第三个示例中，我们发现通过更改循环中语句的顺序，我们可以使用基于 0 的计数系统，并且直接输出 count 的值。




所有这些都表明，在处理循环时，注意细节和一致性非常重要。将 count 设置为 0 或 1 都可以，但代码的其余部分必须与此起始值保持一致。同样，输出 count 或 count+1 也可以，只要代码的其余部分保持一致。（注：在某些情况下，我们会发现基于 0 的计数系统更自然，而在其他情况下，我们会更喜欢基于 1 的系统。）

此外，本示例与前一个示例的关键区别在于，我们在循环主体中使用了一个用于计数的变量。这个特定示例是这种情况中最简单的示例，因为我们只是输出计数变量的值。

考虑编写输出以下数字序列的程序：

- 2, 4, 6, 8, ..., 100
- 1, 3, 5, 7, ..., 99
- 2, 4, 8, 16, ..., 1024

你能找到一种方法，用计数变量来表示输出吗？

## 示例：将 1 到 100 的数字相加

现在让我们看一个稍微困难一点的示例，该示例在循环内部使用计数变量。

考虑将 1, 2, 3, 4, ..., 100 这些数字相加。如果你要手动完成这项任务，你会从 0 开始一个计数器，加上 1 得到 1，然后加上 2 得到 3，然后加上 3 得到 6，然后加上 4 得到 10，以此类推。

让我们使用 while 循环来自动化这项任务。

我们需要一个类似于前示例中 count 的计数变量。但是，我们还需要一个跟踪运行总和的变量。让我们将这个变量称为 sum。任何保持运行总计的变量都称为累加器变量。累加器变量背后的理念至关重要。它在许多实际程序中被使用。

让我们看看解决这个问题的程序，并仔细跟踪前几个步骤：

```
#include <stdio.h>
#define MAX_TERM 100
int main() {
    int sum = 0, count = 1;
    while (count <= MAX_TERM) {
        sum = sum + count;
        count = count + 1;
    }
    printf("The total is %d.\n", sum);
    return 0;
}
```

在程序开始时，循环开始之前，内存如下所示：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_234_0.png)

最初，while 循环的布尔表达式为真，因为 count（值为 1）小于或等于 MAX_TERM。现在我们遇到了关键的代码行：

```
sum = sum + count;
```

目前，sum 为 0，count 为 1，相加得到 1。然后将此值存回变量 sum：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_234_1.png)

接下来，我们将 count 增加 1，现在我们的图片如下所示：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_234_2.png)

然后我们再次检查布尔表达式，发现它为真。此时，我们已将 1 加到总数中，并准备加上 2。现在，我们遇到了这一行

```
sum = sum + count;
```

这次 sum 为 1，count 为 2，两者相加等于 3。此值存储在 sum 中。然后，我们在这一行之后给 count 加 1，count 变为 3：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_234_3.png)

现在，我们已将 1 和 2 相加，并等待加上下一个数字 3。布尔表达式仍然为真，因此我们将 sum 和 count 相加得到 6，然后将 sum 更改为 6。接着给 count 加 1，使其变为 4：

| 变量 | 值 |
|------|-----|
| count | 4 |
| sum | 6 |

此时，希望可以看出规律。在每次循环迭代结束时，sum 表示从 1 到 count-1 的所有数字之和，而 count 是下一个要加到 sum 中的值。累加器变量背后的关键思想是，你必须将其初始化为 0，然后每次想要向其中添加内容时，都使用以下格式的一行：

```
<accum var> = <accum var> + <expr to add in>;
```

无论哪个变量是累加器变量，都是使用赋值语句来设置的变量。它被设置为变量的旧值加上需要添加的任何值。

在我们的示例中，如果在最后一次循环迭代之前，变量的状态如下：

| 变量 | 值 |
|------|-----|
| count | 100 |
| sum | 4950 |

现在，我们去检查布尔表达式，发现 count 仍然小于或等于 MAX_TERM（两者均为 100），因此我们最后一次进入循环。我们将 sum 和 count 相加得到 5050，然后将 count 更新为 101：

| 变量 | 值 |
|------|-----|
| count | 101 |
| sum | 5050 |

现在，当我们检查布尔表达式时，它为假。我们退出循环并打印 sum。为了更好地理解这个示例，添加以下行：

```
printf("%d, sum = %d\n", count, sum);
```

作为循环体的最后一行，并根据需要调整 MAX_TERM：

```
while (count <= MAX_TERM) {
    sum = sum + count;
    count = count + 1;
    printf("count = %d, sum = %d\n", count, sum);
}
```

当程序无法正常工作时，插入像这样的简单 printf 语句可以帮助发现问题。寻找错误的这个过程称为调试。虽然插入打印语句不是调试的理想方式，但它是最简单的方法，并推荐给初学者。关于调试将在后面提到更多内容。在这个特定示例中，printf 是为了帮助理解，以便我们可以看到每次循环迭代结束时每个变量的值。

现在，考虑修改此程序，使其计算 1, 3, 5, ..., 99 这些数字的和。我们只需将 MAX_TERM 改为 99，并将循环更改如下：

```
while (count <= MAX_TERM) {
    sum = sum + count;
    count = count + 2;
}
```

这里的关键区别是，count 不再表示循环运行了多少次。相反，count 只是表示下一个要加的数字。

另一种方法将循环编辑如下：

```
while (2*count-1 <= MAX_TERM) {
    sum = sum + (2*count - 1);
    count = count + 1;
}
```

在这种方法中，count 跟踪循环运行了多少次，但当我们需要访问当前项时，我们使用一个关于 count 的表达式（2*count - 1），它等于该项。

如前所述，编程问题可以用多种不同的方式解决。熟练操作循环中的计数变量（如这些示例所示）很重要，以便程序员可以解决不同类型的问题。

## 哨兵控制循环

我们迄今看到的每个循环都是计数循环。也就是说，使用一个变量来跟踪循环运行了多少次，并且循环在运行特定次数后终止。

现在考虑一个略有不同的问题：将一系列数字相加，直到输入 0。在这个问题中，0 被视为哨兵值，因为它表示结束循环的触发器。（循环退出不是因为运行了特定次数，而是因为某个值，即哨兵值，已被触发。）

与前一个问题一样，我们需要使用累加器变量 sum。我们还需要使用第二个变量来读取每个数字。在这个示例中，我们将此变量称为 number。现在，我们必须将每个值读入变量 number，直到该变量等于 0（这意味着只要 number 不等于 0，我们的循环就会运行）。让我们看看程序：

```
#include <stdio.h>

int main() {
    int sum = 0, number;
    printf("Enter your list, ending with 0.\n");
    scanf("%d", &number);

    while (number != 0) {
        sum = sum + number;
        scanf("%d", &number);
    }

    printf("The sum of your numbers is %d.\n", sum);
    return 0;
}
```

让我们跟踪用户输入 7, 5, 14 和 0 的示例。在第一次 scanf 之后，变量的状态如下：

| number | 7 |
|--------|---|
| sum | 0 |

由于 number 不是 0，因此进入循环。将 sum 和 number 的当前值相加得到 7，我们将 sum 设置为 7。然后，我们读取下一个数字 5：

| number | 5 |
|--------|---|
| sum | 7 |

再次，number 不是 0，因此我们再次进入循环。将 sum 和 number 相加得到 12，我们将 sum 设置为 12。然后我们将 14 读入 number：

| number | 14 |
|--------|---|
| sum | 12 |





由于 number 不是 0，循环再次进入，sum 和 number 相加得到 26，存储在 sum 中，下一个读入 number 的值为 0：

| number | 0 |
|--------|---|
| sum | 26 |

现在，当我们检查布尔条件时，其值为 false，循环退出。然后，打印 sum 的值 26。

## 猜数字游戏示例

许多小孩子玩的一个常见游戏是猜一个 1 到 100 之间的数字。每次猜测后，选出秘密数字的人会告诉猜测者他们的猜测是太低还是太高。游戏持续进行，直到猜测者猜中数字。游戏的自然目标是尽量减少猜中数字所需的猜测次数。

在这个示例中，“计算机”将扮演生成秘密数字的人的角色，用户将是猜测者。我们将简单地输出猜中数字所用的猜测次数。

与前一个示例一样，由于我们不知道循环会运行多少次，我们将检查一个触发条件以退出循环。特别是，只要用户的猜测不等于秘密数字，我们的循环就必须继续。

需要一个变量来存储秘密数字和用户的猜测。将使用前一章讨论的 rand 函数来帮助生成随机数。

基本策略如下：

- 1) 生成一个秘密数字
- 2) 设置用户已进行的猜测次数
- 3) 循环直到用户的猜测等于秘密数字
  - a) 提示用户输入猜测
  - b) 读取一个猜测
  - c) 输出适当的消息
  - d) 更新猜测计数器
- 4) 输出用户猜中秘密数字所用的步数。

这是程序：

```c
#include <stdio.h>
#include <time.h>

#define MAX_VAL 100

int main(void) {
    int secret, num_guesses = 0, guess=-1;

    srand(time(0));

    secret = 1 + rand()%MAX_VAL;

    while (guess != secret) {
        printf("Enter your guess.(1 to %d)\n", MAX_VAL);
        scanf("%d", &guess);

        if (guess == secret)
            printf("You win!\n");
        else if (guess < secret)
            printf("Your guess is too low. Try again!\n");
        else
            printf("Your guess is too high. Try again!\n");

        num_guesses = num_guesses + 1;
    }

    printf("You won with %d guesses.\n", num_guesses);
    return 0;
}
```

这是第一个在循环内部包含 if 语句的示例。由于 if 语句是普通语句，放在循环中完全没问题。在这个特定示例中，我们保证最初会进入循环，因为 guess 被设置为 -1，这保证不等于秘密数字，而秘密数字保证在 1 到 100 之间。

当我们读取第一个猜测时，需要决定向用户输出哪条消息。有三种可能性，因此我们使用嵌套 if 来输出适当的消息。最后，我们在整个循环中使用 num_guesses 作为计数变量。当用户输入正确的猜测时，将打印 "你赢了！"，总猜测次数将被更新，当再次检查布尔表达式时，循环将退出并打印正确的总猜测次数。

## 示例：使用标志控制循环重写的猜数字游戏

控制循环的另一种常用技术是标志控制循环。简单来说，标志是一个用于跟踪是否应进入循环的变量。使用标志的常见方法是在任务未完成时将其设置为 0，以指示循环应继续，然后在任务完成时将其设置为 1。这种通用技术可用于多种场景。

以下是使用标志控制循环重写的猜数字游戏。对这个版本做了一些其他更改以精简代码：

```c
#include <stdio.h>
#include <time.h>

#define MAX_VAL 100

int main(void) {
    int secret, num_guesses = 0, guess=-1;
    int done = 0;

    srand(time(0));

    secret = 1 + rand()%MAX_VAL;

    printf("Enter your guess.(1 to %d)\n", MAX_VAL);

    while (!done) {
        scanf("%d", &guess);

        if (guess == secret) {
            done = 1;
        } else if (guess < secret) {
            printf("Your guess is too low. Try again!\n");
        } else {
            printf("Your guess is too high. Try again!\n");
        }
        num_guesses = num_guesses + 1;
    }

    printf("You won with %d guesses.\n", num_guesses);
    return 0;
}
```

关键在于，当我们意识到已经做出了正确的猜测时，必须将标志 done 设置为 1，以指示在完成此次迭代后循环不会再运行。由于 0 为 false，1 为 true，因此无需将 done == 0 作为 while 循环的布尔表达式。

## 8.2 do-while 循环

### 定义

基本 do-while 循环的语法如下：

```
do
stmt;
while (<Boolean expression>);
```

通常，循环体将包含多条语句，因此通常会使用复合语句：

```
do {
stmt1;
stmt2;
...
stmtn;
} while (<Boolean expression>);
```

该结构的解释如下：

- 1) 按顺序执行所有语句 stmt1 到 stmt n。
- 2) 检查布尔表达式。如果为 true，返回步骤 1。
- 3) 如果表达式为 false，则继续执行。

因此，在这个循环中，布尔表达式在循环的末尾而不是开头进行检查。这确保至少会发生一次循环迭代。（普通 while 循环并非如此。）

### 流程图表示

以下是与下面代码段对应的流程图：

```
do {
stmt1;
stmt2;
} while (<Boolean expression>);
stmt3;
```

![](img/bbbd8c71a6bd5bba7787e429c04163d6_242_0.png)

流程图清楚地表明，我们首先执行语句而不检查条件，仅在最后检查它。

### 猜数字游戏重写

由于猜数字游戏中的用户必须至少猜一次，这个程序非常适合使用 do-while 循环而不是 while 循环。

程序的大部分内容将完全相同，除了循环语法以及为使程序与新设计保持一致所需的一些小细节。

```c
#include <stdio.h>
#include <time.h>

#define MAX_VAL 100

int main() {
    int secret, num_guesses = 0, guess;

    srand(time(0));
    secret = 1+rand()%MAX_VAL;

    printf("Enter your guess.(1 to %d)\n", MAX_VAL);

    do {
        scanf("%d", &guess);
        num_guesses = num_guesses + 1;

        if (guess < secret)
            printf("Your guess is too low. Try again!\n");
        else if (guess > secret)
            printf("Your guess is too high. Try again!\n");
    } while (guess != secret);

    printf("You won in %d guesses.\n", num_guesses);

    return 0;
}
```

由于循环条件检查的位置，这个版本不需要将 guess 设置为 -1，因为它将在检查循环条件之前由用户的第一个猜测初始化。

正如本示例所示，在循环体必须至少运行一次的情况下，编写 do-while 循环可能更简洁，这样就不需要在循环内外重复代码行了。

## 8.3 for 循环

### 定义

大多数“计数”循环实际上是作为 for 循环而不是 while 循环编写的。以下是一般语法：

```
for (<init stmt>; <boolean expression>; <inc stmt>)
    stmt;
```

计算机执行 for 循环的方式如下：

- 1) 执行初始语句。
- 2) 求值布尔表达式。
- 3) 如果为 true，则执行 stmt 后跟增量语句。然后返回步骤 2。
- 4) 如果布尔表达式为 false，则语句执行完毕，继续执行 for 循环后面的代码。

虽然初始语句和增量语句可以是任何常规 C 语句，但通常初始语句将计数变量设置为其初始值，而增量语句为下一次循环迭代更改计数变量。

与之前的循环结构一样，大多数时候，for 循环的主体包含多条语句组成的语句块：

```
for (<init stmt>; <boolean expression>; <inc stmt>) {
    stmt1;
    stmt2;
    ...
    stmtN;
}
```

这正如人们所想象的那样——如果布尔表达式为 true，则所有语句 stmt1 到 stmtN 会按顺序执行，然后才到达增量语句。

需要注意的是，该结构中必需的部分只有关键字 for、括号和两个分号。因此，

```
for (;;)
    stmt;
```

这是完全合法的，并且经常被 C 程序员使用。

### 流程图表示

以下是下面所示通用代码段的流程图表示：

```
for (<init stmt>; <boolean expression>; <inc stmt>) {
    stmt1;
    stmt2;
}
stmt3;
```





![](img/bbbd8c71a6bd5bba7787e429c04163d6_245_0.png)

## 我爱 C 语言编程

With this new construct, a counting loop, our first two while loop examples become simplified. Here are code segments that execute the first two while loop examples:

```
int count;
for (count=0; count<10; count=count++)
    printf("I love C Programming!\n");
```

```
int count;
for (count=0; count<10; count=count++)
    printf("%d. I love C Programming!\n", count+1);
```

请注意，如果我们按照循环规则，完全像处理 while 循环那样逐步执行，我们将执行完全相同的指令序列并得到完全相同的输出。请回顾，count++ 是 count = count+1 的简写形式，如第 6.11 节所述。

## 简写赋值

一般来说，正如我们所见，更新变量值的典型做法是向其加上某个值。此外，我们还可以从变量中减去某个值、将变量乘以某个值、将变量除以某个值，或对变量取模。

这些操作都采用以下通用语法：

```
<var> = <var> <op> <expression>;
```

C 语言为任何这种形式的语句提供的等效简写表示如下：

```
<var><op>= <expression>
```

因此，语句

```
count = count + 2*x + 1;
```

可以重写为

```
count += 2*x + 1;
```

运算符 += 的优先级低于任何常规算术运算符，因此无需在表达式 2*x + 1 周围加括号。虽然不需要，但加上这些括号也是完全可以的。一般来说，如果你记不住优先级规则，就按需要的运算顺序在表达式周围加上括号即可。

## 求和示例再探

使用 for 循环，求和示例也变得更加简单：

```
#include <stdio.h>

#define MAX_TERM 100

int main() {
    int sum = 0, count;

    for (count = 1; count <= MAX_TERM; count++)
        sum += count;

    printf("The total is %d.\n", sum);
    return 0;
}
```

请注意，我们的简化使循环体只包含一条语句，因此不再需要语句块。此外，从视觉上看 for 循环，很容易看出我们正在从 1 计数到 MAX_TERM，并将每个项加到 sum 中。本质上，for 循环中的三个部分提供了关于循环结构所需的所有信息：从哪里开始、到哪里结束，以及每次循环迭代后变化多少。

例如，我们可以修改上面的示例，将 1、3、5、...、99 相加，如下所示：

```
for (count = 1; count <= MAX_TERM; count+=2)
    sum += count;
```

注意：我们还应将 MAX_TERM 改为 99。

希望这些示例能清楚地说明，for 循环增强了几乎任何“计数”循环的可读性，因为所有与循环运行次数相关的信息都位于同一位置。

还应注意的是，良好的编程风格是：除了在增量语句中，绝不在其他地方更改计数变量的值。虽然计数变量可以且应该在循环体中使用，但不应在那里更改它，因为这会使确定循环运行次数变得困难得多。

## 小费表示例

许多人在餐厅计算小费时感到烦恼。为了帮助这些人，我们可以编写一个程序来创建自定义小费表。该表将列出美元金额，可能从 10 到 100，以及每个金额对应的小费。对于这个特定示例，我们将使用 15% 作为小费百分比，但这将是一个可以轻松更改的常量。

请注意，这个程序与我们依次打印每个数字的程序类似。唯一的区别是我们需要连同每个数字一起打印小费。也就是说，我们必须将计数变量（将代表餐费的美元数）乘以小费百分比。

以下是程序：

```
#include <stdio.h>

#define TIP_RATE 0.15
#define MIN_PRICE 10
#define MAX_PRICE 100

int main(void) {
    int price;
    double tip_amt;

    printf("Price\tTip\n");
    for (price = MIN_PRICE; price <= MAX_PRICE; price++) {
        tip_amt = price*TIP_RATE;
        printf("$%d\t$%.2f\n", price, tip_amt);
    }

    return 0;
}
```

这里的关键思想是，我们在循环体中同时使用循环计数变量和关于它的表达式。

以下是该程序的一些自然扩展：

- 1) 从用户处读取小费率、最低价格和最高价格，而不是将它们定义为常量。
- 2) 按不同的美元增量打印图表（例如每 $2 或 $5 美元）。

## 在数字列表中查找最大值（或最小值）

编程中非常常见的任务是确定一组数字中的最大值或最小值。考虑以下示例，我们要求用户输入一组考试成绩，然后打印出最高分。关键思想是保留一个存储当前已见最大值的变量（最初将是输入的第一个值！）。然后，在读取新数字时，检查它们是否大于当前最大值。如果是，则更新最大值以反映这一新信息。

以下是程序：

```
#include <stdio.h>

int main() {
    int numtests, score, max, i;

    printf("How many scores do you need to enter?\n");
    scanf("%d", numtests);

    printf("Please enter each score.\n");
    scanf("%d", &max);

    for (i=1; i<numtests; i++) {
        scanf("%d", &score);

        if (score > max)
            max = score;
    }

    printf("The highest test score was %d.\n", max);
    return 0;
}
```

在这个解决方案中，有几点需要注意：

- 1) 我们直接将第一个分数读入变量 max，因为在一开始，这就是已见的最大值。
- 2) 我们的计数变量名为 i。这是 C 程序员中非常常见的约定。如果需要，j 和 k 也用作第二和第三个计数变量。
- 3) 我们将 i 初始化为 1，以表示我们已经读入了一个值。通常，这个循环会从 0 开始，作为一个基于 0 的循环。我们可以从布尔表达式中看出这一点，因为它要求 i 严格小于 numtests。

让我们逐步跟踪这个程序，以便发现它是如何工作的。对于这个示例，假设用户输入了以下 5 个考试成绩：78、93、74、94 和 89。

在循环开始之前，我们的情况如下：

| numtests | 5 | max | 78 |
|---|---|---|---|
| score | ? | i | ? |

进入循环时，我们将 i 设置为 1，检查布尔条件（为真），并进入循环。我们用 scanf 读取 93，现在我们的情况是：

| numtests | 5 | max | 78 |
|---|---|---|---|
| score | 93 | i | 1 |

接下来，我们执行 if 语句，发现 score 大于 max，这意味着我们必须将 max 的值更改为 93。基本上，如果我们读入的新数字高于迄今所见的数字，我们必须更新迄今所见的最佳值：

| numtests | 5 | max | 93 |
|---|---|---|---|
| score | 93 | i | 1 |

现在，我们回到循环顶部并执行增量语句，将 i 更改为 2。这仍然小于 numtests，因此我们将 74 读入 score：

| numtests | 5 | max | 93 |
|---|---|---|---|
| score | 74 | i | 2 |

当我们将 score 与 max 比较时，它不更大，因此我们不进入 if 语句。然后我们回到顶部并将 i 递增到 3。然后我们读取下一个分数 94：

| numtests | 5 | max | 93 |
|---|---|---|---|
| score | 94 | i | 3 |

由于 score 现在大于 max，我们将把 max 更改为 94。然后我们将更新 i 到 4：

| numtests | 5 | max | 94 |
|---|---|---|---|
| score | 94 | i | 4 |

我们进入最后一次循环迭代，因为 i 仍然小于 numtests。我们将 89 读入 score：

| numtests | 5 | max | 94 |
|---|---|---|---|
| score | 89 | i | 4 |

由于 score 不大于 max，我们结束循环迭代，然后将 i 更改为 5：

| numtests | 5 | max | 94 |
|---|---|---|---|
| score | 89 | i | 5 |

现在，当我们检查布尔条件时，它为假，我们退出循环。max 中存储的值 94 确实代表输入的最高考试分数。

以下是值得考虑的该程序的一些自然扩展：

- 1) 在列表中查找最小的考试分数。
- 2) 打印最大考试分数以及它在列表中出现的次数。

## 逗号运算符

逗号允许我们分隔两条语句，有时用于 for 循环。特别是，如果我们需要在整个循环中初始化和/或递增两个变量，可以用逗号分隔我们的两条语句：

```
i = 1, j = 1;
```

考虑一个程序，我们想要打印 2 的幂的图表，它大致如下开始：

```
n   2 to the n
0   1
1   2
2   4
3   8
```



我们可以存储两个变量，一个用于存储 n，一个用于存储 2^n，并分别适当递增。第一个变量每次加 1 递增，第二个变量每次翻倍递增。

这里是程序：

```
#include <stdio.h>

#define MAX_N 10

int main() {
    int n, ans;

    printf("\n\t2 to the n\n");
    for (n=0, ans=1; n <= MAX_N; n++, ans*=2)
        printf("%d\t%d\n", n, ans);

    return 0;
}
```

因此，逗号运算符允许我们分隔两个初始化或递增语句，以便将所有这些语句都放在 for 循环行中。尽管在语法上是有效的，但在任何一个子句中放置超过两个由逗号分隔的语句不是良好的编程风格。这会使代码过于杂乱，难以阅读。

## 8.4 循环控制元素

### 动机

尽管我们已经学习了所有不同的循环元素，但偶尔循环很难设计，以便它们正确执行我们想要的操作。有两条语句可以帮助我们处理棘手的循环情况：break 和 continue。第三条语句 goto 存在于 C 语言中，但初学者经常滥用它，本节将不予讨论。

### Break

偶尔，我们可能身处循环中，但遇到一种情况，想要立即退出循环，而不是等待循环运行完毕。break 语句正是允许我们这样做。每当我们在循环内部遇到 break 语句时，控制权会立即转移到循环结束后的位置。

显然，由于我们并不总是希望跳出循环，因此 break 语句几乎总是出现在循环内部的 if 语句中。

### 使用 break 的替代循环设计

一些 C 程序员不喜欢在循环开始处检查循环条件。相反，他们按如下方式设置每个循环：

```
while (1) {

}
```

并使用 break 语句在想要时退出循环。类似于：

```
while (1) {
    stmt1;
    ...
    if (<exit condition1>)
        break;
    stmt2;
    ...
    if (<exit condition2>)
        break;
    stmt3;
    ...
}
```

### 流程图表示

例如，请考虑以下代码段及其流程图表示：

```
while (<bool expr1>) {
    stmt1;
    if (<bool expr2>)
        break;
}
stmt2;
stmt3;
```

![](img/bbbd8c71a6bd5bba7787e429c04163d6_254_0.png)

### 质数测试示例

质数是指只能被 1 和它本身整除的数。测试一个数是否为质数的标准方法是尝试从 2 开始依次除以每个数，看是否有余数。如果这些数中的任何一个能整除它（即没有余数），那么该数就不是质数。

在以下程序中，我们将提示用户输入一个数字，然后判断它是否为质数。一旦找到一个能整除用户输入数字的数，就不需要再尝试其他除法了。

```
#include <stdio.h>

int main() {
    int i, n;
    printf("Please enter a number greater than 1.\n");
    scanf("%d", &n);
    for (i=2; i<n; i++)
        if (n%i == 0)
            break;
    if (i < n)
        printf("Your number is NOT prime.\n");
    else
        printf("You entered a prime number!\n");
    return 0;
}
```

这里的关键思想是，我们依次尝试用 2、3 等除以 n。如果我们找到一个小于 n 且能整除 n 的数，我们就立即 break。这意味着，我们不再回到循环顶部去计算 i++，而是立即跳到循环后的下一条语句，即 if 语句。本质上，当 i 等于第一个大于 1 且能整除 n 的值时，我们就立即停止循环。如果我们从未找到这样的值，循环将运行完毕，退出循环时 i 将等于 n。

### Continue

Continue 与 break 非常相似，区别在于它不是完全退出循环，而是简单地跳过当前循环迭代的其余部分并返回循环顶部。如果输入值无法处理且需要新的输入值，这可能是所希望的。

### 流程图表示

例如，请考虑以下代码段及其流程图表示：

```
while (<bool expr1>) {
    stmt1;
    if (<bool expr2>)
        continue;
    stmt2;
}
stmt3;
```

![](img/bbbd8c71a6bd5bba7787e429c04163d6_255_0.png)

请注意，与说明 break 用法的流程图相比，这个流程图只做了一处微小的更改。

### 读取有效测试分数示例

在以下示例中，我们将从用户处读取前 n 个有效测试分数并计算它们的总和。每当用户输入无效分数时，我们将简单地忽略它。我们将使用 if 语句来筛选掉无效的测试分数，并在这些情况下使用 continue。

这里是程序：

```
#include <stdio.h>

int main() {
    int n, score, sum = 0;

    printf("How many valid test score to enter?\n");
    scanf("%d", &n);

    printf("Enter your scores, separated by a space.\n");
    printf("Invalid scores will be ignored.\n");
    int count = 0;

    while (count < n) {
        scanf("%d", &score);
        if (score < 0 || score > 100)
            continue;

        count++;
        sum = sum + score;
    }

    printf("Your valid scores add to %d.\n", sum);
    return 0;
}
```

在这里，每当我们读取到无效分数时，我们就不处理它。也就是说，我们返回循环顶部，以便开始获取下一个分数的过程，而不计算这个分数。

## 8.5 菜单驱动程序

### 动机

许多应用程序为用户列出一组选项，并让用户从中选择。执行该选择后，用户会再次看到选择菜单。这会持续下去，直到用户从菜单中选择退出选项。

使用带有嵌套 if 语句的标准循环，我们可以为遵循此模式的任何程序提供一个通用框架。

### 基本布局

基本布局如下：

```
// Print out menu
// Read in the user's choice

while (choice != quit) {

   if (choice == 1) {
      // Execute option 1
   } else if (choice == 2) {
      // Execute option 2
   }
   ...

   // Print out menu
   // Read in user's choice
}
```

在 while 循环底部重新提示用户输入菜单选择至关重要。如果不这样做，会导致无限循环。

### 流程图表示

下面是一个表示带有两个选项的菜单驱动程序控制流的流程图。设 while 循环完成后的语句为 stmt：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_258_0.png)

基本上，这个框架允许用户输入众多选项之一，执行该选项，然后获得一个新的菜单选择来执行。它可以非常容易地扩展到任意数量的选择。

### 银行示例

让我们来看一个菜单驱动程序的示例，它允许用户使用银行的基本功能。用户将以初始余额 0 启动程序，然后会看到以下选项：

- 1) 存款
- 2) 取款
- 3) 计算账户利息
- 4) 打印当前余额

再次，我们会很快注意到，银行余额只不过是一个累加器变量。对银行余额的每个操作都作用于它，无论是向其中添加某物、从中减去某物，还是将其乘以某物。

由于我们想专注于本程序的菜单驱动方面，因此不会进行任何错误检查。也就是说，我们不会检查初始余额或任何存款或取款是否有效。此外，我们也不会检查菜单选择是否有效。对该程序的自然改进是加入所有这些检查。

出于空间考虑，提供的菜单不够用户友好，并且放在一个 printf 中。通常，它会使用多个 printf 分行显示。

这里是程序：

```
#include <stdio.h>

#define RATE 0.05

int main() {
	double balance=0, money;
	int choice;

	printf("1.deposit,2.withdraw,3.print,4.interest,5.quit\n");
	scanf("%d", &choice);

	while (choice != 5) {
		if (choice == 1) {
			printf("How much to deposit?\n");
			scanf("%lf", &money);
			balance += money;
		}
		else if (choice == 2) {
			printf("How much to withdraw?\n");
			scanf("%lf", &money);
			balance -= money;
```

}
else if (choice == 3) {
    printf("Balance = $%.2f\n", balance);
}
else if (choice == 4) {
    balance *= (1+RATE);
}
printf("1. deposit, 2. withdraw, 3. print, 4. interest, 5. quit\n");
scanf("%d", &choice);
}
return 0;
}

## 8.6 嵌套循环

### 定义

虽然没有划定嵌套循环的新规则，但许多初学者程序员认为嵌套循环与普通循环不同。“嵌套循环”一词通常指任何一个循环位于另一个循环内部的设置。如果只有两个循环，有些人将此设置称为“双循环”设置。需要注意的是，嵌套循环与两个独立的循环不同。在下面的两个独立循环的示例中，假设所有必要的变量都已声明。

```
for (i=0; i<n; i++)
    stmt1;
for (j=0; j<n; j++)
    stmt2;
```

在此设置中，stmt1 正好运行 n 次，随后 stmt2 正好运行 n 次。

嵌套循环设置则如下所示：

```
for (i=0; i<n; i++)
    for (j=0; j<n; j++)
        stmt1;
```

在此情况下，让我们仔细跟踪执行顺序，特别注意两个变量 i 和 j 的值的序列。

首先，我们执行初始化语句 i = 0，将 i 设置为 0。接下来，我们检查布尔条件 i < n，只要 n 为正，该条件就为真。接下来，在执行递增语句 i++ 之前，我们必须执行此循环的完整循环体。

我们之前见过这样的循环：

```
for (j=0; j<n; j++)
stmt1;
```

之前。基本上，它将遍历从 0 开始到 n-1 结束的每个 j 值。在所有这些过程中，i 保持设置为 0。此循环结束后，我们接着执行语句 i++ 并将 i 改为 1。从这一点开始，我们再次执行语句：

```
for (j=0; j<n; j++)
stmt1;
```

它将遍历从 0 开始到 n-1 结束的每个 j 值。

重复此模式，我们发现嵌套循环结构将执行给定语句 n^2 次，下表显示了当 n = 4 时每个元素的 i 和 j 值：

| i | j |
|---|---|
| 0 | 0 |
| 0 | 1 |
| 0 | 2 |
| 0 | 3 |
| 1 | 0 |
| 1 | 1 |
| 1 | 2 |
| 1 | 3 |
| 2 | 0 |
| 2 | 1 |
| 2 | 2 |
| 2 | 3 |
| 3 | 0 |
| 3 | 1 |
| 3 | 2 |
| 3 | 3 |

## 跟踪示例

让我们确定以下代码段的输出：

```
int i, j;
for (i=0; i<4; i++)
    for (j=0; j<4; j++)
        printf("%d ", i);
```

当 i 为 0 时，我们运行整个内部 for 循环。请注意，当我们运行它时，我们多次打印 i 的值（当前为 0）。具体来说，我们打印它四次，因此我们的输出以：

0 0 0 0

接下来，我们将 i 设置为 1，并再次重复内部 for 循环。我们知道这个 for 循环将简单地输出 i 的值（现在为 1）四次。在此 i 迭代之后，输出为

0 0 0 0 1 1 1 1

自然地，当我们对 i 等于 2 和 i 等于 3 重复此过程时，我们的最终输出将是：

0 0 0 0 1 1 1 1 2 2 2 2 3 3 3 3

如果内部循环运行五次，此输出将如何变化？

```
int i, j;
for (i=0; i<4; i++)
    for (j=0; j<5; j++)
        printf("%d ", i);
```

简而言之，每次我们打印 i 时，我们将打印它 5 次而不是 4 次，因此我们将有：

0 0 0 0 0 1 1 1 1 1 2 2 2 2 2 3 3 3 3 3

现在，考虑以下代码段：

```
int i, j;
for (i=0; i<4; i++)
    for (j=0; j<4; j++)
        printf("%d ", j);
```

这一次，我们将打印 j 的值而不是 i 的值。请注意，每次遍历时，j 从 0 到 4（包含）。事实上，i 的值对打印内容完全无关。相反，i 仅控制序列 0 1 2 3 4 被打印的次数。因此，此代码段的输出是：

0 1 2 3 4 0 1 2 3 4 0 1 2 3 4 0 1 2 3 4

现在想象一下，我们希望打印输出略有不同：

```
0 1 2 3 4
0 1 2 3 4
0 1 2 3 4
0 1 2 3 4
0 1 2 3 4
```

此处唯一的区别是，我们需要插入一个 printf 来在打印完零到四之后打印换行符。这应在每次打印完数值四后出现：

```
int i, j;
for (i=0; i<4; i++) {
    for (j=0; j<5; j++) {
        printf("%d ", j);
    }
    printf("\n");
}
```

请注意，现在需要一个语句块，因为我们需要在 for-i 循环内包含两条语句。

## 跟踪示例：内部循环依赖于外部循环

让我们对原始示例做一点更改：

```
int i, j;
for (i=1; i<4; i++)
for (j=1; j<=i; j++)
    printf("%d ", i);
printf("\n");
```

一个更改是第一个循环从 1 到 4 而不是 0 到 3。第二个更改是内部循环运行到 i（一个变量）而不是 4（一个常量）。本质上，我们的意思是我们希望内部循环正好运行 i 次而不是四次。这意味着第一次运行一次，第二次运行两次，等等。

相应的输出如下：

```
1 2 2 3 3 3 4 4 4 4
```

如果我们像这样插入换行符：

```
int i, j;
for (i=1; i<4; i++) {
for (j=1; j<=i; j++) {
printf("%d ", i);
}
printf("\n");
}
```

输出如下：

```
1
2 2
3 3 3
4 4 4 4
```

这里的关键思想是，内部循环依赖于外部循环中变化的变量的值，因此每次运行时其操作都不同（遵循可预测的模式。）

我们如何编辑之前的代码段以产生以下输出？

```
1
1 2
1 2 3
1 2 3 4
```

## 星号示例：直角三角形

现在我们对嵌套循环的交互有了合理的了解，可以解决以下问题：

编写一个程序，要求用户输入一个正整数 n，然后用星号字符 '*' 打印出边长为 n 的直角三角形。例如，如果输入 n 为 6，则适当的输出将是：

```
*
**
***
****
*****
******
*******
```

如果我们查看最后两个示例，此设计的输出的一般形状与那些示例完全相同。

因此，我们应该能够几乎完全使用那些模具来模拟我们的解决方案。事实上，唯一的区别是我们的打印将打印一个星号而不是一个数字。基本思路如下：

```
Loop through each row (1 through n):

For each row
Print out row number of stars.
Print a new line character.
```

我们现在可以创建程序，最初提示用户输入 n。我们将假设他们会输入一个合理的值（大于零且小于 80，因为大多数显示器只显示 80 列。）

```
#include <stdio.h>

int main() {
    int n, i, j;

    printf("How many rows do you want?\n");
    scanf("%d", &n);

    for (i=1; i<=n; i++) {
        for (j=1; j<=i; j++)
            printf("*");
        printf("\n");
    }
    return 0;
}
```

## 星号示例：反向直角三角形

现在，让我们尝试编写一个程序来打印出一个不同的形状，如下所示（当 n = 6 时）：

```
*****
*****
*****
****
***
**
*
```

此处唯一的区别是第一行的星号数从 6 开始递减。并非所有 for 循环都必须递增。我们可以简单地安排 for 循环从 n 开始递减到 1，如下所示：

```
for (i=n; i>=1; i--)
```

我们可以清楚地看到，此循环将从 n 开始，每次迭代后将 i 减一，直到等于 1。请注意，我们确实希望在最后一行打印正好一个星号，因此此 i 值包含在循环中。

以下是我们调整后的程序：

```
#include <stdio.h>

int main() {
    int n, i, j;

    printf("How many rows do you want?\n");
    scanf("%d", &n);

    for (i=n; i>=1; i--) {
        for (j=1; j<=i; j++)
            printf("*");
        printf("\n");
    }

    return 0;
}
```

## 星号示例：右对齐直角三角形

现在让我们考虑需要做哪些更改来创建以下类型的设计（当 n = 6 时）：

```
*
**
***
****
*****
******
*******
********
```

此示例的关键区别是我们需要在某些星号之前打印空格。例如，在第一行，我们必须在打印一个星号之前打印 n-1 个空格。在第二行，我们必须在打印 2 个星号之前打印 n-2 个空格。此模式持续到最后一行，我们打印 0 个空格后跟 n 个星号。

这表明我们将保持使用外部循环递减的计划。外部循环计数器的值将等于该行所需的空格数。但是，在打印这些空格后，我们必须计算该行所需的星号数。特别是，模式似乎是

stars = n - spaces

使用此信息，我们的基本计划如下：

遍历每一行，从 n-1 到 0


对每一行执行以下操作：

- 1) 打印出行号对应数量的空格
- 2) 打印出 n 减去行号对应数量的星号
- 3) 打印出一个换行符

因此，我们的外层循环现在内部将包含三条语句。在过去，我们不打印空格，因为尾随空格根本没有必要。

这是程序：

```
#include <stdio.h>

int main() {
    int n, i, j;

    printf("How many rows do you want?\n");
    scanf("%d", &n);

    for (i=n-1; i>=0; i--) {
        for (j=1; j<=i; j++)
            printf(" ");

        int stars = n - i;
        for (j=1; j<=stars; j++)
            printf("*");

        printf("\n");
    }
    return 0;
}
```

我们的关键更改如下：

- 1) i 循环从 n-1 开始而不是 n，并在 0 处结束而不是 1。
- 2) 我们计算了所需的星号数量，并将其存储在变量 stars 中。这并非必要，因为我们本可以在 j 循环的布尔表达式中直接使用 n - i，但添加这个变量使代码更易于阅读。
- 3) 注意我们可以在星号循环中重复使用变量 j，因为我们已经用完它来打印空格了。

## 质数示例

考虑在给定范围内列出质数集合的问题。质数是大于一且仅能被一和其本身整除的正整数。根据定义，我们可以通过将 n 除以 2、3、4、...、n-1 并查看每个结果是否有余数，来测试数字 n 是否为质数。经过一些数学推导，可以证明，如果一个数字不是质数，那么它必须能被至少一个小于或等于该数字平方根的值整除。因此，我们用来判断正整数 n 是否为质数的算法（解决问题的有限步骤集）如下：

将 n 除以 2、3、4、...、sqrt(n)

如果这些除法中的任何一个余数为零，则回答该数字不是质数。

如果这些除法中没有一个余数为零，则回答该数字是质数。

该算法的基本结构表明，我们将使用一个循环来遍历所有用于除法的数字。我们还需要跟踪是否找到了某个数字的除数，以便在退出循环时知道该回答什么。此外，一旦找到除数，我们就可以立即退出循环，而不是继续除以其他数字。

一旦确立了这个逻辑，我们甚至可以勾勒出以下代码片段：

```
int n, try_div;
int is_prime = 1;

printf("Enter n, to test for primality.\n");
scanf("%d", &n);

if (n < 2)
    is_prime = 0;

for (try_div=2; try_div <= sqrt(n); try_div++) {
    if (n%try_div == 0) {
        is_prime = 0;
        break;
    }
}

if (is_prime)
    printf("%d is a prime number.\n", n);
else
    printf("%d is NOT a prime number.\n", n);
```

注意我们如何使用 is_prime 作为标志。虽然我们没有在循环条件中使用这个标志，但它 nonetheless 与循环是否运行相关联。使用标志的技术很常见。标志存储某个事件是否发生。如果该事件发生，我们会更改标志的值以指示这一点。在此例中，标志指示是否找到了 n 的真除数。（我们使用 1 表示未找到除数，使用 0 表示已找到除数。）

另外，注意我们如何检查可整除性。我们不使用除法，而是使用 mod 并查看余数。

最后，注意 break 语句的使用，它允许我们在找到除数后立即退出此循环。

由于 is_prime 的值对应于 n 是否为质数，我们可以直接将其作为整个布尔表达式使用。如果该值为 1，则我们知道这是一个质数。如果为 0，则不是。

不幸的是，这并未解决我们在给定范围内列出所有质数的原始问题。但是，我们可以使用这个框架来实现一个基本解决方案，如下所示：

- 对范围内要测试的每个数字
- 检查该数字是否为质数。
- 如果是，则输出它。（如果不是，则不输出。）

由于检查一个值是否为质数包含一个循环，从技术上讲，此算法具有嵌套循环结构。但是，由于我们将问题分解为独立的部分，我们从未以那种方式思考过这个问题。

现在，我们所要做的就是遍历所有正在测试质数的可能 n 值！以下是完整程序：

```
#include <stdio.h>
#include <math.h>

#define DELTA 0.000001

int main() {
    int n, try_div;
    int start, end;
    int is_prime;

    printf("Enter the start value of your range.\n");
    scanf("%d", &start);
    printf("Enter the end value of your range.\n");
    scanf("%d", &end);

    if (start < 2)
        start = 2;

    printf("The primes from %d to %d: ",start, end);

    for (n=start; n<=end; n++) {
        is_prime = 1;
        for (try_div=2; try_div <= sqrt(n)+DELTA; try_div++) {
            if (n%try_div == 0) {
                is_prime = 0;
                break;
            }
        }
        if (is_prime)
            printf("%d ", n);
    }
    printf("\n");
    return 0;
}
```

请注意，绝大部分逻辑完全相同。事实上，内层 for 循环完全相同！唯一的区别是，末尾的 if 语句没有关联的 else，因为当数字不是质数时我们没有要执行的操作。此外，外层循环非常基本；只是遍历我们想要测试的每个不同 n 值。第一个循环前的 if 语句只是避免检查小于 2 的任何值，并使我们能够摆脱旧版本中为任何小于 2 的 n 值将 is_prime 设置为 0 的 if 语句。最后，由于 double 值存在轻微的精度误差，我们希望确保 sqrt(n) 是整数，因此会对其进行测试，因为在所有这些情况下，该数字都是合数。为了确保 try_div 的这个值的布尔表达式为真，我们向 sqrt(n) 添加了一点容差，以确保其计算结果在低端出现的轻微误差不会将我们踢出循环。特别是，由于精度误差，sqrt(49) 可能会返回 6.99999999。一般来说，尝试考虑浮点数和双精度数计算中出现的轻微误差非常重要。

总的来说，大多数具有嵌套循环的问题都可以像这个问题一样分解为更小的部分，这样你就不必以嵌套方式思考循环。像我们在这个示例中所做的那样，攻克问题的一部分，然后将该解决方案视为一个“单元”。然后，考虑手头的更大问题，看看你创建的代码单元是否可以帮助解决它。当你将这些部分组合在一起时，你可能会得到一个嵌套循环结构，即使你一开始并不是这样思考的。

## 8.7 常见错误

### 无限循环

一旦允许重复，就总有可能评估的布尔条件始终为真，而设计的循环永远不会结束。循环可能不会结束的原因有很多。以下是三个最常见的原因：

- 1) 忘记递增计数变量
- 2) 在布尔表达式中使用一个等号而不是两个
- 3) 创建一种情况，使停止循环的条件永远不会发生。

#1 的示例如下：

```
int cnt = 0;
while (cnt < 10) {
    printf("I love C Programming!\n");
}
```

显然，由于变量 cnt 永远不会改变，布尔表达式将始终评估为真，程序员将永远热爱 C 语言编程。

由于 C 没有布尔类型，带有一个等号的表达式可以用作布尔表达式，以下循环是一个无限循环，是 #2 的示例：

```
int flag = 1;
int num;

while (flag = 1) {
    scanf("%d", &num);
    if (num > 0)
        flag = 0;
}
```

在这种情况下，即使 flag 在循环内被更改为 0，当我们到达布尔条件时，我们首先会将 flag 改回 1，然后该表达式将被评估为 1 或 true，从而继续循环。

以下是 #3 的一个非平凡示例：

```
int num1 = rand();
int num2 = -1;

while (num2 <= num1)
    num2 = rand();
```

在此示例中，看起来我们将继续循环，直到生成一个大于 num1 的随机数。问题在于，如果 num1 是最大可能的


rand() 返回的数字。如果是，那么每个新生成的随机数都将小于或等于 num1。此示例中这种情况发生的概率很小，因为 num1 被设置为最大值的概率仅为 1/32768，但在相关示例中，如果我们尝试生成 10 个随机数，每个都大于前一个，则发生此类错误的可能性要大得多。

## 意外的分号

通常情况下，一个多余的分号会完全改变循环的运行方式。请考虑以下代码段：

```
int sum = 0, i;
for (i=1; i<=100; i++)
{
sum += i;
}
printf("sum of 1 to 100 is %d\n", sum);
```

这段代码与另一段几乎完全相同，另一段用于累加前 100 个正整数。唯一的区别是，for 循环所在行末尾有一个多余的分号。这会将循环体改为空语句，而不是我们希望放在循环中的语句（sum += i）。因此，循环会从 1 变到 2，再到 3，……，直到 100，然后变到 101 后才终止。接着，我们将循环结束后 i 的值 101 加到 sum 中，而 101 正是 printf 中输出的 sum 的值。

## 忘记花括号

大多数循环内部包含多条语句。省略指定哪些语句在循环内的花括号意味着只有单条语句会在循环内，其余语句只会执行一次。下面是一个与前面示例类似的例子，展示了省略花括号可能发生的情况：

```
int sum = 0, i = 0;
while (i < 100)
{
i++;
}
sum += i;
printf("sum of 1 to 100 is %d\n", sum);
```

与前面的情况类似，由于没有包含花括号，只有语句 i++ 在循环内。变量 i 会从 0 变到 1，再到 2，……，直到 101 然后退出循环。当这种情况发生时，语句 sum += i 将恰好执行一次，将 sum 设置为 101。

程序员常见的另一个会导致语法错误的错误是写了左花括号却忘记写匹配的右花括号。避免此错误的一个好方法是：每当输入左花括号时，始终写入对应的右花括号。一些集成开发环境会自动为程序员完成此操作。

## 创建错误的布尔表达式

在现实生活中，如果我们不小心把 or 用成 and，或者反之，听话的人通常会根据上下文在脑海中自动纠正含义。然而，计算机不具备这种能力。它总是按字面意思解释你选择的表达式。下面是一个常见示例，许多人不小心用 or 代替了 and：

```cpp
int choice = 0;
while (choice == 1 || choice != 2) {
    printf("Enter your choice.\n");
    scanf("%d", &choice);
}
```

这里程序员的意图应该相当清楚：继续读取选择，直到输入 1 或 2 为止，因为这些代表有效的选择。不幸的是，如果我们仔细查看表达式，会发现如下情况：

如果 choice 等于 1，那么表达式 choice == 1 为假，但表达式 choice == 2 为真，因为 choice 是 1。

在这种情况下，由于子句中有一个为真，并且我们对这些子句取或，因此整个表达式为真，循环将永远继续，因为从逻辑上讲，无论 choice 的值是什么，它要么不是 1，要么不是 2。

此处所期望的是对两个子句取与。

## 离之一错误

有些循环将计数变量从 0 开始，有些则从 1 开始。有些在布尔表达式中使用小于号，有些则使用小于等于号。仅通过变化这两个项目，就可以创建四个不同的循环，而通常只有一个是正确的。在选择循环边界时必须非常谨慎，以确保循环既能处理问题的极小情况，也能处理标准情况。

引用本节前面的示例（稍作修改），下面是包含离之一错误的代码：

```cpp
int sum = 0, i = 0;
while (i <= 100) {
    i++;
    sum += i;
}
printf("sum of 1 to 100 is %d\n", sum);
```

这里的问题是，当 i 等于 100 时，布尔表达式为真。此后，i 从 100 变为 101。然后，在循环的最后一行中，值 101 被加到 sum 中，这根据打印语句并非本意。

## 在循环内未有效使用循环索引

在迄今为止看到的大多数示例中，循环的计数索引在循环体中以非常简单的方式使用。在前面的示例中，我们只是将 i 加到变量 sum 中。但是，取决于你试图完成的任务类型，循环的计数索引可能需要更巧妙地使用。请考虑以下示例：

给定一个起始正整数 n，打印出以 n 开头，然后依次为 n+1、n+4、n+9、...、n+(k-1)^2 的序列，其中 k 为给定值。编写如下代码段可能很自然：

```
int n, k, i;

printf("Enter the starting value.\n");
scanf("%d", &n);
printf("Enter the number of terms.\n");
scanf("%d", &k);

for (i=0; i<k; i++) {
    n = n + i*i;
    printf("%d ", n);
}
printf("\n");
```

这似乎很合理，因为我们要打印的每个值都由下一个完全平方数间隔。但是，让我们看看当输入 n = 10 和 k = 3 时会发生什么：

在执行 for 循环时，我们的变量状态如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_274_0.png)

当执行赋值语句时，n 又被设置为 10，因为 i 当前为 0。然后打印 10。接着我们将 i 改为 1，随后将 n 改为 10 + 1^2 = 11，因此我们的图现在是：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_274_1.png)

此值被打印，然后我们将 1 加到 i，使 i 变为 2。现在，我们执行这一行：

```
n = n + i*i;
```

请记住，i 是 2，n 是 11，因此右边等于 15（而不是 14），我们的新图是：

```
n [ 15 ] k [ 3 ] i [ 2 ]
```

最后，打印 15，i 变为 3，我们退出循环。

问题是，我们本意是打印 10、11、14。打印 15 的原因是，我们没有将 2^i 加到 10 上，而是加到了 11 上，而 11 不是 n 的原始值。

本质上，我们滥用了循环变量。修复此问题有两种方法。更简单的方法是注意我们绝不应该更改 n：

```
for (i=0; i<k; i++) {
    int nextval = n + i*i;
    printf("%d ", nextval);
}
```

或者，我们可以注意到序列中相邻项的差为 1、3、5、...，这些只是奇数。我们可以用循环索引 i 表示这些差为 2*i+1。这给出了以下正确执行任务的代码段：

```
for (i=0; i<k; i++) {
    printf("%d ", n);
    n = n + (2*i+1);
}
```

从这个解决方案可以看出，要有效地使用循环索引来解决某些问题，需要仔细思考。

## 在循环中忘记打印菜单

在菜单驱动程序中，菜单需要在每次循环迭代中打印一次。常见的做法是在循环前只打印一次菜单，而不在循环内再次打印。一般来说，程序员应始终自问某项任务是应执行一次还是多次。如果答案是后者，则该任务必须出现在某个循环中。（它也可能出现在循环之外。）

## 8.8 实践程序

这些问题的示例解答将于 2013 年初在以下网站提供：http://www.cs.ucf.edu/~dmarino/ucf/transparency/cop3223/book/

- 1) 编写一个程序，提示用户输入一个正偶数 n，并输出和 2+4+6+8+...+n，即不超过 n 的所有正偶数之和。
- 2) 编写一个程序，计算银行账户在若干年后存入的金额。用户应输入存入账户的初始金额，以及年利率百分比和账户到期的年数。输出应提供每年后账户中的金额。
- 3) 编写一个程序，从用户处获取大于 1 的正整数 n，并打印该数是完全数、盈数还是亏数。完全数是指其真因数（不包括其本身的能整除它的数）之和等于该数本身的数。盈数是指此和超过该数本身的数，亏数是指此和小于该数本身的数。例如，28 是完全数，因为 1 + 2 + 4 + 7 + 14 = 28；12 是盈数，因为 1 + 2 + 3 + 4 + 6 = 16；16 是亏数，因为 1 + 2 + 4 + 8 = 15。
- 4) 编写一个程序，让用户玩猜数字游戏。在 1 到 100 之间选一个随机数，然后提示用户猜测。对于第一次猜测，如果不正确，则告诉用户他们的猜测是 "热"。对于所有后续猜测，如果新猜测比旧猜测更接近秘密数字，则回答 "热"，否则回答 "冷"。继续获取用户的猜测，直到猜中秘密数字为止。
- 5) 编写一个程序来玩弹珠游戏。游戏开始时有 32 个弹珠和两名玩家。每位玩家每轮必须拿 1、2 或 3 个弹珠。两名玩家轮流进行。拿走最后一个弹珠的人获胜。你的程序应向每位玩家显示一条消息，说明当前弹珠数量并询问他们想拿多少个。继续直到决出胜负。然后，你的程序应打印出获胜者（玩家 #1 或玩家 #2）。（顺便说一句，如果两名玩家都采取最佳策略，谁总是获胜？他们的策略是什么？）




- 6) 编写一个程序，提示用户输入两个正整数，即平行四边形的高和长，并在屏幕上打印出该尺寸的星号平行四边形。例如，如果高为 3，长为 6，则将打印以下内容：

```
******
******
******
```

或者如果高为 4，长为 2，则将打印以下内容：

```
**
**
**
**
```

- 7) 编写一个程序，提示用户输入一个正奇整数 n，表示菱形的高度，并在屏幕上打印该菱形。例如，当 n = 5 时，应打印以下内容：

```
*
***
*****
***
*
```

- 8) 编写一个程序，打印出所有满足 a < b < c 且 a+b+c = 15 的整数有序三元组 (a,b,c)。（如果愿意，可以将和 15 替换为让用户输入一个大于或等于 6 的整数。）每行打印一个有序三元组。

- 9) 编写一个帮助孩子们练习乘法的游戏。提示用户输入想要做多少道题目，以及每个操作数的最大值。创建相应数量的乘法题目，提示用户输入每道题的答案。记录他们答对的题目数量和所用时间。题目完成后，打印出答对的总题数、答对题目的百分比以及所用时间（秒）。在以下示例中，total_sec 将等于代码段所用的秒数。此方法仅在代码段运行数秒或更长时间时才有效。

```
int start = time(0);
// Put code segment here
int end = time(0);
int total_sec = end-start;
```

为了调用 time 函数，请在程序顶部添加 #include <time.h>。

- 10) 编写一个程序，提示用户输入一个不大于 46 的正整数 n，并打印出第 n 个斐波那契数。斐波那契数定义如下：

F₁ = 1, F₂ = 1 且 Fₙ = Fₙ₋₁ + Fₙ₋₂。

输入限制为 46 的原因是第 47 个斐波那契数太大，无法存储在整数中。你的程序应以与手动计算相同的方式计算这些数，即将最后两个数相加得到接下来的数：1+1 = 2，1+2 = 3，2+3 = 5，3 + 5 = 8，等等。

# 文件输入/输出

到目前为止，你一直通过键盘输入来测试程序。虽然这对于小量输入没问题，但处理大量数据时会非常耗时。此外，大量数据通常已经存在于文本文件中。当数据已经在文件中可用时，在运行程序时手动输入这些数据显然是浪费的。

如你所想象的，C 语言提供了从文件读取的功能。（以及写入文件。）事实上，当我们从键盘读取信息并将信息写入屏幕时，我们主要使用了函数

printf
scanf

同样，对于从文件读取和写入文件，我们将使用函数

fprintf
fscanf

这些函数调用中的第一个 f 代表 "file"。

每个函数的规格说明如下：

```
fprintf(file_ptr, ctrl_str, other_arguments)
fscanf(file_ptr, ctrl_str, other_arguments)
```

你会注意到，这些函数与 printf 和 scanf 完全相同，除了第一个参数，它是一个文件指针。

### 如何创建文件指针

为了从文件读取或写入文件，你必须使用指向该文件的指针。以下是文件指针的声明：

FILE *ifp;

为了正确"初始化"文件指针，必须将其设置为指向一个文件。为此，我们必须指定以下内容：

- 1) 文件名
- 2) 模式："r" 表示读取，"w" 表示写入

有一个函数调用使用这些信息来打开相应的文件并返回指向它的指针。它的名字是 fopen。

以下是其用法示例：

```
ifp = fopen("input.txt", "r");
```

你会注意到，fopen 函数的第一个参数是一个存储要打开的文件名的字符串。第二个参数也是一个字符串。就我们的目的而言，这个字符串将是 "r" 或 "w"。（这个第二个参数还有其他可能性，但我们在本课中不会涉及。）当我们以 "r"（读取）模式打开文件时，文件应该已经存在，fopen 函数返回指向该文件开头的指针。如果文件不存在，fopen 返回 NULL。注意：这仅在指定的输入文件与读取文件的 .c 程序位于同一目录下时才有效。另外，如果你在某些 IDE 中工作，读取的默认目录可能不同。在这种情况下，请查阅 IDE 的帮助以确定放置输入文件的位置。

### 如何从输入文件读取

这几乎与从键盘读取相同。事实上，想象一下将你原本要在键盘上输入的所有响应预先输入到一个文件中，然后运行一个从该文件而不是键盘读取的程序。在这种情况下，新程序将完全相同地工作。

每次使用 fscanf 函数从文件中读取一条信息时，文件指针会读取下一个标记，返回它并移动到下一个标记。（标记只是由空白字符分隔的一系列字符。空白字符由连续的空格、制表符和换行符组成。）以下是如何从我们之前打开的文件中读取一个整数的示例：

```
fscanf(ifp, "%d", &num);
```

第一个参数告诉计算机查看 ifp 指向的位置而不是键盘。其余部分工作方式相同。

想象我们刚刚打开的文件 "input.txt" 包含几个由空白字符分隔的整数，数据末尾由哨兵值 0 表示。以下是如何从文件中读取并求和所有整数的方法：

```
FILE *ifp;
int num = -1, sum = 0;

ifp = fopen("input.txt", "r");

while (num != 0) {
  fscanf(ifp, "%d", &num);
  sum += num;
}

fclose(ifp);
```

### 关闭文件

你会注意到上面的最后一行使用了一个新的函数调用 fclose。所有打开的文件都必须关闭。要关闭文件，只需将要关闭的文件的文件指针传递给 fclose 函数。忘记关闭文件可能会损坏该文件的内容。

以下是一个完整程序，读取包含整数（以 0 结尾）的文件，并将它们的和输出到屏幕：

```
#include <stdio.h>

int main() {
    FILE *ifp;
    int num = -1, sum = 0;

    ifp = fopen("input.txt", "r");

    while (num != 0) {
        fscanf(ifp, "%d", &num);
        sum += num;
    }

    fclose(ifp);

    printf("The sum is %d\n", sum);

    return 0;
}
```

## 编程竞赛

在 20 世纪 70 年代初，计算机协会（ACM）在德克萨斯州赞助了一场大学生编程竞赛。在很短的时间内，这场竞赛传播到美国许多学校，设有"世界总决赛"级别的比赛。到 20 世纪 90 年代中期，这场竞赛终于真正成为全球性的。现在，2012 年，有来自 2000 多所大学和学院的 5000 多支队伍参加由 ACM 和 IBM 赞助的大学生编程竞赛。世界各地举办许多区域赛，区域赛的顶尖队伍将晋级"世界总决赛"轮。

UCF 在 ACM 大学生编程竞赛中有着非常强大的传统。连续 30 年，UCF 至少有一支队伍在东南区域赛中获得第一、第二或第三名。2012 年，UCF 队伍同时获得第一、第二和第三名，重复了他们在 2009 年首次完成的壮举。这是东南区域赛中首次完成这一壮举。UCF 已参加 24 次世界总决赛，最佳成绩出现在 1987 年（在竞赛真正国际化之前），获得第二名。为了鼓励从小参与，UCF 每年举办一场高中生编程竞赛，采用与大学生竞赛相同的形式。

在这场高中生竞赛中，学生必须编写程序，通过从文件中读取问题的输入来解决问题。每个问题实例的输出直接显示在屏幕上。通常，每个问题都有一个名称。解决方案必须命名为 name.c、name.cpp 或 name.java，具体取决于解决方案使用的语言（C、C++ 或 Java）。问题的输入必须从 name.in 中读取。（这只是竞赛的惯例，通常不适用于解决日常问题的程序。）

顺便说一句，创建带有 .in 扩展名的文件时，请在记事本或类似的文本编辑器中输入。保存时，请确保将文件类型选择为"所有文件"而不是"文本文件"。如果选择后者，将自动将 ".txt" 添加到正在保存的文件名中。

让我们详细看看两个问题：jetski 和 kakuro。水上摩托车问题的完整说明包含在接下来的两页中，如同它出现在 2006 年 UCF 高中生竞赛中一样，随后是对问题及其解决方案的简要讨论。接下来是 kakuro 问题的说明和解决方案。

### 斯基皮和他的新水上摩托车

文件名：jetski

在一段相当长的失踪后，斯普林菲尔德的斯基皮带着他的新水上摩托车在海滩上崭露头角。问题是斯基皮骑水上摩托车非常鲁莽，当他在该区域时，水中没有其他人是安全的。为了解决这个问题，海滩巡逻队希望在斯基皮可能骑水上摩托车的区域设置警告标志。

![](img/bbbd8c71a6bd5bba7787e429c04163d6_284_0.png)





## 问题：

你的目标是通过计算斯基皮（Skippy）在给定时间段内可能出现的总面积，来帮助海滩巡逻队完成任务，已知他的喷气滑水艇的速度以及他将在喷气滑水艇上花费的时间。

假设海滩的海岸线完全笔直，可以用坐标平面上的x轴来建模。因此，所有y值为负的点都是海滩的一部分，所有y值为正的点都在水中。斯基皮总是从点(0, 0)出发，并可能从该点向水中任何方向前进。假设斯基皮在喷气滑水艇上的速度是恒定的。所以无论他是向上岸、向下岸，还是介于两者之间的任何方向行驶，他的喷气滑水艇速度都完全相同。设S为斯基皮在喷气滑水艇行驶时间内可能到达的半圆形区域。你的目标是确定S的面积。为了计算，假设π等于3.1415926535898。

## 输入：

由于斯基皮喜欢他的喷气滑水艇，他将在海滩上度过几天。第一行将包含一个正整数n（n < 100），描述斯基皮进入海洋的天数。接下来的n行每行包含两个正整数。这些行中的第一个正整数s，表示斯基皮喷气滑水艇的速度，单位是英里每小时。这些行中的第二个正整数m，表示斯基皮将骑行喷气滑水艇的分钟数。

## 输出：

对于海滩上的每一天，你将输出一个单行标题，格式如下：

Day k:

其中k是1到n之间的整数（包含1和n）。

其后跟一个空格，然后是以平方英里为单位、四舍五入到百分位（.005进位）的面积，即斯基皮在海滩上的那一天可能出现的位置。

## 示例输入：

```
2
30 60
5 120
```

## 示例输出：

```
Day 1: 1413.72
Day 2: 157.08
```

## 解决喷气滑水艇问题

在编写程序之前，让我们先考虑需要思考的主要步骤：

- 1) 我们必须先打开输入文件。
- 2) 然后，我们必须将输入案例的数量读入一个变量。
- 3) 接下来，必须设置一个循环来处理每个输入案例。
- 4) 在循环中，我们必须先读入该案例的两个信息。

这些前四个步骤与解决问题无关。相反，整个问题都在这个循环内部得到解决：

- 5) 我们必须计算斯基皮骑行喷气滑水艇的小时数。（分钟除以60，进行实数除法）
- 6) 然后我们必须计算他从海岸起始点能行驶多远。（距离 = 速率 × 时间）。
- 7) 最后，我们必须计算斯基皮可能去过的半圆的面积（面积 = 1/2 × π × 半径 × 半径）。

现在，让我们看看下一页上的程序。

```
// Arup Guha
// Written in class on 10/31/06 -- example problem from HS
// programming contest.

#include <stdio.h>

#define PI 3.1415926535898

int main() {

    FILE *ifp;

    // Open the input file.
    ifp = fopen("jetski.in", "r");

    int numcases;
    int day;
    fscanf(ifp, "%d", &numcases);

    // Process each case.
    for (day=1; day<=numcases; day++) {
        int mph, time;
        double radius;
        double area;

// Read in the data for this case.
fscanf(ifp, "%d%d", &mph, &time);

// This is how far Skippy can go in miles.
// We divide by 60 because the time was given in
// minutes and we need to convert to hours.
radius = mph*time/60.0;

// Semi-circle area.
area = .5*PI*radius*radius;

// Print the answer.
printf("Day %d: %.2f\n", day, area);
}

// Close the file!
fclose(ifp);
return 0;
}
```

## 卡库罗难题

文件名：kakuro

就像任何一对兄弟一样，蒂米的大哥经常欺负他。最近，蒂米被推进一个壁橱，里面有一个手电筒、一支笔和一个谜题。蒂米的大哥不会让他出壁橱，直到谜题被解开。不幸的是，蒂米从未见过这种谜题。它需要一组三个正个位数字之和等于目标值，并且每个数字必须唯一。蒂米需要你的帮助，这样他哥哥才会让他出去！

## 问题：

给定一个目标和以及三个正数字，确定这三个正数字是否唯一且之和等于目标。

## 输入：

输入将以一行一个单独的正整数n开始。在接下来的n行中，每行将有一个单独的正整数表示目标和，后面跟着三个单个正数字，每个数字之间用一个空格分隔。

## 输出：

对于每一行输入，确定这三个数字是否之和等于目标且唯一。如果是，则在单独一行上输出“恰当的三元组”，如果不是，则在单独一行上输出“糟糕的三元组”。

## 示例输入：

```
3
19 4 7 8
10 1 9 6
14 3 8 3
```

## 示例输出：

```
Proper triplet
Not a good triplet
Not a good triplet
```

## 解决卡库罗问题

再次，我们将有类似于解决其他问题的框架：

- 1. 我们必须先打开输入文件。
- 2. 然后，我们必须将输入案例的数量读入一个变量。
- 3. 接下来，必须设置一个循环来处理每个输入案例。
- 4. 在循环中，我们必须先读入该案例的三个信息。

为了解决每个案例，我们必须跟踪以下问题：

- 5. 确保这三个数字之和等于适当的目标。
- 6. 确保所有三个数字都不同。这意味着我们必须检查第一个和第二个是否不同，第一个和第三个是否不同，以及第二个和第三个是否不同。从逻辑上讲，我们必须检查所有三对以保证这三个数字互不相同。

如果存储这三个数字的变量是d1、d2和d3，目标存储在名为target的变量中，那么我们必须检查的条件是：

- 5. d1 + d2 + d3 == target
- 6. d1 != d2 && d1 != d3 && d2 != d3

在下面的解决方案中，为了清晰起见，引入了一个额外的变量sum，用于存储d1、d2和d3的和。

```
// Arup Guha
// Solution to kakuro problem from HS 2006 Prog Contest
// Written in COP 3223 on 10/31/06

#include <stdio.h>

int main() {

    FILE *ifp;

// Open the input file.
ifp = fopen("kakuro.in", "r");

int numcases, index;
fscanf(ifp, "%d", &numcases);

// Go through all the cases.
for (index=0; index<numcases; index++) {
    int target, d1, d2, d3, sum;

    // Read in all the input data for the case.
    fscanf(ifp, "%d%d%d%d", &target, &d1, &d2, &d3);
    sum = d1 + d2 + d3;

    // Sum of the digits match.
    if (sum == target) {
        // Digits are distinct.
        if (d1 != d2 && d1 != d3 && d2 != d3)
            printf("Proper triplet\n");
        // At least one digit is repeated.
        else
            printf("Not a good triplet\n");
    }

    // The sum doesn't match.
    else {
        printf("Not a good triplet\n");
    }
}

// Close the file.
fclose(ifp);
return 0;
}
```

## 示例：写入文件

考虑一种情况，你有一个输入文件，其中包含女童军小队中每个女童军卖出的饼干盒数的数据。在数据文件中，第一行存储小队中女孩的人数n，接下来的n行每行有两个由空格分隔的信息：小队中一个女孩的名字，后面跟着她卖出的饼干盒数。

为了更容易解读数据，你希望有一个可视化图表，其中每一行代表小队中的一个女孩，行的其余部分每卖出一盒饼干就有一个星号。本质上，当全部组合在一起时，这个图表将是一个条形图。

以下是示例输入文件：

```
5
Abby 6
Jane 4
Madison 12
Sarah 11
Zoe 8
```

对于这个输入文件，我们希望创建以下输出文件：

```
5
Abby      *****
Jane      ****
Madison   ************
Sarah     ***********
Zoe       ********
```

我们尚未在课堂上涵盖的一个细节是解决这个问题所必需的：如何读入、存储字符串并将其打印出来。字符串只是一系列字符，可以存储在字符数组中。由于我们尚未学习数组，目前，只需按如下方式定义字符数组：

```
char name[20];
```

20仅表示变量name可以容纳的最大字符串长度为19个字符。（这种多一的差异将在以后解释。）要从文件读入字符串到name中，只需按如下方式使用%s代码：

```
fscanf(ifp, "%s", name);
```

注意，我们不需要在name前面加&，因为从技术上讲，name已经是一个内存地址。我们还假设我们正在从由ifp指向的文件中读取。

下面的程序从按上述格式描述的输入文件“cookie.txt”读取，并将条形图输出写入名为“cookiegraph.txt”的文件。

```
#include <stdio.h>

int main() {
FILE *ifp, *ofp;
int numgirls, index, numboxes, stars;
char name[20];
```



```
// Open both files.
ifp = fopen("cookie.txt","r");
ofp = fopen("cookiegraph.txt", "w");

// Read in and print out the number of girls.
fscanf(ifp, "%d", &numgirls);
fprintf(ofp, "%d\n", numgirls);

// Loop through each girl in the input file.
for (index=0; index<numgirls; index++) {
    // Read in the name & number of cookies.
    fscanf(ifp, "%s", name);
    fprintf(ofp, "%s\n", name);
    fscanf(ifp, "%d", &numboxes);

    // Print out one star for each cookie!
    for (stars=0; stars<numboxes; stars++)
        fprintf(ofp, "*");
    fprintf(ofp, "\n");

    // Advance to the next line.
}

// Close both files.
fclose(ifp);
fclose(ofp);

return 0;
}
```

## 9.2 练习程序

这些问题的示例解答将于 2013 年初在以下网站提供：http://www.cs.ucf.edu/~dmarino/ucf/transparency/cop3223/book/

- 1) 考试平均分问题：编写一个程序，从名为 "test.txt" 的文件中读取一组考试成绩，并将这些考试成绩的平均值打印到屏幕上。文件的第一行将包含一个正整数 n，表示文件中随后的考试成绩数量。接下来的 n 行每行包含一个考试成绩。每个考试成绩保证是 0 到 100 之间的整数（包含 0 和 100）。

- 2) 考试平均分问题修订版 #1：编写一个程序，读取与上述相同的文件，但还要计算最小和最大考试成绩，以及这两个成绩分别是第几次考试。（例如，如果文件中的考试成绩为 70、85、99、67 和 83，那么最小考试成绩是第 #4 次考试的 67 分，最大考试成绩是第 #3 次考试的 99 分。）让你的程序将此信息打印到屏幕上。

- 3) 考试平均分问题修订版 #2：编写一个程序，从文件中读取多名学生的考试信息，并输出每个学生的考试平均分。（每次考试占成绩的 10%。）从文件 "testscores.txt" 读取输入。文件格式如下：

文件的第一行包含一个单一的正整数 n（< 100），表示班级中学生的人数。接下来的 n 行每行包含 10 个整数，用空格分隔，表示该学生的十次考试成绩。这 10 个整数中的每一个都在 0 到 100 之间（包含 0 和 100）。

为每个学生在屏幕上输出一行，格式如下：

```
Student k Test Average: X
```

其中 k 是学生编号，从 1 开始，X 是一个双精度浮点数，表示其考试成绩的平均值，保留一位小数。

### 示例输入文件

```
3
100 100 100 100 100 100 100 100 100 100
90 100 90 90 90 90 90 90 90 90
90 90 90 90 90 90 90 90 90 99
```

### 对应输出

```
Student 1 Test Average: 100.0
Student 2 Test Average: 91.0
Student 3 Test Average: 90.9
```

- 4) 考试平均分问题修订版 #3：考虑问题 #3 的新输入文件格式，其中文件的第一行包含两个正整数 n 和 k，用空格分隔，其中 k 表示每个学生参加的考试次数。接下来的 n 行每行包含 k 个 0 到 100 之间的整数（包含 0 和 100），表示每个学生的 k 次考试成绩。使用与第一个问题相同的输出格式，但将平均值保留两位小数。

### 示例输入文件

```
3 4
100 100 100 100
92 97 93 93
88 100 92 93
```

### 对应输出

```
Student 1 Test Average: 100.0
Student 2 Test Average: 93.75
Student 3 Test Average: 93.25
```

- 5) 考试平均分问题修订版 #4：修改为第二题编写的程序，将输出写入文件 "testscores.out"，而不是屏幕。

- 6) 文件 nintendo.in 的每一行包含一个非负整数，表示捐赠给你任天堂游戏购买基金的金额（美元）。列表的结束由文件最后一行的值 0 表示。（文件中的所有其他整数均为正数。）一款任天堂游戏的价格是 50 美元。读取捐赠文件，并输出一条语句，列出你最多可以购买的游戏数量，以及购买那么多游戏后还剩下多少钱。

- 7) 读取任意文本文件，并输出该文本文件中大写字母和小写字母的总数。还要统计非字母字符的数量。请记住，你可以一次读取一个字符，并且可以使用常规关系运算符（>=、<= 等）比较字符。

- 8) 在这个问题中，你将判断三条边是否构成三角形。输入将来自文件 "triangle.txt"。输入文件的第一行将包含一个单一整数 n，表示要测试的潜在三角形数量。接下来的 n 行每行包含三个正整数（小于 1000000），用空格分隔，表示英寸长度。对于每个潜在三角形，确定这三个值是否可以是三角形的边长。对于每种情况，以以下两种方式之一格式化输出：

```
Case #k: Is a triangle!
Case #k: Not a triangle.
```

其中 k 是待判断的潜在三角形，从 1 开始。

### 示例输入文件

```
2
3 4 5
8 2 6
```

### 对应输出

```
Case #1: Is a triangle
Case #2: Not a triangle.
```

- 9) Serena 喜欢她的所有饼干包装中饼干数量相同。在这个问题中，你将读取她的几组饼干包装测试用例，并确定她是否喜欢它们。从文件 "cookies.txt" 读取输入。文件格式如下：

文件的第一行将包含一个正整数 n，表示要处理的测试用例数量。接下来的 n 行每行包含一个测试用例。每行以一个单一的正整数 c 开头，表示该测试用例中的饼干包装数量。随后是 c 个整数，表示每个包装中的饼干数量。

对于每个测试用例，打印一行，格式为以下两种之一：

```
Case #k: Serena likes her boxes of cookies!
Case #k: Serena doesn't like her boxes of cookies.
```

其中 k 是测试用例，从 1 开始。

### 示例输入文件

```
7
3 4 5 4
8 2 2 2 2 2 2 2
```

### 对应输出

```
Case #1: Serena doesn't like her boxes of cookies.
Case #2: Serena likes her boxes of cookies!
```

- 10) 编写一个程序，计算股票的最大波动性。输入将来自一个文件。对于每只股票，你将获得几天的数据。你的任务是计算股票在两个连续交易日之间的最大变化。例如，如果某股票在 5 天内的价值为 36.07、36.99、36.21、35.11 和 35.76，那么最大变化发生在第 3 天和第 4 天之间，损失了 1.1 个点。以下是输入文件格式：

输入文件的第一行将包含一个单一的正整数 n，表示要跟踪的股票数量。接下来的 n 行每行包含一只股票的数据。

这些行中的第一个数字将是一个正整数 d（d≥2），表示该特定股票存在数据的天数。随后是 d 个实数，全部用空格分隔，表示该股票按时间顺序的价格。

对于每只股票，打印一行，格式如下：

```
Stock #k: The biggest one day change was Y points.
```

其中 k 是股票编号，从 1 开始，Y 是一个实数，保留两位小数，表示该股票的最大变化。

### 示例输入文件

```
2
5 36.07 36.99 36.21 35.11 35.76
4 31.27 30.33 30.57 32.12
```

### 对应输出

```
Stock #1: The biggest one day change was 1.10 points.
Stock #2: The biggest one day change was 1.55 points.
```

## 编程风格

## 软件质量

程序通常按其“外部质量因素”和“内部质量因素”来衡量。这些因素以及有助于生产高质量软件的技术，通常在软件工程等高级课程中讲授。在本节中，我们简要向读者介绍这一主题，希望在生产高质量软件方面打下良好的基础。

外部质量因素是程序用户能够注意到的因素。这些因素包括可靠性、可扩展性、可重用性、效率、安全性和易用性。可靠性是指软件在一段时间内和在一组扩展的测试用例中正常工作。可扩展性是指向现有软件添加功能的难易程度。可重用性是指软件可以被使用的频率以及在何种不同情况下使用。软件的安全性是指它将程序内信息的访问权限仅限于有权查看该信息的人员。最后，易用性是指用户浏览软件的难易程度。显而易见，这些外部品质在计算机程序中是可取的。我们都希望有一个不需要不断重启的程序。同样，用户喜欢带有新功能的新版本程序。想象一下，如果你必须等五年才能获得新版本的 Madden Football。软件必须这样编写，无论未来希望做出何种更改，都可以在不对程序整体结构进行重大更改的情况下实现。一家游戏公司如果能从一个游戏（例如控制通用角色或对象的游戏）中重用 50% 的代码到另一个游戏，那么它将能够比从头开始制作每个新游戏的公司制作更多的游戏。我们都希望游戏易于使用。没有人愿意花两个小时翻阅手册来弄清楚如何控制所有角色等。最后，在许多软件（如处理信用卡号码的在线购物网站）中，安全性是最重要的问题。

内部质量因素是程序设计人员（仅程序员）能够感知的因素。这些因素包括可读性、模块化和信息隐藏。可读性是指同行程序员阅读你的程序并理解其功能的难易程度。模块化是指你将程序分解为单独逻辑连贯的部分（模块）的程度，这些模块可以轻松重用。信息隐藏是一个在 C 语言中难以解释的概念，因为 C 语言不太支持它。但它的使用与可读性和模块化同样关键。本质上，当信息隐藏做得好时，用户不需要理解她所使用的所有函数的细微细节。相反，她只需要理解函数接受的输入



以及函数产生的输出，以及如何有效地使用该函数来解决问题。

有人可能会问：哪一组软件质量因素（外部或内部）更重要？不难论证外部因素更重要。例如，可靠性（一种外部因素）是指程序是否按预期运行。显然，如果程序不可靠，那么无论其内部因素多么出色，它都不会有多大价值。因此，外部因素最重要。然而，外部因素只有通过关注内部因素才能实现。如果一个人写出的代码难以阅读，那么它很难正确运行，也很难被其他程序员轻松扩展。在许多领域都是这样。作为一名棒球运动员，如果你击出了本垒打，你是怎么做到的并不重要。但是，如果你在球靠近本垒板时闭上眼睛，你击出本垒打的机会就会大大降低。遵循良好的编程实践（内部质量因素），能让你最大程度地实现外部质量因素的积极结果，就像在击打棒球时睁开眼睛能让你最大程度地击出本垒打（与相反策略相反）。

特别是，如果没有适当的规划，几乎不可能产生具有上述任何外部质量因素的代码。这就是为什么在第一次获得编程作业时，抵制立即开始敲代码的冲动如此重要的原因。相反，你需要思考程序的整体结构，以及如果有人要求你扩展程序，可以做些什么来使其更易于扩展。规划阶段之后，你可以编写程序的一小部分，编译它、运行它、测试它，然后继续。重复这个过程将为你节省大量时间，并让你最大程度地产出优秀软件。

现在，让我们来看看与编写优秀计算机程序相关的一些内部质量因素。

## 编程风格

编程语言的入门书籍（如本书）在几乎所有章节中都涉及“风格”。本书提出了许多有用的建议。我们强烈建议你特别关注风格，因为你将在第一门编程课程中养成编程习惯，而这些习惯将伴随你一生。

编程风格对程序可读性有重大影响，而程序可读性对软件维护有重大影响，软件维护又是软件成本的大头。本质上，因果链条如下：如果程序员使用良好的风格，她的代码将能被团队中所有其他程序员阅读，并且每当客户想要更改代码时，他们都能在短时间内正确修改这段代码。在计算机程序发布后对其进行更改的过程，结果成为整个软件成本的主要部分。因此，最初的编程风格会对公司的利润产生重大影响：即他们在一款软件上花费多少钱。

就我们的目的而言，与程序可读性相关的主要问题包括

- comments
- variable names
- spacing within a statement and between statements
- indentation

### 注释

程序中应包含三种类型的注释：

- 注释说明每个函数的功能。这是对例程的高层次描述。当我们讲到函数时，前置条件和后置条件的概念也将被讨论。这些也应在函数的注释中指定。
- 描述主要变量的注释。
- 解释例程不同部分的注释。

### 变量名

变量名必须具有描述性，并应暗示变量的用途和用途。请注意，这并不意味着变量名应该不必要地长；相反，它只是鼓励使用有意义的名称。例如，不应使用 "a" 来表示 "average"，而应使用 average 或 avg。

在命名变量时保持一致性也很重要。例如，如果你在程序中使用 "NumOfStudents" 作为变量（表示学生人数），那么如果你需要表示教职员工人数，你应该使用 "NumOfFaculty"，而不是 "numFaculty"、"faculty_count" 或 "num_fac"。变量命名的一致性可以减少在创建/输入程序时出错的机会。

### 间距

程序中的间距显然是通过按下“回车”键和/或“空格”键创建的。令人惊讶的是，如此简单的任务竟能对程序可读性产生如此巨大的影响。间距有两种类型：语句内部和语句之间。

语句内部间距的一些一般准则包括：

- 遵循英语的正常规则，例如在逗号后加一个空格。
- 在每个运算符（如“=”号）前后加一个空格。

语句之间也应使用间距以提高可读性。例如，在函数的不同部分之间留一个空行，在不同函数之间留几个空行。

### 缩进

有几种缩进风格。你选择遵循哪一种并不重要；重要的是在你的程序中保持一致性。在整个程序中遵循相同的风格，不要从程序的一个部分更改到另一个部分的风格。

以下是一些示例风格（使用 if-then-else）：

```
Style #1
----------------------------------------
if ( condition ) {
   statements
} else {
   statements
}
```

```
Style #2
----------------------------------------
if ( condition )
{   statements
} else
{   statements
}
```

### 风格 #3

```
if ( condition )
{
    statements
}
else
{
    statements
}
```

以下是使用每种风格的示例：

### 风格 #1

```
if ( grade > avg ) {
    statements
} else {
    statements
}
```

### 风格 #2

```
if ( age > 50 && salary < 50000 )
{
    statements
}
else
{
    statements
}
```

### 风格 #3

```
if ( (age > 50 && sal < 50000) || (age < 20 && sal > 20000) )
{
    statements
}
else
{
    statements
}
```

while 循环将有三个类似的选项：

### 风格 #1

```
while ( condition ) {
    statements
}
```

### 风格 #2

```
while ( condition )
{
    statements
}
```

### 风格 #3

```
while ( condition )
{
    statements
}
```

for 循环（以及其他结构）将类似。

### 示例：

### 风格 #1

```
for ( k = 1; k <= 100; ++k ) {
    statements
}
```

### 风格 #2

```
for ( k = 1; ( k <= 100 && sum < 1000); ++k )
{
    statements
}
```

### 风格 #3

```
for ( k = 1; k <= 100; ++k )
{
    statements
}
```

## 示例：风格能带来的差异

为了直观地说明风格能带来的差异，请看下面的两个程序：

```
Program #1
============
#include <stdio.h>
int main() {
    printf("Enter a number.\n"); int a,b; scanf("%d", &a);
    for (b=1;b<=a;b++)
    if (b*(a/b) == a) printf("%d%d%d\n",b,a/b,a);
    return 0;
}
```

```
Program #2
============
// Arup Guha
// 11/16/09
// A short program that asks the user for a positive integer and
// writes that integer in all possible ways as a product of two
// integers, with order mattering.
#include <stdio.h>

int main() {
    int number, factor;

    // Get the number from the user.
    printf("Enter a number.\n");
    scanf("%d", &number);

    // Loop through all possible first factors.
    for (factor=1; factor<=number; factor++) {

        // Use integer division to check if this product works.
        if (factor*(number/factor) == number)
            printf("%d%d%d\n", factor, number/factor, number);
    } // end for

    return 0;
}
```

这两个程序内容相同，但显然，第二个程序要容易读和编辑得多。毫不奇怪，在创建这个示例时，我在输入第一个示例时犯了五个语法错误，而在输入第二个示例时则没有一个错误。





# 一维数组

## 11.1 一维数组 – 基本用法

### 如何定义数组

某些类型的任务需要大量相同类型的变量。例如，想象需要存储班级中所有学生的考试成绩。创建 30 个（或更多）变量并为每个变量命名会很繁琐。此外，引用所有适当的变量并恰当地使用这些变量会更加繁琐。

数组允许用户使用单个变量名声明许多（通常相关）相同类型的变量。在介绍如何声明数组之前，让我们先看看名为 test_scores、大小为 10 的数组的可视化表示：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_305_0.png)

特别是，这些变量的内存位置是连续的，并且请注意每个位置都被赋予一个“编号”，这被称为该特定变量的索引。（这些是写在方框外部的数字。）数组中的第一个有效索引始终是 0，最后一个是数组长度减一。

要创建数组，必须指定三个信息：

- 1) 每个变量将存储的信息类型。
- 2) 数组的名称
- 3) 数组将存储的元素数量。

数组声明的通用语法如下：

```
<type> <var name>[size];
```

在 C 的原始版本中，大小的表达式必须是常量。在 C99 中，此表达式可以是任何整数变量。但是，必须注意的是，在某些编译器下，变长数组并不总是以一致的方式工作。最好要么使数组的大小为常量，要么使用动态内存分配，这尚未教授。（此主题不在本课程范围内，因此不包含在本教材中。有关更多信息，请在其他地方查找 malloc、calloc、realloc 和 free 函数的用法。）

假设你想存储十个考试成绩。由于每个成绩保证是整数，因此将成绩存储在整数数组中是安全的。由于我们需要存储十个成绩，十将是我们的大小。变量的合理名称是 test_scores。以下是相应的变量声明：

```
int test_scores[10];
```

### 如何访问数组中的变量

一旦声明了变量，数组中的所有变量即可使用。请注意，此时这些变量均未初始化。也就是说，这些整数变量中可能存储任何值。要访问单个变量，必须使用方括号，并将该变量的索引放在括号中。以下表达式引用数组中的第一个变量：

```
test_scores[0]
```

此表达式可以在任何典型 int 变量可用的上下文中使用。事实上，管理此类表达式的规则与管理任何 int 变量的规则相同。它可以位于赋值语句的左侧，或作为任何算术表达式的一部分。例如，如果我们想将此变量设置为零，我们将执行以下代码行：

```
test_scores[0] = 0;
```

相应的图片如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_306_0.png)

同样，如果我们想计算前三个考试成绩的平均值，假设它们已经初始化，我们可以做类似下面的事情：

```
double avg = (test_scores[0]+test_scores[1]+test_scores[2])/3.0;
```

### 使用循环操作数组

当然，将数组中的每个变量单独设置为 0 会很繁琐：

```
test_scores[0] = 0;
test_scores[1] = 0;
test_scores[2] = 0;
etc.
```

因此，通常大多数程序员在操作数组时使用循环。以下循环将把上面数组中的每个变量设置为零：

```
int i;
for (i=0; i<10; i++)
    test_scores[i] = 0;
```

循环运行五次（共十次）后，数组将如下所示：

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|---|
| test_scores | 0 | 0 | 0 | 0 | 0 | | | | | |

循环结束时，数组将完全初始化：

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|---|
| test_scores | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

与数组相关的三个非常常见的任务如下：

- 1) 将数组中的每个项目设置为某个初始值。
- 2) 将值从用户或文件直接读入数组。
- 3) 将数组中每个变量的内容相加。
- 4) 打印出数组中的每个值。

这四项都可以使用 for 循环来处理。我们已经展示了如何完成第一项。

假设变量 i 已经声明，以下是完成最后三项任务的方法：

```
for (i=0; i<10; i++)
    scanf("%d", &test_scores[i]);
```

```
int sum = 0;
for (i=0; i<10; i++)
    sum += test_scores[i];
```

```
for (i=0; i<10; i++)
    printf("%d ", test_scores[i]);
```

请注意这四项任务之间的结构共性。在每种情况下，我们都使用 for 循环。循环索引从 0 开始，到数组长度减一结束。请注意，循环索引自然充当数组的索引，正好遍历数组中的每个项目一次，按顺序。对于涉及数组的许多任务，我们希望处理数组中的每个值一次，并且按顺序进行此处理是有效的。在这些循环的主体中，我们只需处理当前元素。你可以把它想象成一条装配线。for 循环自动化了从项目 0 到项目 1 到项目 2 等等的过程。在循环内部，我们只需指定必须对每个项目做什么，无论是将其设置为某个值、从用户输入初始化、累加还是将其打印出来。

让我们更仔细地看看上面第二段代码，它将数组 test_scores 中所有 10 个值相加。让我们假设我们已经用以下值初始化了数组（通过从用户读取）：89、47、75、94、97、100、82、65、79 和 61。另外，让我们引入变量 sum 并将其设置为零。另外，让我们开始 for 循环中的初始化语句。此时，我们的图片如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_308_0.png)

我们检查 i 是否小于 10，确实如此。然后我们执行以下语句：

```
sum += test_scores[i];
```

其中 i 等于 0。我们访问 test_scores[0]，它存储 89。然后将此值加到 sum 中。然后我们将 i 递增到 1：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_308_1.png)

由于 i 仍然小于 10，我们执行相同的语句。但这次，test_scores[i] 的值为 47，因为 i 是 1，这是本次循环。因此，我们将值 47 加到 sum 中（目前为 89）。在我们再次递增 i 后，我们有：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_308_2.png)

再迭代一次后，我们将 test_scores[2]（即 75）加到 sum 中，因为 i 等于 2。在第三次递增 i 后，我们的图片如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_308_3.png)

从这一点开始，希望清楚循环如何根据需要访问每个考试成绩以累加总和。这与循环章节中的示例非常相似，只是相加的值存储在数组中。我们只需指定要加到总和中的值，逐个指定。使用循环变量使我们可以根据需要轻松访问数组中的每个元素。

### 一个简单的示例程序

考虑从用户读取五个考试成绩并按逆序打印这些成绩的任务。我们已经概述了如何读取成绩。现在，我们必须考虑如何按逆序打印它们。上述想法按输入的相同顺序打印成绩。稍加思考就会发现，如果我们只是改变遍历索引的顺序，就应该能够按逆序打印成绩。也就是说，我们可以从最高可能的索引开始循环，并倒计时，每次循环减一。

以下是程序：

```
int main() {
    int i, test_scores[5];
    printf("Please enter 5 test scores.\n");
    for(i=0; i < 5; i++)
        scanf("%d", &test_scores[i]);
    printf("Here are the scores in reverse order: ");
    for(i=4; i >= 0; i--)
        printf("%d ", test_scores[i]);
    return 0;
}
```

### 数组初始化快捷方式

有时，如果无法利用循环轻松模式来初始化数组，则可以显式初始化值，如下所示：

```
int vals[10] = {4, 3, 3, 5, 4, 4, 3, 5, 5, 4};
```

左侧保持不变，但在右侧，我们有一个以左花括号开头，后跟每个初始值（按相应顺序，用逗号分隔），然后是右花括号和分号的表达式。

相应数组的图片如下：

| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|
| 4 | 3 | 3 | 5 | 4 | 4 | 3 | 5 | 5 | 4 |

顺便说一句，你能确定上面数组中存储的值的含义吗？你能猜出下一个值会是什么吗？（答案将在本章末尾，练习程序之前！）





## 常见数组错误回顾

使用数组编程时，始终牢记以下所有要点：

- 1. 越界错误：当你使用无效索引访问数组时会发生这种情况。例如，如果你按如下方式声明数组：

```
int test_scores[5];
```

并尝试访问 test_scores[5] 或 test_scores[-1]，你将试图访问一个不存在的变量，因为 test_scores 的有效索引范围是 0 到 4。通常，这些错误被程序中数组索引可能是复杂表达式这一事实所掩盖。很难判断某个特定表达式在算法执行的某个时刻是否会等于无效索引。

在下面这个微妙的数组越界示例中，假设数组已声明长度为 SIZE 并存储有意义的值：

```
int i;
for (i=0; i<=SIZE; i++)
    vals[i+1] = vals[i+1] + vals[i];
```

这里的问题是，在最后一次循环迭代中，i 将等于 SIZE - 1，但表达式 i+1 将计算为 SIZE，这是一个无效索引。

- 2. 未初始化数组的所有值。

- 3. 尝试给整个数组赋值，例如：

```
test_scores = 7;
```

这不会将 7 赋给数组 test_scores 的每个元素。事实上，这在语法上是不正确的。这是因为左侧不是整数变量，而右侧是整数表达式。

- 4. 未区分数组索引和特定索引处存储的数组值。虽然我们尚未见过此错误，但当程序员尝试统计各种频率时，它经常发生。

## 11.2 一维数组示例

## 数组示例：在数组中查找值

对数组执行的最常见任务之一是查找特定值。让我们来看看在一段代码中以直观方式做到这一点。假设数组 numbers 已填充值，长度为 SIZE，并且所有使用的变量都已适当定义。

```
int index, val;
```

```
printf("What is the number to search for?\n");
scanf("%d", &val);
int found = 0;
// Assume the length of numbers is SIZE.
for (index=0; index < SIZE; index++) {
    if (numbers[index] == val) {
        found = 1;
    }
}
```

```
if (found == 1)
    printf("%d was in the array.\n", val);
else
    printf("%d was NOT in the array.\n", val);
```

通常使用变量作为“标志”来跟踪某个事件是否发生。在此示例中，变量 found 跟踪整数 val 是否已在数组 numbers 中找到。最初，我们将此标志设置为 0。如果我们在数组中看到 val，可以将 found 改为 1，即 true。

以下是解决此问题的另一种方法：

```
for (index=0; index < SIZE; index++) {
    if (numbers[index] == val)
        break;
}
```

```
if (index < SIZE)
    printf("%d was in the array.\n", val);
else
    printf("%d was NOT in the array.\n", val);
```

这里的想法是，如果我们在数组中找到值并立即跳出循环，则 index 必须小于 SIZE。另一方面，如果 val 永远未找到，index 将等于 SIZE。

使用第一种技术的某些程序员可能会想稍微修改一下 for 循环的循环体：

```
for (index=0; index < SIZE; index++) {
    if (numbers[index] == val)
        found = 1;
    else
        found = 0;
}
```

但是，向原始 if 添加 else 子句会破坏先前正确的解决方案。相反，这个新解决方案不再正确。你能看出为什么吗？

让我们考虑一个示例，其中 SIZE 为 5，数组 numbers 存储值 18、13、9、27 和 20，我们要搜索的值 val 为 27。以下是循环开始时所有变量的快照：

| | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| numbers | 18 | 13 | 9 | 27 | 20 |
| val | 27 | | | | |
| index | 0 | | | | |
| found | 0 | | | | |

最初，我们将 numbers[index]（计算结果为 18）与 val（为 27）进行比较，发现它们不相等。这触发了 else 子句并将 found 设置为 0。然后我们将 index 改为 1，将 13（numbers[index]）与 27（val）进行比较，发现它们不相等并将 found 设置为 0。当 index 变为 2 时，found 第三次被设置为 0，因为 9 和 27 不相等。现在，让我们考虑当 index 为 3 时会发生什么。我们将比较 numbers[index]（为 27）与 val（也是 27）。这触发了 if 子句，我们的图片如下：

| | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| numbers | 18 | 13 | 9 | 27 | 20 |
| val | 27 | | | | |
| index | 3 | | | | |
| found | 1 | | | | |

但是，我们还没有结束。现在，我们将 index 设置为 4 并继续将 numbers[index]（为 20）与 val（为 27）进行比较。由于这两个不同，我们触发了 else 子句，它将 found 重新设置为 0。在我们将 index 递增到 5 并退出循环后，我们的图片如下：

| | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| numbers | 18 | 13 | 9 | 27 | 20 |
| val | 27 | | | | |
| index | 5 | | | | |
| found | 0 | | | | |

我们可以看到，如果最后一个数组值不等于 val，此调整后的代码将 found 设置为 0，表明我们从未见过要搜索的值。关键是，一旦我们将 found 设置为 1，我们就希望使其无法重新设置为 0。我们可以通过不使用 else 子句来做到这一点，即使可能很想把它加进去。

## 数组示例：统计值在数组中出现的次数

查找特定值与统计该值出现次数的任务非常相似。事实上，我们对前一个示例所做的唯一更改就是将变量 found 改为累加器变量，用于累加所选值出现的次数。因此，在 if 语句内部，我们不仅要将 found 设置为 1，还要给它加 1，以表示我们又看到了要搜索值的一个副本。我们还将更改变量名，使其更有意义。相关更改如下：

```
int numTimesSeen = 0;

// Assume the length of numbers is SIZE.
for (index=0; index < SIZE; index++) {
    if (numbers[index] == val) {
        numTimesSeen++;
    }
}

printf("%d was in the array %d times\n", val, numTimesSeen);
```

基本上，我们所做的就是像以前一样遍历数组中的每个值。现在，每当我们找到问题值时，只需加 1（就像做记号一样），表示我们又看到了该值一次。完成后，这个累加器变量 numTimesSeen 将存储 val 在数组 numbers 中出现的次数。我们将在未来示例中使用这个想法。

## 数组示例：查找数组中的最大值

这与从用户输入的数字列表中查找最大值的工作方式几乎相同。在此示例中，我们将首先从文件将这些值读入数组，然后遍历该数组查找最大值。假设文件 numbers.txt 包含恰好 100 个整数，由空白字符分隔。

```
#include <stdio.h>

#define SIZE 100

int main() {
    // Will store the raw data (numbers) here.
    int numbers[SIZE];

    // Open the array.
    FILE *ifp;
    ifp = fopen("numbers.txt","r");

    // Read in all of the data into the array.
    int i;
}
```

```
for (i=0; i<SIZE; i++)
	fscanf(ifp, "%d", &numbers[i]);
	fclose(ifp);

// Currently, our largest value is numbers[0].
int max = numbers[0];

// If we find a larger value, update.
for (i=1; i<SIZE; i++)
	if (numbers[i] > max)
		max = numbers[i];

printf("The largest value was %d.", max);

return 0;
}
```

读取值后，关键是简单地跟踪我们迄今看到的最大数字，从最小索引（0）到最大索引（99）遍历数组。基本上，我们最初将 max 设置为 numbers[0]，因为我们还没有看到任何其他数字。然后，我们遍历其余部分，并在找到更大的数字时更新 max。注意：解决此问题不需要数组。

## 数组示例：查找数组的众数

值列表的众数是列表中出现频率最高的值。在以下示例中，我们将读入恰好 100 个整数的列表，所有整数都在 0 到 999 之间（包含）。我们的程序将确定哪个值出现频率最高。在此示例中，我们将使用两个数组来简单地识别这个出现频率最高的值。从技术上讲，只需要一个数组（freq），但我们将使用第二个数组（numbers）以便在从文件读取值时更清晰。

我们将使用的两个常量如下：

```
#define SIZE 100
#define MAXVAL 999
```

第一段代码只是从文件读取值：

```
FILE *ifp;
ifp = fopen("numbers.txt","r");

int i;
for (i=0; i<SIZE; i++)
	fscanf(ifp, "%d", &numbers[i]);
fclose(ifp);
```


这与前面的示例完全一样。它只是从文件 numbers.txt 中逐个读取每个数字，并按顺序将这些值存储到数组 numbers 中。

接下来，我们必须初始化频率数组：

```
int freq[MAXVAL+1];
for (i=0; i<MAXVAL+1; i++)
    freq[i] = 0;
```

现在，关键代码是统计数组 numbers 中每个值的频率。频率数组是编程中的一个标准概念。在数组的每个索引处，你记录该值出现的次数。例如，如果 freq[5] = 3，这意味着值 5 在数据中出现了三次。因此，每当我们看到一个值（称其为 x），就必须给 freq[x] 加一：

```
for (i = 0; i < SIZE; i++) {
    int x = numbers[i];
    freq[x]++;
}
```

这里的关键思想是，numbers[i] 是从文件中读取的值，因此这是我们要在数组 freq 中访问的索引，以表示我们已经看到了 numbers[i]。

通常，大多数程序员将此代码缩短为如下形式：

```
for (i = 0; i < SIZE; i++) {
    freq[numbers[i]]++;
}
```

这段代码完成后，还有一项任务：遍历这些数据（freq）以找出哪个数字出现次数最多。本质上，我们想找到 freq 中存储最大值的索引。

为此，我们将假设最佳答案是 0，然后如果看到更好的就更新它：

```
int numTimesSeen = freq[0];
int value = 0;
for (i=0; i<MAXVAL+1; i++)
    if (freq[i] > numTimesSeen) {
        numTimesSeen = freq[i];
        value = i;
    }
```

这是我们之前见过的一种标准技术，用于在一组数字中找到最大值（或最小值）。由于我们还需要跟踪索引，因此存储两个值：出现次数最多的值本身，以及它出现的次数。

从技术上讲，有一种方法可以用一个变量来完成此操作：

```
int curmode = 0;
```

```
for (i=1; i<1000; i++)
    if (freq[i] > freq[curmode])
        curmode = i;
```

此解决方案认识到，如果存储存储最大值的索引，则在必要时也可以检索该最大值。

顺便说一句，一组数字可能有多个众数。如果在我们这里的程序设计中发生这种情况，哪个众数会被识别为答案？

如果仔细看，你会发现只有在找到严格更大的值时才会更改 curmode。因此，结论是如果有多个众数，该程序将识别出这些众数中的最小值。如果将大于号改为大于或等于号，则代码将识别出众数中的最大值。

如果想要识别所有众数，则在知道每个众数出现的次数后，还需要再遍历一次数据。这留给读者作为练习。

```
#include <stdio.h>
#define SIZE 100
#define MAXVAL 999
int main() {
// Will store the raw data (numbers) here.
int numbers[SIZE];
// Open the array.
FILE *ifp;
ifp = fopen("numbers.txt","r");
// Read in all of the data into the array.
int i;
for (i=0; i<SIZE; i++)
    fscanf(ifp, "%d", &numbers[i]);
fclose(ifp);
// Initialising our frequency array.
int freq[MAXVAL+1];
for (i=0; i<MAXVAL+1; i++)
    freq[i] = 0;
// Update the freq. array by adding one to its count.
for (i = 0; i < SIZE; i++) {
    freq[ numbers[i] ]++;
}

// Currently, our most frequent value is 0.
int numTimesSeen = freq[0];
int value = 0;

// If we find a more frequent value, update.
for (i=1; i<MAXVAL+1; i++)
    if (freq[i] > numTimesSeen) {
        numTimesSeen = freq[i];
        value = i;
    }

printf("The most frequent value was %d.", value);
printf(" It appeared %d times.\n", numTimesSeen);

return 0;
}
```

现在，让我们用较小的一组值来跟踪此程序。考虑一个示例，其中 SIZE 为 7，MAXVAL 为 8。假设文件包含以下五个值：8、2、3、6、8 和 6。将值读入 numbers 数组并初始化 freq 数组后，我们有以下图示：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_317_0.png)

此时，我们进入关键循环：

```
for (i = 0; i < SIZE; i++) {
    freq[numbers[i]]++;
}
```

将 i 设置为 0 后，我们首先需要计算 numbers[i]，此时其值为 8。现在，考虑将此表达式替换为值 8，使整个语句读作

```
freq[8]++
```

这很明显，这将取 freq[8] 的当前值（即 0），并加一。完成此操作并将 i 递增到 1 后，我们有：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_317_1.png)

此时，我们已经统计了一个数组值，频率数组显示到目前为止，我们没有看到 0 到 7 中的任何值，并且只看到 8 出现了一次。

我们再次进入循环并计算 numbers[1]，其值为 2。因此，我们必须执行的代码行等效于

```
freq[2]++;
```

这给变量 freq[2] 加一。一旦我们将 i 递增到 2，我们有：

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|---|
| numbers | 8 | 2 | 3 | 6 | 8 | 6 | 6 | | |
| i | | | 2 | | | | | | |
| freq | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |

我们的频率数组现在表明，我们目前已经看到 2 出现了一次，8 出现了一次。再经过两次循环后，我们的变量状态如下：

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|---|
| numbers | 8 | 2 | 3 | 6 | 8 | 6 | 6 | | |
| i | | | | | 4 | | | | |
| freq | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 1 | 0 | 1 |

这表明到目前为止，我们已经看到一个 2、3、6 和 8。继续循环，当 i 等于 4 时，numbers[i] 计算结果为 8。因此，循环中的整行代码等效于

```
freq[8]++;
```

由于 freq[8] 当前为 1，此代码行将把它改为 2：

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|---|
| numbers | 8 | 2 | 3 | 6 | 8 | 6 | 6 | | |
| i | | | | | | 5 | | | |
| freq | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 1 | 0 | 2 |

这表明在处理前五个数字后，我们已经看到 2、3 和 6 各出现一次，8 出现两次。当此循环完成时，变量的状态如下：

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|---|
| numbers | 8 | 2 | 3 | 6 | 8 | 6 | 6 | | |
| i | | | | | | | 7 | | |
| freq | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 3 | 0 | 2 |

现在我们准备好跟踪以下代码段：

```
// Currently, our most frequent value is 0.
int numTimesSeen = freq[0];
int value = 0;

// If we find a more frequent value, update.
for (i=1; i<MAXVAL; i++)
    if (freq[i] > numTimesSeen) {
        numTimesSeen = freq[i];
        value = i;
    }
```

在将 i 初始化为 1 后，我们的图示（不包括在整个代码段中保持不变的数组 numbers）如下：

请注意，在此代码段中，未访问数组 numbers。原因是此信息不再需要来解决问题。解决问题所需的一切都存储在数组 freq 中。

| 变量 | 值 |
|----------|-------|
| numTimesSeen | 0 |
| value | 0 |
| i | 1 |

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|---|
| freq | 0 | 0 | 1 | 1 | 0 | 0 | 3 | 0 | 2 |

当 i 为 1 时，我们进入循环并看到 freq[1]（即 0）不大于 numTimesSeen。因此，if 语句未被进入，我们将 i 递增到 2。当 i 为 2 时，我们现在查看 freq[2]，即 1。这确实大于 numTimesSeen，因此 if 语句触发，我们执行以下两行：

```
numTimesSeen = freq[i];
value = i;
```

第一行将 numTimesSeen 改为 freq[2]，即 1。第二行将 value 改为 i，即 2，然后我们将 i 递增到 3：

| 变量 | 值 |
|----------|-------|
| numTimesSeen | 1 |
| value | 2 |
| i | 3 |

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|---|
| freq | 0 | 0 | 1 | 1 | 0 | 0 | 3 | 0 | 2 |

因此，此时，我们的程序存储出现次数最多的数字是 2，并且它出现了一次。接下来，我们将 i 设置为 3 来遍历循环。我们访问 freq[3]，即 1，并看到这不大于 numTimesSeen。因此，i 递增到 4。当我们查看 freq[4] 然后 freq[5] 时，这两个值都是

不大于 numTimesSeen，因此如果这两次都跳过了该语句。当 i 递增到 6 后，我们的图景如下：

| numTimesSeen | value |
|--------------|-------|
| 1 | 2 |

| Index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|-------|---|---|---|---|---|---|---|---|---|
| freq  | 0 | 0 | 0 | 1 | 1 | 0 | 3 | 0 | 2 |

现在，当我们计算 freq[6] 时，发现它确实大于 numTimesSeen（其值为 1），因此进入 if 语句，并将 numTimesSeen 改为 3（即 freq[6]），将 value 改为 6（即 i）：

| numTimesSeen | value |
|--------------|-------|
| 3 | 6 |

| Index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|-------|---|---|---|---|---|---|---|---|---|
| freq  | 0 | 0 | 1 | 1 | 0 | 0 | 3 | 0 | 2 |

for 循环还会再运行几次，但在那几次中，if 语句都不会触发，因为数组 freq 中没有比 3 更大的值。可以看出，当此循环结束时，变量 numTimesSeen 正确地存储了 3，value 正确地存储了 6。这表明 6 在原始数字集中出现了恰好 3 次，且没有数字出现的次数超过此值。

## 数组示例：字符频率最高

与项频率相关的另一项常见任务是统计一段文本中每个字母的频率。频率分析，即查看每个符号在文本中出现的次数，是公元1000年左右至18世纪间破译者使用的关键技术。事实上，苏格兰的玛丽女王于1587年因使用频率分析解密的信息而被处决。有关此案的更多信息，请阅读西蒙·辛格（Simon Singh）所著的《密码本》（The Code Book）。

在此示例中，我们需要跟踪26个字母的频率。因此，我们只需要一个大小为26的数组，而不是前一个示例中使用的大小为1000的数组。我们将从输入文件中读取每个字符。在此示例中，我们将从 "input.txt" 读取，但此文件可以轻松设置为任何文本文件。

此外，我们将使用 ctype.h 中的以下宏：

```
// returns 1 if c is an alphabetic character, 0 otherwise.
int isalpha(int c){
```

```
// Returns the lowercase version of c.
int tolower(int c){
```

以下代码段用于统计所有频率：

```
fscanf(fin, "%c", &ch);
while (!feof(fin)) {
    if (isalpha(ch))
        freq[tolower(ch)-'a']++;
    fscanf(fin, "%c", &ch);
}
```

我们继续读取字符，直到遇到文件末尾。（当遇到其参数所指向文件的末尾时，函数 feof 返回 1。）假设在该代码段之前，频率数组已初始化为全 0。

请仔细注意此频率数组的索引方式。我们只希望在读取的字符为字母时进行索引。我们希望忽略所有其他字符。这就是 if 语句的目的。一旦知道某个字符是字母，我们就需要访问 freq 的正确数组索引。幸运的是，所有小写字母的 ASCII 值都是连续的。因此，两个小写字母的 ASCII 值相减，仅得到这两个字符相差的字母数。例如，'f' - 'c' 等于 3。因此，如果我们想将 a 的数量存储在索引 0，将 b 的数量存储在索引 1，等等，我们可以取当前字符 (ch) 并从中减去 'a'。这将给出我们想要的索引。最后，我们只需将此特定计数器变量加一即可。

完整程序以及打印频率图表的内容在下一页。

```
#include <stdio.h>

int main() {
    int index, freq[26];
    char ch;

    FILE *fin;

    // Open the file and set all frequencies to 0.
    fin = fopen("input.txt", "r");
    for (index = 0; index<26; index++)
        freq[index] = 0;

    // Continue reading chars until the end of file.
    fscanf(fin, "%c", &ch);
    while (!feof(fin)) {
        // Found an alphabetic character, tally it.
        if (isalpha(ch))
            freq[tolower(ch)-'a']++;
        // Read in the next character.
        fscanf(fin, "%c", &ch);
    }

    // Chart header.
    printf("Letter\tFrequency\n");

    for (index = 0; index<26; index++) {
        // Print out this letter, and how often it occurs.
        // Note the effective use of percent codes.
        printf("%c\t%d\n",(char) ('a'+index),
               freq[index]);
    }

    fclose(fin);

    return 0;
}
```

## 示例：何时需要数组

许多初学者在刚学会数组后，就会开始用数组解决所有问题，即使有时并不需要。重要的是要记住，某些包含大量输入值的问题并不一定需要使用数组。例如，如果我们只是想求一组值的总和，就不需要数组。我们只需要两个变量：一个用于读取当前值，另一个用于跟踪运行总和。

在以下示例中，我们想要识别从文件读取的100个整数列表中的最大数字（以及它出现的次数）。我们将在不将值读入数组的情况下完成此任务。相反，我们将在读取数字时直接处理它们，并随时跟踪需要知道的所有内容。

我们已经讨论过如何在读取数字列表时跟踪最大值。现在，我们需要为此解决方案添加一种情况：当等于当前最大值时。

基本上，如果我们读取的值等于当前选择的最大值，这意味着我们需要跟踪已经看到过多少个这样的值（暂时）。因此，我们做类似这样的事情：

```
if (score == max)
    numMax++;
```

在此代码段中，score 表示最后读取的分数，numMax 表示最大分数出现的次数。

在引入此更新后，每当我们看到新的最大分数时，也必须更新 numMax：

```
if (score > max) {
    max = score;
    numMax = 1;
}
```

完整程序包含在下一页。请确保像在众数示例中那样绘制类似的图表，以便在逐步执行程序时跟踪正在发生的事情。

```
#include <stdio.h>

int main() {
    FILE *fin;

    // We assume the test data is in this file.
    fin = fopen("testdata.txt", "r");

    int numTests;
    fscanf(fin, "%d", &numTests);

    int i, score, max, numMax = 1;
    fscanf(fin, "%d", &max);

    // Read in the rest of the scores.
    for (i=1; i<numTests; i++) {

        fscanf(fin, "%d", &score);

        // If we find an equal score, we've seen 1 more max.
        if (score == max) numMax++;

        // But if this score is higher, store it in max
        // and set the number of maximums to 1.
        else if (score > max) {
            max = score;
            numMax = 1;
        }
    }

    // Print out the highest score.
    printf("The maximum test score is %d.\n", max);

    // Print out how many people got the highest score.
    // Do a singular and plural case.
    if (numMax > 1)
        printf("%d people got the max score.\n", numMax);
    else
        printf("1 person who got the max score.\n");

    fclose(fin);

    return 0;
}
```

第296页的数组 vals 存储了每个对应索引的单词版本中的字母数量。因此，索引零存储 4，因为单词 zero 有 4 个字母；索引一存储 3，因为单词 one 有 3 个字母。

## 11.3 练习程序

这些问题的示例解答将于2013年初在以下网站提供：http://www.cs.ucf.edu/~dmarino/ucf/transparency/cop3223/book/

- 1) 编写一个程序，读取普通文本文件作为输入，并输出该文件中每个字母出现的次数。

- 2) 编写一个程序，读取包含测试分数的文本文件并打印分数的直方图。文件格式如下：文件的第一行包含一个正整数 n，表示测试分数的数量。接下来的 n 行每行包含一个测试分数。这些测试分数均为小于或等于 100 的非负整数。直方图中应为文件中每个不同的测试分数占一行，后跟该值对应的每个测试分数的一个星号。例如，如果文件中的测试分数为 55、50、50、95、95 和 98，则屏幕输出应如下所示：

```
55*
50**
95***
98*
```

- 3) 修改你在 #2 中的程序，使其为测试分数创建以下分组的 11 个桶：[0, 9]、[10, 19]、[20, 29]、...、[90, 99] 和 [100]。为每个桶打印一行，即使该桶中没有元素。例如，如果输入文件存储了程序 #2 中给出的值，则应打印的直方图如下：

```
0-9
10-19
20-29
30-39
40-49
50-59 *
60-69
70-79
80-89 **
90-99 ****
100
```

- 4) 编写一个程序，读取用户的一组飞镖投掷并计算用户的得分。假设用户输入 21 次飞镖投掷，每次投掷都是 1 到 20 之间（含）的单个整数。要计算用户的得分，请查看用户投掷超过三次的 15 到 20 之间（含）的每个数字，并累加第三次投掷后的投掷得分。例如，如果用户投掷了 5 个 20 分、3 个 19 分、4 个 18 分、6 个 14 分和 2 个 1 分，则用户的得分为 2×20+1×18 = 58，因为用户投掷的 20 分比 3 次多出了 2 次


比 3 多 1 个 18。14 不计分，因为只有 15 到 20 才计分。通过从文件读取掷骰数据来扩展此程序。自行设计文件格式。

- 5) 编写一个程序，从用户处读取 10 个不同的整数到数组中，顺序与用户输入的顺序相同，并计算数组中的逆序数。数组中的逆序是指较大的值出现在较小的值之前。列表 3, 6, 2, 1, 5, 4 有以下 8 个逆序：(3, 2)、(3, 1)、(6, 2)、(6, 1)、(6, 5)、(6, 4)、(2, 1) 和 (5, 4)。

- 6) 排列是给定数字集合的一种排序。例如，0、1 和 2 的 6 个排列为 (0,1,2)、(0,2,1)、(1,0,2)、(1,2,0)、(2,0,1) 和 (2,1,0)。编写一个程序，要求用户输入一个正整数 n，并输出从 0 到 n-1 的整数的随机排列。

- 7) 可以将 0、1、2、...、n-1 的整数排列视为一个函数。例如，当 n = 3 时，排列 2, 0, 1 可以视为函数 f，其中 f(0) = 2、f(1) = 0 且 f(2) = 1。考虑计算此函数的 f(f(x))：

f(f(0)) = f(2) = 1   f(f(1)) = f(0) = 2   f(f(2)) = f(1) = 0

现在，我们来计算 f(f(f(x)))：

f(f(f(0))) = f(1) = 0   f(f(f(1))) = f(2) = 1   f(f(f(2))) = f(0) = 2

请注意，此函数是恒等函数。也就是说，对于每个输入整数 x，f(x) = x。

对于所有给定的排列，如果作为函数（函数复合）连续应用足够多次，我们将返回到恒等函数，即数字按顺序排列的排列。

编写一个程序，要求用户输入一个正整数 n，然后要求他们输入 0、1、2、...、n-1 的值的一个排列。然后，计算该排列需要应用自身多少次才能产生恒等函数。

- 8) 一位苏丹有 n 颗宝石，他想将其放入 n 个盒子中。盒子标记为 0 到 n-1，并按顺时针方向排列成一个圆圈。（因此，盒子 n-1 之后的盒子是盒子 0。）他会将第一块宝石（宝石编号 1）放入盒子 0。从那里开始，他会向前跳过 k 个盒子，并将宝石编号 2 放入该盒子。例如，如果 k 为 3，第二块宝石将放入盒子 3。苏丹要么能够将每块宝石放入不同的盒子，要么，他最终会尝试将一块宝石放入已经有宝石的盒子中。在后一种情况下，苏丹会立即停止放置宝石。此过程完成后，按顺序打印出每个非空盒子的列表，说明其中包含哪个编号的宝石。例如，如果 n = 5 且 k = 2，输出应如下：

```
Box 0 contains stone 1,
Box 1 contains stone 4,
Box 2 contains stone 2,
Box 3 contains stone 5,
Box 4 contains stone 3.
```

或者，如果 n = 6 且 k = 4，输出应为：

```
Box 0 contains stone 1,
Box 2 contains stone 3,
Box 3 contains stone 1,
Box 4 contains stone 2.
```

附加问题：在什么条件下，苏丹能成功将所有宝石放入盒子中？

- 9) 苏丹决定采用一种新系统，该系统将始终成功地将宝石放入盒子中。因此，当他向前跳过 k 个盒子时，他将仅计算空盒子。因此，在问题 8 中给出的第一个示例中，在将宝石 3 放入盒子 4 后，他将跳过空盒子 1 并将宝石 4 放入盒子 3。最后，他将跳过空盒子 1，只为再次到达它以放置宝石 5。使用此新系统，当 n = 5 且 k = 2 的第一种情况的输出为：

```
Box 0 contains stone 1,
Box 1 contains stone 5,
Box 2 contains stone 2,
Box 3 contains stone 4,
Box 4 contains stone 3.
```

- 10) 编写一个程序，从 "pizza.txt" 读取一组披萨订单的信息并计算每个订单的总价格。具体来说，输入文件（"pizza.txt"）将按以下格式设置：

  - 1. 输入文件的第一行将包含一个正整数 n（n < 100），指定不同披萨订单的数量。
  - 2. 接下来的 n 行每行将包含一个正实数，指定相应披萨的价格。（第一行将包含披萨 0 的价格，下一行包含披萨 1 的价格，以此类推。）
  - 3. 以下一行将包含一个正整数 k（k < 50），表示需要评估的订单数量。
  - 4. 接下来的 k 行将包含每个订单的信息，每行一个订单。
  - 5. 这些行中的每一行将包含 n 个非负整数，分别表示订单中有多少个这些披萨。（例如，如果 n=5 且该行包含值 0 0 6 0 9，则该订单包含 6 片披萨 #2 和 9 片披萨 #4。）

对于 k 个测试用例中的每一个，输出一行，格式如下：

On day X, you will spend $YY.YY on pizza.

其中 X 是测试用例编号（从 1 开始），YY.YY 是披萨价格，小数点后正好显示 2 位数字。（注意：价格可能超过 100 美元，因此 YY 仅表示美元金额，而不是该美元金额的精确位数。）

### 示例输入文件（pizza.txt）

```
5
3.00
3.50
4.50
5.00
6.00
3
1 1 1 1 1
0 0 2 1 6
1 0 3 2 3
```

### 示例输出（对应示例输入文件）

```
On day 1, you will spend $22.00 on pizza.
On day 2, you will spend $50.00 on pizza.
On day 3, you will spend $44.50 on pizza.
```

# 二维数组

## 12.1 二维数组 – 基本用法

### 如何定义二维数组

我们倾向于将某些类型的数据视为二维表格结构，而不是像一维数组那样作为单个连续的行。例如，如果我们想编写一个井字棋程序，将游戏板的九个槽全部存储在一行中似乎很奇怪：

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|---|
| tttboard | | | | | | | | | |

相反，我们希望以下自然的表示：

| | 0 | 1 | 2 |
|---|---|---|---|---|
| 0 | | | |
| 1 | | | |
| 2 | | | |

有趣的是，计算机内部的内存只存储在一个维度中，因此实际上，二维数组中每个槽的位置更准确地建模为一长串内存位置。尽管如此，C 语言提供了一种机制，使程序员可以自然地思考存储在网格状结构中的数据，而不是单行。

本质上，要定义二维数组，必须在两组方括号内指定两个维度的长度：行数和列数。以下定义了一个 4 x 5 的整数数组：

```
int grid[4][5];
```

以下是程序员可视化刚刚创建的结构的一种方式：

| | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| 0 | | | | | |
| 1 | | | | | |
| 2 | | | | | |
| 3 | | | | | |

### 如何访问二维数组中的变量

要访问二维数组中的变量，必须使用方括号对数组的两个维度进行索引。例如，语句

```
grid[2][1] = 5;
```

将产生以下效果：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_332_0.png)

从技术上讲，可以按这种方式或另一种方式可视化此语句（将 5 存储在前一行和后一列中），但大多数人倾向于将第一个索引视为行号，第二个索引视为列号。无论使用哪种约定，关键是在整个程序中对可视化保持一致。由于计算机实际上并不“知道”区别，在某些方面，这并不重要。如果你知道在 grid[2][1] 中存储了什么，那么当你再次查看 grid[2][1] 时，你放在那里的任何东西都会在那里。

就像一维数组一样，上述形式中指定两个索引的任何表达式都完全像一个整数变量一样起作用。

### 第一个维度和第二个维度之间的区别

两个维度之间的关键区别在于二维数组在内存中的存储方式。对于前面的数组，20 个单元在内存中按以下顺序存储：

grid[0][0], grid[0][1], grid[0][2], grid[0][3], grid[0][4], grid[1][0], grid[1][1], grid[1][2], grid[1][3], grid[1][4], grid[2][0], grid[2][1], grid[2][2], grid[2][3], grid[2][4], grid[3][0], grid[3][1], grid[3][2], grid[3][3], grid[3][4]。

因此，数组中第一个索引为 0 的所有值在内存中是连续的，BUT 数组中第二个索引为 0 的所有值在内存中不是连续的。这意味着五个值 grid[0][0]、grid[0][1]、grid[0][2]、grid[0][3] 和 grid[0][4] 确实可以形成一个大小为 5 的一维数组。BUT，四个值 grid[0][0]、grid[1][0]、grid[2][0] 和 grid[3][0] 根本不形成一维数组，因为这些变量不在内存中连续位置。

因此，维度之间的关键区别在于，我们可以将行 0 中的一维数组称为 grid[0]，但没有办法将列 0 称为一维数组。出于当前目的，我们不会使用这一事实，但在函数中同时使用一维数组和二维数组时，这将很重要。





## 二维数组示例：乘法表

在小学阶段，每个孩子都被迫背诵乘法表。使用二维数组可以实现的最简单任务之一就是存储并打印乘法表。（从技术上讲，我们根本不需要数组来打印这个表，但这里使用它是为了展示数组如何存储信息的基本示例。）在数组的每个元素中，我们想要存储行号和列号的乘积。实现此目的的代码如下：

```
#define SIZE 10

int row,col;
int multitable[SIZE][SIZE];

for (row=0; row<SIZE; row++)
    for (col=0; col<SIZE; col++)
        multitable[row][col] = (row+1)*(col+1);
```

行号和列号都加了1，因为不需要有用于乘以0的行或列。

还要注意，双重for循环结构会自然地遍历数组中的每个元素，先访问第0行的每个元素，然后是第1行，第2行，以此类推。如果你难以想象发生了什么，可以尝试运行以下代码片段，它应该能阐明该循环结构遍历行和列的顺序：

```
int row,col;

for (row=0; row<SIZE; row++) {
    for (col=0; col<SIZE; col++)
        printf("(%d,%d) ", row, col);
    printf("\n");
}
```

特别是，运行这段代码时，输出如下：

```
(0,0) (0,1) (0,2) (0,3) (0,4) (0,5) (0,6) (0,7) (0,8) (0,9)
(1,0) (1,1) (1,2) (1,3) (1,4) (1,5) (1,6) (1,7) (1,8) (1,9)
(2,0) (2,1) (2,2) (2,3) (2,4) (2,5) (2,6) (2,7) (2,8) (2,9)
(3,0) (3,1) (3,2) (3,3) (3,4) (3,5) (3,6) (3,7) (3,8) (3,9)
(4,0) (4,1) (4,2) (4,3) (4,4) (4,5) (4,6) (4,7) (4,8) (4,9)
(5,0) (5,1) (5,2) (5,3) (5,4) (5,5) (5,6) (5,7) (5,8) (5,9)
(6,0) (6,1) (6,2) (6,3) (6,4) (6,5) (6,6) (6,7) (6,8) (6,9)
(7,0) (7,1) (7,2) (7,3) (7,4) (7,5) (7,6) (7,7) (7,8) (7,9)
(8,0) (8,1) (8,2) (8,3) (8,4) (8,5) (8,6) (8,7) (8,8) (8,9)
(9,0) (9,1) (9,2) (9,3) (9,4) (9,5) (9,6) (9,7) (9,8) (9,9)
```

考虑到原始代码片段，发生的情况是前一页中的每个索引都被填充为值 (row+1)*(col+1)。因此，该数组中的值如下：

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|
| 2 | 4 | 6 | 8 | 10 | 12 | 14 | 16 | 18 | 20 |
| 3 | 6 | 9 | 12 | 15 | 18 | 21 | 24 | 27 | 30 |
| 4 | 8 | 12 | 16 | 20 | 24 | 28 | 32 | 36 | 40 |
| 5 | 10 | 15 | 20 | 25 | 30 | 35 | 40 | 45 | 50 |
| 6 | 12 | 18 | 24 | 30 | 36 | 42 | 48 | 54 | 60 |
| 7 | 14 | 21 | 28 | 35 | 42 | 49 | 56 | 63 | 70 |
| 8 | 16 | 24 | 32 | 40 | 48 | 56 | 64 | 72 | 80 |
| 9 | 18 | 27 | 36 | 45 | 54 | 63 | 72 | 81 | 90 |
| 10 | 20 | 30 | 40 | 50 | 60 | 70 | 80 | 90 | 100 |

上面没有写出索引，但行（第一个索引）和列（第二个索引）的索引都从0开始到9结束。

当我们想要打印表格时，必须考虑的一件事是需要在每行末尾打印一个换行符。（这是我们在打印星号图案时见过的一个想法。）假设上面声明的变量：

```
for (row=0; row<SIZE; row++) {
    for (col=0; col<SIZE; col++)
        printf("%d\t", multitable[row][col]);
    printf("\n");
}
```

如果我们想让表格更花哨，带有行和列标题，我们需要先打印列标题，然后在打印每一行时先打印行标题。这为我们的解决方案增加了一点复杂性，但解决方案的任何部分都不比上面的解决方案更复杂。

解决此问题的完整程序如下。请注意，百分号代码 %4d 仅表示我们希望字段宽度为4个字符，左对齐。

```
#include <stdio.h>

#define SIZE 10

int main() {
    int row,col;
    int multitable[SIZE][SIZE];

    // Store the table.
    for (row=0; row<SIZE; row++)
        for (col=0; col<SIZE; col++)
            multitable[row][col] = (row+1)*(col+1);

    // Print out the column headers.
    printf( " *");
    for (col=1; col<=SIZE; col++)
        printf("%4d", col);

    // Go through each row.
    for (row=0; row<SIZE; row++) {
        // Print out the row header.
        printf("%4d", row+1);

        // Print out each value on this row.
        for (col=0; col<SIZE; col++)
            printf("%4d", multitable[row][col]);

        // Go to the next row.
        printf("\n");
    }

    return 0;
}
```

## 二维数组示例：帕斯卡三角形

在教学生展开幂次二项式的二项式公式时，教师通常会向学生展示帕斯卡三角形。只需在三角形中反复相加数字，就可以轻松计算出被称为二项式系数的相对复杂的值。以下是三角形的前几行：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_335_0.png)

可以轻松看出，三角形的外部由1组成，所有其他数字都由数字正上方前一行中的两个数字相加确定。⁶

此网格与普通乘法表的区别在于，每一行的值的数量不相同。第一行有1个值，第二行有2个值，以此类推。我们仍然需要声明一个方形二维数组，但最终只会在大约一半的数组中存储值。我们只需确保不访问另一半即可。

第一个值将存储在第0行、第0列。第二行的值将存储在第1行、第0列和第1行、第1列，以此类推。以下是值在数组中存储位置的可视化（未绘制索引）：

```
1
1   1
1   2   1
1   3   3   1
1   4   6   4   1
1   5   10  10  5   1
1   6   15  20  15  6   1
```

数组的右上角一半将保持未初始化，这没关系，因为我们永远不需要访问其中的任何变量。第一行显示存储在索引 (0,0) 中的内容，第二行显示存储在索引 (1,0) 和 (1,1) 中的内容。第三行显示存储在索引 (2,0)、(2,1) 和 (2,2) 中的内容，以此类推。

我们可以在声明数组后立即填充所有的1：

```
#define SIZE 11

int pascaltri[SIZE][SIZE];
int r;

for (r=0; r<SIZE; r++) {
    pascaltri[r][0] = 1;
    pascaltri[r][r] = 1;
}
```

关键在于意识到数组中1的位置。它们位于第一列和主对角线上。这些都是数组中第二个索引为0的所有元素。将对角线与其他所有内容区分开来的是，对角线中每个条目的行和列都相同。这就是为什么在上面的循环中使用索引 (r,r) 的原因。

从这一点开始，我们必须填充三角形的中间部分。如果我们仔细观察三角形，就会意识到计算单个值的公式如下：

```
pascaltri[row][col] = pascaltri[row-1][col-1] + pascaltri[row-1][col]
```

因此，只要我们按正确的顺序填充数组，就应该能够几乎完全使用上面写出的内容。关键在于，数组索引 (row-1, col-1) 和 (row-1, col) 中的值必须在我们尝试计算应存储在索引 (row, col) 中的内容时已经填充好。如果我们按递增数字顺序遍历行，这应该没问题，因为在我们接触当前行之前，row-1 上的所有值都会被填充好。

```
#include <stdio.h>
#define SIZE 11
int main() {
    int pascaltri[SIZE][SIZE];
    int r, c;
    // Initialize beginning and end of each
    // row to 1.
    for (r=0; r<SIZE; r++) {
        pascaltri[r][0] = 1;
        pascaltri[r][r] = 1;
    }
    // Fill in the table.
    for (r=2; r<SIZE; r++)
        for (c=1; c<r; c++)
            pascaltri[r][c] = pascaltri[r-1][c-1] +
            pascaltri[r-1][c];
    // Loop through each row of the table.
    for (r=0; r<SIZE; r++) {
        // Loop through each value of the row.
        for (c=0; c<=r; c++)
            printf("%4d ", pascaltri[r][c]);
        // Go to the next line.
        printf("\n");
    }
    return 0;
}
```

在此解决方案中，请注意双重循环结构的边界。我们从 r=2 开始，因为第0行和第1行已经完全填充完毕。我们从 c=1 开始，因为 c=0 已经被填充。另外，当 c < r 时停止内层循环，因为 c = r 也已经被填充。请注意，由于填充数组的顺序，pascaltri[r-1][c-1] 和 pascaltri[r-1][c] 在我们用它们来计算 pascaltri[r][c] 之前都已经被计算过了。可视化此程序功能的最佳方法是运行它。





## 二维数组示例：幻方

大小为 n 乘 n 的幻方是一个正方形，它包含数字 1、2、3、...、n²，每个数字恰好出现一次，并且每一行、每一列和每条对角线上的数字之和都相等。（如果你稍微做点数学计算，就会发现每一行、每一列和每条对角线都必须加起来等于 n(n² + 1)/2。）

下面是一个 3x3 幻方的示例：

| 8 | 1 | 6 |
|---|---|---|
| 3 | 5 | 7 |
| 4 | 9 | 2 |

我们将开发一个程序，读入一个潜在的 3x3 幻方，然后判断它是否确实是一个幻方。

我们的主要任务如下：

- (1) 将方阵的值读入一个 3x3 整数数组中。
- (2) 检查 1 到 9 中的每个数字是否在方阵中恰好出现一次。
- (3) 检查每一行、每一列和每条对角线的和是否等于 15。

第一项可以通过一个双重 for 循环来完成，该循环将每个项读入我们 3x3 数组中的连续位置。

第二项本身需要一个辅助数组，用于存储我们看到的 1 到 9 中每个数字出现的次数。这个想法应该很熟悉。这无非就是一个频数数组，就像我们在一维数组章节中之前的示例中见过的那样。在开始时，我们的频数数组将如下所示：

| 索引 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|
| 值 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

为了使我们的值构成一个真正的幻方，在我们遍历完这些数字后，频数数组必须如下所示：

| 索引 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|
| 值 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |

特别是，我们必须查看幻方中的每个单元格，取出该数字，并在频数数组中将相应索引的值加一。（本质上，一个数组中存储的值被用作另一个数组的索引。）

最后，如果发现每个数字在方阵中都恰好存储一次，我们就必须转到任务 #3。

我们需要检查以下内容：

- 3 行
- 3 列
- 2 条对角线

一种方法是使用八个独立的 if 语句。

虽然这是可行的，但我们希望一个易于扩展到 4x4 幻方或更大幻方的解决方案。

我们的关键想法是使用循环。基本设置如下：

```
for (i=0; i<3; i++) {
  // Checks if row i adds up to 15.
}
```

现在，我们的问题归结为确定行 i 是否加起来等于 15。具体做法如下：

```
sum = 0;
for (j=0; j<3; j++)
  sum = sum + square[i][j];

if (sum != 15)
  checksquare = 0;
```

注意：当我们将 checksquare 设置为 0 时，我们表示我们的方阵不是幻方。下面是三个行检查合并在一起：

```
for (i=0; i<3; i++) {
  // Checks if row i adds up to 15.
  sum = 0;
  for (j=0; j<3; j++)
    sum = sum + square[i][j];

  if (sum != 15)
    checksquare = 0;
}
```

检查列非常相似。最后，对角线可以通过暴力方式检查，即一个接一个地加上所有值。

```c
#include <stdio.h>

#define SIZE 3

int main() {
  int square[SIZE][SIZE], i, j, sum;

// Read in the user's magic square.
printf("Please enter your magic square.\n");
for (i=0; i<SIZE*SIZE; i++)
    scanf("%d", &square[i/SIZE][i%SIZE]);

// Initially, assume it's a magic square
int checksquare = 1;

// Used to see if each number appears exactly once.
int freq[SIZE*SIZE+1];

// Initialize all frequencies to 0.
// Note: We will NOT use index 0.
// in index 1, etc.
for (i=0; i<SIZE*SIZE+1; i++)
    freq[i] = 0;

// Go through each value in the square.
for (i=0; i<SIZE; i++) {
    for (j=0; j<SIZE; j++) {

        // Invalid value – not a magic square.
        if (square[i][j] < 1 || square[i][j] > SIZE*SIZE)
            checksquare = 0;

        // Adjust the appropriate frequency counter.
        freq[square[i][j]]++;
    }
}

// If any number from 1 to 9 doesn't appear once,
// it's not a magic square.
for (i=1; i<SIZE*SIZE+1; i++)
    if (freq[i] != 1)
        checksquare = 0;

// check each row
for (i=0; i<SIZE; i++) {

    // Here we find the sum of the values on row #1.
    sum = 0;
    for (j=0; j<SIZE; j++)
        sum += square[i][j];

    // If this row doesn't pass, not a magic square.
    if (sum != SIZE*(SIZE*SIZE+1)/2)
        checksquare = 0;
}

// Check each column.
for (j=0; j<SIZE; j++) {
    // Here we find the sum of column j.
    sum = 0;
    for (i=0; i<SIZE; i++)
        sum += square[i][j];

    // If this column doesn't pass, not a magic square.
    if (sum != SIZE*(SIZE*SIZE+1)/2)
        checksquare = 0;
}

sum = 0; // Check forward diagonal
for (i=0; i<SIZE; i++)
    sum = sum + square[i][i];
if (sum != SIZE*(SIZE*SIZE+1)/2)
    checksquare = 0;

// Check backward diagonal
sum = 0;
for (i=0; i<SIZE; i++)
    sum = sum + square[i][SIZE-1-i];
if (sum != SIZE*(SIZE*SIZE+1)/2)
    checksquare = 0;

// Output the result.
if (checksquare)
    printf("You have a magic square\n");
else
    printf("Not a magic square\n");

return 0;
}
```

让我们考虑对以下数值数组进行代码跟踪：

```
8 1 6
3 5 7
4 9 2
```

最初的双重循环结构遍历方阵中的每个项，并为每个数字在相应的频数数组中加一。因此，将要运行的等效代码行如下：

```
freq[8]++;
freq[1]++;
freq[6]++;
freq[3]++;
freq[5]++;
freq[7]++;
freq[4]++;
freq[9]++;
freq[2]++;
```

由于 freq 数组初始全为零，运行这些代码行后，数组中的每个元素（除了索引 0）都将存储 1。

当我们运行以下代码时：

```
for (i=1; i<SIZE*SIZE+1; i++)
  if (freq[i] != 1)
    checksquare = 0;
```

if 语句每次都会为假，因为每次求值的 freq[i] 都将是 1。因此，语句 checksquare = 0; 永远不会触发。

现在，我们来看以下代码：

```
for (i=0; i<SIZE; i++) {
  // Here we find the sum of the values on row $i$.
  sum = 0;
  for (j=0; j<SIZE; j++)
    sum += square[i][j];

  // If this row doesn't pass, not a magic square.
  if (sum != SIZE*(SIZE*SIZE+1)/2)
    checksquare = 0;
}
```

当 i 为 0 时，我们将 sum 设为 0，然后将以下三个值加到 sum 中：square[0][0]、square[0][1] 和 square[0][2]。

它们分别等于 8、1 和 6，因此当 j 循环结束时，sum 将等于 15。

然后，我们将此值与表达式 SIZE*(SIZE*SIZE+1) / 2 进行比较，该表达式也等于 15，因此 if 语句不会触发。

接下来，当 i 等于 1 时，我们将 sum 重置为 0。然后我们将 square[1][0]、square[1][1] 和 square[1][2] 加到 sum 中。

它们分别等于 3、5 和 7，因此当 j 循环结束时，sum 将等于 15。同样，if 语句不会触发。

然后我们将 4、9 和 2 相加得到 15，并发现这一行也是有效的。

接下来的代码：

```
// Check each column.
for (j=0; j<SIZE; j++) {
    // Here we find the sum of column j.
    sum = 0;
    for (i=0; i<SIZE; i++)
        sum += square[i][j];
    // If this column doesn't pass, not a magic square.
    if (sum != SIZE*(SIZE*SIZE+1)/2)
        checksquare = 0;
}
```

将把 8、3 和 4 相加得到 15。然后它将把 1、5 和 9 相加得到 15。最后它将把 6、7 和 2 相加得到 15。每次，sum 都将等于 15，if 语句永远不会触发。

接下来是：

```
sum = 0; // Check forward diagonal
for (i=0; i<SIZE; i++)
    sum = sum + square[i][i];
if (sum != SIZE*(SIZE*SIZE+1)/2)
    checksquare = 0;
```

这将把 square[0][0]、square[1][1] 和 square[2][2]，即 8、5 和 2 相加得到 15。

最后，反向对角线的逻辑最为棘手：

```
// check backward diagonal
sum = 0;
for (i=0; i<SIZE; i++)
    sum = sum + square[i][SIZE-1-i];
if (sum != SIZE*(SIZE*SIZE+1)/2)
    checksquare = 0;
```

关键在于，当我们在第 0 行时，需要第 2 列，或者更一般地说，需要 SIZE-1 列。当我们在第 1 行时，需要第 1 列，或者更一般地说，需要 SIZE-2 列。遵循这个模式，我们意识到列应该是 SIZE-1 减去行索引。因此，这段代码将把 square[0][2]、square[1][1] 和 square[2][0] 相加，它们分别是 6、5 和 4，得到 15。同样，if 语句不会触发。

一旦我们完成了所有这些检查，如果没有任何 if 语句被触发，我们知道我们有一个幻方并输出该结果。如果任何这些 if 语句被触发，checksquare 将为 0，相应的消息将在最后打印。

请注意，在该解决方案中，所有初始工作都已概括，以适用于 3x3 以外的其他大小的潜在幻方。

这样做迫使程序员真正确定许多模式，并想出如何将这些模式表达为代码。特别是，请注意每行、每列和每条对角线求和公式的使用。

还要注意这段代码的繁琐性。对于这个特定问题，这是不可避免的。事实上，在许多涉及二维网格的游戏中，除了像我们在这里所做的那样进行穷举搜索之外，别无他法。虽然这个程序看起来很复杂，但它的任何单独部分都并不十分复杂。成功组装这样一个程序的关键是首先将问题分解为几个不同的部分，并分别解决每个部分。（这通常看起来比整个任务不那么令人生畏。）在开发过程中，每次只应编写一段代码并在测试后再继续。一旦程序员相当确定测试过的部分能够工作，她就应该继续处理下一部分。

## 12.2 练习程序

这些问题的示例解答将于 2013 年初在以下网站提供：

[示例解答网站](http://www.cs.ncf.ca/~dmarrero/ucf/transparency/cop3223/book)

注意：大多数涉及二维数组的程序往往比本书中之前的许多示例更复杂。因此，这些练习问题的大多数解答都比前几章的练习程序要长得多，并且可能需要比之前的练习问题更多的时间。一旦引入函数（第 13、14 章），这些程序的所有解答都可以得到改进。

- 1) 编写一个程序，允许两个用户相互玩井字棋。要求用户输入 0 到 2 之间（包含 0 和 2）的整数，指定要放置棋子的方格的行和列。假设


确保两名用户都输入适当的输入。你的程序应在任一玩家获胜时立即识别出来，打印相应的消息并结束。如果棋盘填满后没有用户获胜，你的程序应打印结果为平局并结束。

- 2) 为问题 #1 中的程序添加错误检查，以便如果用户选择了无效的方格，你的程序会说明这一点并要求用户重新输入其移动。（你的程序应继续这样做，直到用户输入有效的移动。）

- 3) 编写一个程序，创建一个 5 x 5 的游戏棋盘，并用 0 到 4 之间的随机整数填充它。显示时，用户只会看到下划线。用户从棋盘的左上角开始（第 0 行，第 0 列），目标是到达棋盘的右下角（第 4 行，第 4 列）。每一步，询问用户是否想向上、向下、向左或向右移动。假设用户输入有效的移动。在典型移动中，用户移动到的方格上的数字是加到其得分上的数量。如果用户移动到存储 4 的方格，游戏结束且用户输掉（得分为 0）。如果用户移动到存储 0 的方格，游戏结束且用户的得分等于用户直到那时为止获得的点数。或者，如果用户在游戏结束前一路到达 (4,4)，用户的得分等于她在整个旅程中获得的点数，包括最后一个方格获得的点数。（注意：如果这个最后一个方格存储 4，用户会将这些点数加到其得分中。）

- 4) 为 #3 中的程序添加错误检查，以便如果用户输入的方向会将其移出棋盘或移动到其之前去过的方格，则不允许该移动，并要求用户重新输入。作为额外奖励，在提示用户移动时，只向他们展示四个可能移动中的有效移动列表。

- 5) 棋子游戏涉及从一个三角形棋盘开始，棋盘有五行孔（第 1 行 1 个孔，第 2 行 2 个孔，等等），15 个孔中有 14 个填满了棋子。你可以将一个棋子跳过另一个棋子，只要这样能让你落在空方格中。游戏的目标是最后只剩一个棋子。游戏开始时的空孔是中间的那个，位于第 3 行。初始游戏棋盘如下：

```
P
P P
P x P
P P P P
P P P P P
```

为了移动，请用户输入要跳跃的棋子的行和列，以及跳跃结束位置的行和列。（注意：行应编号为 1 到 5，第 R 行的有效列为 1, 2, ..., R。）假设输入的值是有效的。你应该移除跳跃起始位置和结束位置之间的棋子，并将原始棋子从起始位置移动到结束位置。例如，在游戏开始时，如果我们从第 5 行第 4 列移动到第 3 行第 2 列，结果棋盘将是：

```
P
P P
P P P
P P x P
P P P x P
```

- 6) 为 #5 中的程序添加错误检查，以便如果用户输入了跳跃的无效信息，则会重新提示他们输入。作为额外增强，让用户选择他们想要跳跃的棋子，然后为他们提供可以跳跃到的可能位置。

- 7) 编写一个程序，从文件中读取两个 3 x 3 矩阵，将矩阵相加并将结果打印到屏幕上。

- 8) 编写一个程序，从文件中读取两个 3 x 3 矩阵，将矩阵相乘并将结果打印到屏幕上。

- 9) 编写一个程序，在 5 x 5 网格上随机生成 5 个不同的位置，用 "*" 字符填充这些位置，其余位置用空格字符填充，并将网格打印到屏幕上。为清晰起见，在同一行的方格之间打印一个空格。

- 10) 修改 #9 的程序，使其不在所有没有炸弹（由星号字符标记）的位置放置空格字符，而是放置一个反映该方格相邻炸弹数量的单个字符，如扫雷游戏中所做。例如，可能打印的一个棋盘如下：

```
* 3 * 2 1
2 * 3 * 1
1 2 3 2 1
0 1 * 1 0
0 1 1 1 0
```

# 编写函数

## 13.1 调用函数：快速回顾

### 常用函数

我们已经有大量调用函数的经验。我们使用过的一些函数示例如下：

- printf
- scanf
- pow
- sqrt
- srand
- rand

### 调用函数所需的信息

为了调用这些函数，我们需要知道函数签名或原型，以及函数执行的任务描述。函数原型包括以下信息：

- 1) 返回类型
- 2) 名称
- 3) 形式参数列表

pow 函数（来自数学库）的原型如下：

```
double pow(double x, double y);
```

仅凭这些信息就足以让我们确定对 pow 函数的调用在语法上是否正确。简单来说，语法正确的调用必须使用正确的名称（pow），后跟括号。括号内必须存在两个表达式，用逗号分隔，且两个表达式都必须是 double 类型。这两个表达式称为实际参数。请注意，“double”、“x”和“y”不需要出现在任一实际参数中。最后，函数调用必须位于允许 double 类型表达式的代码行中。

### 前置条件和后置条件

当然，为了评估对 pow 函数的调用是否被正确用于解决给定问题，我们必须知道该函数解决什么问题以及在什么条件下解决该问题。这些条件称为函数调用时必须为真的“前置条件”，而函数解决的问题称为“后置条件”。例如，sqrt 函数的前置条件（原型如下所示）是形式参数 x 必须大于或等于零。

```
double sqrt(double x);
```

如果对该函数的调用提供了一个非负的实际参数，则该函数承诺返回该实际参数的平方根。这就是该函数的后置条件。

之前展示过的同时包含对 pow 和 sqrt 函数调用的示例是以下代码行，用于确定笛卡尔平面上两点之间的距离：

```
double dist = sqrt(pow(x1-x2,2)+pow(y1-y2,2));
```

首先被求值的函数调用是对 pow 函数的第一次调用。它的两个实际参数分别是 x1-x2 和 2。这两个表达式都是 double 类型。（在原始示例中，x1 和 x2 已定义为 double 类型。）

在这个特定示例中，程序员已经确保 sqrt 函数的前置条件会被满足，因为所有实数的平方都是非负的。然而，在其他示例中，程序员应该检查以确保前置条件会被满足。以下是利用 sqrt 函数并进行此检查的第二个示例：

```
if (b*b - 4*a*c >= 0) {
    printf("The roots are %lf", (-b+sqrt(b*b-4*a*c))/(2*a));
    printf(" and %lf\n", (-b-sqrt(b*b-4*a*c))/(2*a));
}
else {
    printf("Sorry, your roots are complex.\n");
}
```

在这段代码中，我们假设 a、b 和 c 是已赋值的 double 类型。然而，表达式 b*b-4*a*c 可能具有负值。由于这是我们想要开平方根的值，我们必须小心只在该量为非负的情况下才这样做。if 语句确保了这一点。else 子句允许我们在条件不满足时优雅地处理这种情况。

### 13.2 编写函数

### 老板-员工类比

程序员在编写函数时的观点需要与调用函数时略有不同。在调用函数时，他不关心函数是如何


函数执行其任务，但他关心函数做什么以及如何正确调用函数。在编写函数时，他必须采取相反的方法：他必须只关心解决问题，而不关心该解决方案可能如何被调用他正在编写的函数的函数使用。

为了打个简单的比方，当调用函数时，我们就像公司的CEO，召集一名员工为我们完成一项任务。我们不关心（在合理范围内）员工是如何执行任务的，但我们关心他们返回给我们的结果。当然，在这种情况下，我们需要知道员工解决了什么具体问题，以及需要告诉他什么，以确保他正确执行任务。在员工眼中，他不关心大局，但他需要正确完成手头的任务。他确实关心解决问题所用的过程。但一旦他完成任务并将答案返回给老板，他的责任就结束了。此外，只有在给予员工所需的适当信息时，他才能完成任务。在编写函数时，我们将假设已经获得了完成任务所需的信息。

## 编写幂函数

考虑编写一个适用于非负整数指数的幂函数。让我们先看看整个函数，然后再解释它的每个部分：

```
// Pre-condition: exponent >= 0
// Post-condition: Returns base raised to the power
//                 exponent.
double mypow(double base, int exponent) {
    double answer = 1;
    int i;

    for (i=0; i<exponent; i++)
        answer = answer*base;

    return answer;
}
```

在着手编写此函数时，我们假设 base 和 exponent 已经具有值。我们的任务是进行适当的计算。为此，我们可以在函数内部声明所需的任何变量。这些变量称为局部变量，因为它们仅存在于函数的作用域内。base 和 exponent 都是形式参数，一旦函数实际开始执行，它们的行为与局部变量完全相同。任何局部变量的名称都不能与任何形式参数的名称相同，这一点非常、非常重要。

我们决定，为了解决问题，需要引入两个新变量：

- 1) answer，用于累加我们的运行总计
- 2) 一个索引变量，用于计算我们乘以 base 的次数。

我们将 answer 设置为 1，因为如果指数为 0，这就是答案。从那里开始，我们运行一个 for 循环来累加 answer，每次将旧的 answer 乘以 base，从而计算出下一个指数。

一旦此循环终止，变量 answer 就会存储所提出问题的正确答案。此函数的任务是返回这个值。为此，我们只需使用 return 关键字，后跟要返回的值。

请注意，任何正确类型的表达式都可以跟在 return 后面。整个语句称为 return 语句。表达式的值会被求值，并且只有这个值会返回给调用它的函数。

## 13.3 带函数的程序布局

### 程序不同部分的顺序

现在，让我们看看如何布局一个使用比 main 更多函数的完整程序。特别是，以下是程序组件的一种可能顺序：

- 1) #includes
- 2) #defines
- 3) 函数原型
- 4) main
- 5) 其他每个函数，顺序任意

重要的是要认识到，没有函数被放置在任何其他函数内部。所有函数都单独列出。一个函数的右花括号必须出现在下一个函数的左花括号之前。

### 示例问题：投资

以下利用 mypow 函数的程序解决了这样一个问题：如果将资金以固定利率投资于账户若干年，资金会以什么倍数因子增加。程序会提示用户输入账户的利率和投资年数。

使用单利公式，我们发现，以 r 的利率投资 P 美元 n 年后（r 表示为小数），我们拥有的金额为：

```
P(1 + r)^n.
```

如果将其除以我们的初始金额 P，我们会发现，在这些年份里，我们的资金乘以了

```
(1 + r)^n.
```

请注意，这个计算只不过是一个指数。在我们的代码中，这就是我们将调用 mypow 函数的地方。

还要注意，这个指数的底数不是一个简单的变量，而是一个完整的表达式。如前所述，实际参数（即我们调用函数时提供的信息）可以是任何表达式，不必是简单的变量。

### 示例程序

```c
#include <stdio.h>

double mypow(double base, int exponent);

int main() {
    double rate;
    int numyears;

    // Get user data.
    printf("What percent interest does your account earn?\n");
    scanf("%lf", &rate);

    printf("For how many years will you invest at this rate?\n");
    scanf("%d", &numyears);

    // Convert percentage to decimal.
    rate /= 100;

    // Calculate result and print -- note that actual parameters.
    double factor = mypow(1+rate, numyears);

    printf("Your money will multiply by a factor of %lf\n", factor);

    return 0;
}

// Pre-condition: exponent >= 0
// Post-condition: Returns base raised to the power
//     exponent.
double mypow(double base, int exponent) {
    double answer = 1;
    int i;

    for (i=0; i<exponent; i++)
        answer = answer*base;

    return answer;
}
```

现在，让我们通过一个简单的示例来跟踪此过程，用户输入利率为 10%，年数为 3。理解函数调用另一个函数时计算机内部发生的情况至关重要，最好通过图片来完成。

在过去，我们查看过 main 函数的内存，为每个变量绘制方框。对于多函数程序，每个函数在执行时都有自己的内存。当函数终止时，其内存会消失。通过对上述代码的以下跟踪，这些概念应该变得清晰。

### 图片视图

当程序启动时，只有 main 拥有内存，图片如下所示：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_354_0.png)

一旦执行语句 rate /= 100;，我们的图片如下所示：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_354_1.png)

现在，我们来到这一行
double factor = mypow(1+rate, numyears);

右侧会先求值。这个表达式涉及一个函数调用。在设置函数调用时，我们为 mypow 函数预留一些独立的内存。由于该函数接受两个参数，我们为其两个形式参数设置方框。此时，我们的图片如下所示：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_354_2.png)

接下来，实际参数 rate 和 numyears 会被求值。这些值随后被复制到 mypow 内存中对应的形式参数中。在本示例中，这两个值分别为 1.1 和 3。随即的图片是：

| main | mypow |
| :--- | :--- |
| rate .1 | base 1.1 |
| numyears 3 | exponent 3 |

此步骤后，控制权交给函数 mypow。函数 main 将保持非活动状态（保持其确切状态），直到 mypow 函数运行并将值返回给 main。

让我们再看看 mypow：

```cpp
double mypow(double base, int exponent) {
    double answer = 1;
    int i;
    for (i=0; i<exponent; i++)
        answer = answer*base;
    return answer;
}
```

让我们现在只关注 mypow 的内存。我们将为局部变量 answer 和 i 添加方框，显示 i 设置为 0 后的图片：

| main | mypow | answer 1 |
| :--- | :--- | :--- |
| rate .1 | base 1.1 | i 0 |
| numyears 3 | exponent 3 | |

循环一次迭代后，我们有：

| main | mypow | answer 1.1 |
| :--- | :--- | :--- |
| rate .1 | base 1.1 | i 1 |
| numyears 3 | exponent 3 | |

for 循环的最后一次迭代后，我们的图片如下所示：

| main | mypow | answer 1.331 |
| :--- | :--- | :--- |
| rate .1 | base 1.1 | i 3 |
| numyears 3 | exponent 3 | |





此时，mypow 函数将返回指定的表达式，其值为 1.331。该值返回到 main 中，其中声明了变量 factor，并将此返回值存储在其中：

```
main
rate   .1   factor  1.331
numyears   3
```

当然，从这一点开始，printf 执行，打印出正确的乘数因子。

回顾一下，当我们跟踪带有函数调用的代码，逐一查看所有细节时，相关步骤如下：

- 1) 为函数创建独立的内存，为形式参数创建变量。
- 2) 对函数调用中的每个实际参数求值，并将这些值复制到相应的形式参数槽中。
- 3) 跟踪函数中的代码，仅访问既是形式参数又是函数局部变量的变量。
- 4) 当函数准备返回值时，对该值求值，擦除函数的内存，并将此返回值合并到函数调用出现的语句中。（在我们的示例中，这意味着将此值存储到变量 factor 中。在其他示例中，这可能意味着打印出该值或将其用于更复杂的表达式。）

如前所述，如果我们正在编写函数，只需考虑手头的任务。请注意，在编写 mypow 函数时，我们不需要知道其他人将使用它来计算投资收益。事实上，在编写函数时考虑这一点可能只会让我们感到困惑。

## 13.4 避免常见错误

### 示例函数：Comp. Grade

初学者在函数中常见的错误之一是，为参数列表中已有的信息添加 printf 和 scanf 函数。请考虑以下函数，它根据字母等级计算相应的点数值：

```
// Precondition: The function takes in a single character as a parameter. The character MUST BE one of the following: 'A', 'B', 'C', 'D', or 'F'.
// Postcondition: The function will return a numerical value in between 0 and 4 corresponding to the parameter passed to it. If the grade is invalid, -1 will be returned.
```

```
int Comp_Grade(char grade) {
    if (grade == 'A')
        return 4;
    else if (grade == 'B')
        return 3;
    else if (grade == 'C')
        return 2;
    else if (grade == 'D')
        return 1;
    else if (grade == 'F')
        return 0;
    else
        return -1;
}
```

### 函数的错误版本

关键在于，如果对该函数进行调用，调用者将为 grade 提供一个值。特别是，尽管诱人地按照以下方式编写函数：

```
int Comp_Grade(char grade) {
    printf("Enter your grade.");
    scanf("%c", &grade);
    if (grade == 'A')
        return 4;
    else if (grade == 'B')
        return 3;
    else if (grade == 'C')
        return 2;
    else if (grade == 'D')
        return 1;
    else if (grade == 'F')
        return 0;
    else
        return -1;
}
```

这正是你不想做的事情。用户输入的任何内容都将覆盖刚刚分配给形式参数 grade 的有意义值。请考虑调用 Comp_Grade 的以下 main 函数：

```
int main() {
    char let;
    printf("Enter your grade.\n");
    scanf("%c", &let);
    printf("You earned %d points.\n", Comp_Grade(let));
    return 0;
}
```

### 图示视图

Comp_Grade 函数获得控制权时的内存图如下（假设我们输入字母 'B'）：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_358_0.png)

此时，在（错误的）Comp_Grade 中首先运行的语句是 printf。随后是另一个 scanf。首先，这不应该发生，因为我们不应该输入两个值。但是，如果用户确实输入了一个值，假设这次他们输入了 'C'，那么我们的图片将变为如下所示：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_358_1.png)

从这一点开始，if 语句运行，选择第三个分支并将值 2 返回给 main。此时，main 接收此值并将其打印出来。当然，问题是 2 与最初输入的字母 B 的值不符。发生的情况是，我们要求函数查找 B 的数值，但随后我们 *覆盖* 了存储 B 的变量，擦除了这些关键信息。因此，返回值 2 只是不正确。因此，除非我们稍后将看到的少数情况，否则不要在函数中要求用户输入形式参数的值。通常情况下，这些参数的有意义值已经传递给了函数，这些值不应被覆盖。

## 13.5 实际参数与形式参数的区别

### Max3 示例

在之前的示例中，形式参数的名称与实际参数表达式中的变量名称有显著不同。但是，每个函数都可以使用它选择的任何名称来命名变量。因此，两个函数拥有完全相同名称的变量是可能的，但不是必须的。当这种情况发生时，有时会让初学者感到困惑。以下示例应说明两者之间的区别。在此示例中，我们从用户处读取四个值，并打印出两个最大值的和。

```
#include <stdio.h>
```

```
int Max3(int a, int b, int c);
int main() {
    int a, b, c, d;
    int max1, max2;

    printf("Enter the four values.\n");
    scanf("%d%d%d%d", &a, &b, &c, &d); // Read input.

    max1 = Max3(a+b, a+c, a+d); // Compute max of 3 pairs
    max2 = Max3(b+c, b+d, c+d); // Compute the max of the
                                // other 3 pairs.

    if (max1 > max2)
        printf("The maximum sum of 2 values is %d\n", max1);
    else
        printf("The maximum sum of 2 values is %d\n", max2);

    return 0;
}
```

```
// Pre-condition: All parameters are integers.
// Post-condition: The largest value of the 3 is returned.
int Max3(int a, int b, int c) {
    if ((a > b) && (a > c))
        return a;
    else if (a > c)
        return b;
    else
        return c;
}
```

### 图示跟踪

让我们跟踪此示例，用户输入以下四个数字：3、6、8 和 9。用户输入值后，我们的内存图如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_359_0.png)

接下来，我们来到函数调用 Max3(a+b, a+c, a+d)。首先，我们为 Max3 函数分配内存，为形式参数 a、b 和 c 创建空间，它们与 main 中的 a、b、c 和 d 完全分离：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_360_0.png)

接下来，我们对 main 中三个实际参数的值求值。main 中的 a+b 当前为 11。main 中的 a+c 当前为 9，main 中的 a+d 当前为 12。正是这三个值 11、9 和 12 分别被复制到 Max3 中的相应形式参数（a、b 和 c）中：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_360_1.png)

现在，控制权转移到 Max3。随着 Max3 运行，if 语句的前两个子句求值为 false，因此函数返回 c 的值 12。该值返回到 main 并赋给变量 max1：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_360_2.png)

一旦返回到 main，接下来要执行的代码行是 max2 = Max3(b+c, b+d, c+d)；

我们重复相同的步骤。这次实际参数的值分别为 14、17 和 15。因此，实际参数值被复制到 Max3 的形式参数后的图片如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_360_3.png)

函数运行后，第二个 if 子句将被求值为 true，并返回值 17。然后由于赋值语句，该值存储在 max2 中：

```
main

a 3 c 6

b 8 d 9

max1 12 max2 17
```

从此处，main 中比较 max1 和 max2，并打印出 max2 的值 17。

希望本示例清楚地说明，main 中的 a、b、c 和 d 与函数 Max3 中的 a、b 和 c 完全独立。此外，在不同的函数调用期间，Max3 中的 a、b 和 c 可以存储完全不同的内容。这正是函数在创建更大型计算机程序时如此灵活和有用的原因。

## 13.6 空函数

在我们迄今看到的每个示例中，我们创建的函数始终返回一个值。可以创建不返回任何内容的函数。这些函数称为空函数。在语法上，当我们编写它们的返回类型时，我们会写下单词 void。

一个非常简单的空函数是仅打印一些信息的函数：

```
void printGreeting() {
    printf("Good morning!\n");
}
```

与返回值的函数不同，空函数应作为单行代码中的单个语句来调用。

```
printGreeting();
```

虽然此函数不接受任何参数，但空函数可以接受参数也没有理由不能。事实上，好消息是，我们为返回值的函数学习的所有参数传递规则也适用于空函数。

将函数设为空函数的原因是，没有需要返回给调用函数的有用信息。在上面的示例中，函数的工作是打印问候语。完成后，没有需要传递的信息。




返回到调用函数。Void函数被赋予一个任务，一旦完成，它们就简单地结束并将控制权返回给调用函数。

虽然看起来不必要，但void函数允许有return语句。与返回值不同，void函数中的return语句应如下所示：

```
return;
```

在跟踪函数时，如果到达这一行，立即停止跟踪该函数并返回到调用函数，然后继续跟踪该函数。

## 13.7 Void函数示例——打印图形

### 多次打印字符

在循环章节中，我们确定了如何使用'*'字符打印图形设计。回顾打印的各种设计后，一个常见的任务一再出现：

打印特定字符（称其为c）特定次数（称此为n）。

每当可以识别出常见任务时，创建一个执行该任务的函数是有意义的，这样函数可以编写一次然后多次调用。

让我们称执行此任务的函数为printChars。它需要接受上面指定的两个参数：要打印的字符和打印次数。由于函数的工作是打印，一旦打印完成，就不需要向调用函数返回任何值。这表明该函数必须是void。因此，带有前置条件和后置条件的函数签名是：

```
// Pre-conditions: c is a printable character and n >= 0.
// Post-conditions: c will be printed n times.
void printChars(char c, int n);
```

让我们考虑实现此函数。由于我们想要重复某事n次，我们应该有一个循环：

```
void printChars(char c, int n) {
    int i;
    for (i=0; i<n; i++)
        printf("%c", c);
}
```

### 直角三角形示例

现在我们已经巩固了这个函数，可以创建一个打印直角三角形的函数。回想一下，当n = 5时，我们的三角形将如下所示：

```
*
**
***
****
*****
```

由于我们正在编写函数，也可以指定想要的字符。我们的函数签名将如下所示：

```
void printTriangle(char c, int n);
```

在完成此函数时，我们只需记住要完成的步骤如下：

- 打印字符c的1个副本
- 转到下一行
- 打印字符c的2个副本
- 转到下一行
- 打印字符c的3个副本
- 转到下一行
- ...
- 打印字符c的n个副本
- 转到下一行

这样写出来后，很明显我们需要一个循环，并且循环内部需要两条语句——第一条是对printChars的函数调用，第二条是常规printf。以下是该函数：

```
// Pre-conditions: c is a printable character and n >= 0.
// Post-conditions: A triangle design will be printed
//                  with the character c on n rows.
void printTriangle(char c, int n) {
    int i;
    for (i=1; i<=n; i++) {
        printChars(c, i);
        printf("\n");
    }
}
```

此解决方案的关键在于，对于每一行，我们确定需要打印字符c恰好i次。事实上，我们可以用对printChars的另一个函数调用来替换循环中的第二行：

```
printChars( '\n', 1);
```

这说明了printChars函数的灵活性。

### 反向直角三角形示例

为了进一步说明函数的组合能力，让我们现在开发一个打印“反向”三角形的函数。例如，由星号组成的五行反向三角形将如下所示：

```
*****
****
***
**
*
```

一些分析将产生一个与printTriangle非常相似的函数，但它以相反的顺序遍历循环：

```
// Pre-conditions: c is a printable character and n >= 0.
// Post-conditions: A backward triangle design will be
// printed with the character c on n rows.
void printBackTriangle(char c, int n) {
    int i;
    for (i=n; i>0; i--) {
        printChars(c, i);
        printf("\n");
    }
}
```

### 侧向金字塔示例

现在，考虑打印侧向金字塔的问题：

```
*
**
***
****
*****
******
*****
****
***
**
*
```

仔细检查这个形状（大小为5的侧向金字塔）后，我们发现它实际上由一个大小为5的常规三角形，后跟一个大小为4的反向三角形组成。由于函数可以调用其他函数，我们按以下方式创建一个名为pyramid的函数：

```
// Pre-conditions: c is a printable character and n >= 0.
// Post-conditions: A backward triangle design will be
//                  printed with the character c on n rows.
void printSidePyramid(char c, int n) {
    printTriangle(c, n);
    printBackTriangle(c, n-1);
}
```

### 平行四边形示例

现在，让我们考虑打印另一个形状：平行四边形。我们的平行四边形将具有高度和宽度。例如，一个高3个单位、宽5个单位的平行四边形将如下所示：

```
*****
 *****
  *****
   *****
```

这个形状不同之处在于，星号并不总是从行的最左列开始。除了第一行之外，所有行都有位于星号前面的空格。特别是，每行都有不同数量的空格（0、1、2等），而星号数量相同（width）。因此，我们的计划如下：

- 遍历每一行。
  - 根据所在行打印正确数量的空格。
  - 打印width个星号
  - 打印换行符以进入下一行。

以下是该函数：

```
// Pre-conditions: c is a printable character and n >= 0.
// Post-conditions: A parallelogram with the desired height
//                  and width is printed with the char c.
void printParallelogram(char c, int height, int width) {
    int i;
    for (i=0; i<height; i++) {
        printChars(' ', i);
        printChars(c, width);
        printf("\n");
    }
}
```

由于我们打印的行数是height，这就是控制循环运行次数的值。还要注意，索引变量i从0开始而不是1。这是因为第一行应该打印零个空格。本质上，变量i跟踪该行需要打印多少个空格。请注意，我们有灵活性将空格字符传递给printChars，因为这正是我们想要在行的第一部分打印的内容。其次，我们可以指定打印空格和字符c的不同次数。

### 将所有部分组合在一起

我们现在可以将所有这些部分编织在一起，组成一个小程序，为用户提供以下选择：

- 打印三角形。
- 打印“反向”三角形。
- 打印“侧向”金字塔。
- 打印平行四边形。

添加一个负责打印菜单、读取用户菜单选择并返回它的函数是有意义的。该函数还可以在用户输入有效选择之前反复提示用户选择。

完整的程序如下所示。

```
// Arup Guha
// 3/26/2010
// An example that uses void functions to print various shapes.

#include <stdio.h>

#define TRI 1
#define BACKTRI 2
#define PYRAMID 3
#define PARGRAM 4
#define QUIT 5

int menu(){
    void printChars(char c, int n);
    void printTriangle(char c, int n);
    void printBackTriangle(char c, int n);
    void printSidePyramid(char c, int n);
    void printParallelogram(char c, int height, int width);
}

int main() {
    char ch;
    int ans, n, height, width;

    ans = menu();

// Continue processing choices till the user quits.
while (ans != QUIT) {

// Ask for the character and size for the design.
printf("What character would you like for your design?\n");
scanf(" %c", &ch);

// Need only one dimension for the first three choices.
if (ans == PARGRAM) {
    printf("What size do you want your design to be?\n");
    scanf("%d", &n);
}

// Get both dimensions for the parallelogram.
else {
    printf("What height do you want your design to be?\n");
    scanf("%d", &height);
    printf("What width do you want your design to be?\n");
    scanf("%d", &width);
}

// Carry out the appropriate choice.
if (ans == TRI)
    printTriangle(ch, n);
if (ans == BACKTRI)
    printBackTriangle(ch, n);
if (ans == PYRAMID)
    printSidePyramid(ch, n);
if (ans == PARGRAM)
    printParallelogram(ch, height, width);

// Get the new choice.
ans = menu();

}

return 0;
}

// Pre-conditions: none
// Post-conditions: Prints out a menu for the user's choices and
   // prompts the user to select a choice. This is
   // repeated until a valid choice is entered.
   // This value is returned.
int menu() {
int choice=0;
```




```c
printf("Which choice would you like?\n");
printf("1. Print a normal right triangle, left justified.\n");
printf("2. Print a right triangle, backwards.\n");
printf("3. Print a pyramid.\n");
printf("4. Print a parallelogram.\n");
printf("5. Quit.\n");
```

```c
// Loop until a valid answer is entered.
while (1) {
    scanf(" %d", &choice);

    if (choice < TRI || choice > QUIT)
        printf("Sorry, that is not a valid choice, try again.\n");
    else
        break;
}

return choice;
}
```

```c
// Pre-conditions: c is a printable character and n >= 0.
// Post-conditions: c will be printed n times.
void printChars(char c, int n) {
    int i;

    for (i=0; i<n; i++)
        printf("%c", c);
}
```

```c
// Pre-conditions: c is a printable character and n >= 0.
// Post-conditions: A triangle design will be printed
// with the character c on n rows.
void printTriangle(char c, int n) {
    int i;

    for (i=1; i<=n; i++) {
        printChars(c, i);
        printf("\n");
    }
}
```

```c
// Pre-conditions: c is a printable character and n >= 0.
// Post-conditions: A backward triangle design will be
// printed with the character c on n rows.
void printBackwardTriangle(char c, int n) {
    int i;
    for (i=n; i>0; i--) {
        printChars(c, i);
        printf("\n");
    }
}
```

```c
// Pre-conditions: c is a printable character and n >= 0.
// Post-conditions: A backward triangle design will be
//                  printed with the character c on n rows.
void printSidePyramid(char c, int n) {
    printTriangle(c, n);
    printBackwardTriangle(c, n-1);
}
```

```c
// Pre-conditions: c is a printable character and n >= 0.
// Post-conditions: A parallelogram with the desired height
//                  and width is printed with the char c.
void printParallelogram(char c, int height, int width) {
    int i;
    for (i=0; i<height; i++) {
        printChars(' ', i);
        printChars(c, width);
        printf("\n");
    }
}
```

关于 main 的几点说明：

- 1) scanf 控制字符串中 ch 前的空格是必要的。它确保在读取下一个字符时跳过空白字符。
- 2) 由于平行四边形所需的信息与其他三种图形不同，main 中的 if 语句负责处理读取用户输入的两组不同指令。由于设计字符始终被读取，因此它仅位于 if 语句外出现一次。这里的关键思想是使用 if 语句仅区分各种情况中真正不同的工作。

## 图形程序跟踪

让我们最终跟踪一下这个程序，用户使用 '#' 字符打印一个大小为 5 的侧向金字塔。

main 启动后，当我们处于 menu 函数调用过程中，且用户刚刚输入菜单选择 3 时，内存图如下：

```
main             menu
ch [ ]           choice [3]
n [ ]
ans [ ]  height [ ]
     width [ ]
```

不久之后，menu 将 3 返回给 main，main 将此值存储在 ans 中。然后，用户输入 '#' 字符。接着，if 语句触发，用户被要求输入侧向金字塔的大小。输入 5 后，内存图如下：

```
main
ch [#] n [5]
ans [3] height [ ]
     width [ ]
```

接下来，main 将触发对 printSidePyramid 函数的调用。以下是将相应实际参数值复制到对应形式参数后的内存图：

```
main                      printSidePyramid
ch [#] n [5]              c [#]
ans [3] height [ ]        n [5]
     width [ ]
```

printSidePyramid 函数做的第一件事就是调用 printTriangle 函数。以下是将实际参数值复制到 printTriangle 的形式参数后的内存图：

```
main                      printSidePyramid
ch [#] n [5]              c [#]
ans [3] height [ ]        n [5]
     width [ ]
```

```
printTriangle
c [#]
n [5]
```

之后，在 printTriangle 中声明变量 i 并调用 printChars。以下是将 printChars 的实际参数值复制到对应形式参数，且 printChars 中的 i 被设置为 0 后的内存图：

```
main                    printSidePyramid
ch #    n 5             c #
ans 3   height          n 5
          width

printTriangle           printChars
c #    i 1             c #    i 0
n 5                     n 1
```

此时，printChars 在终止前将打印出一个 "#" 字符。然后 printTriangle 将打印出一个换行符并将 i 改为 2。当前屏幕输出为：

#

我们的内存图如下：

```
main                    printSidePyramid
ch #    n 5             c #
ans 3   height          n 5
          width

printTriangle
c #    i 2
n 5
```

这次，我们再次调用 printChars，内存图如下：

```
main                    printSidePyramid
ch #    n 5             c #
ans 3   height          n 5
          width

printTriangle           printChars
c #    i 2             c #    i 0
n 5                     n 2
```

当 printChars 此次运行完成时，它将打印出 2 个 '#' 字符。随后是一个换行符，因此现在的输出为：

```
#
##
###
```

从这一点开始，你应该能看到，每次调用 printChars 时，都会传入不同的信息，输出会累积到屏幕上。main、printSidePyramid、printTriangle 和 printChars 每个函数都有自己的变量，在任一时刻只有一个函数处于活动状态。当函数结束时，其内存会消失。

当 printTriangle 结束时，输出如下：

```
#
##
###
####
#####
######
```

在 printTriangle 结束之前，内存状态如下：

| main | printSidePyramid |
|---|---|
| ch # | c # |
| n 5 | n 5 |
| ans 3 | |
| height | |
| width | |

| printTriangle |
|---|
| c # | i 6 |
| n 5 | |

此时，for 循环停止执行，函数终止，将控制权返回给 printSidePyramid：

| main | printSidePyramid |
|---|---|
| ch # | c # |
| n 5 | n 5 |
| ans 3 | |
| height | |
| width | |

从此处，printBackwardTriangle 函数从 printSidePyramid 被调用，实际参数为 '#' 和 4（因为 n 是 5）：

```
main
ch #   n 5
ans 3  height
       width
printSidePyramid
c #
n 5
printTriangle
c #
n 4
```

仔细遵循 printBackwardTriangle 函数的步骤可知，它将调用 printChars 四次，分别打印四个 '#' 字符、三个、两个和一个，从而生成最终输出：

```
#
##
###
####
#####
######
#######
########
#########
##########
###########
############
#############
##############
###############
################
#################
##################
###################
####################
```

通常编写函数时，我们无需考虑如此详细的内部细节。但是，具备理解多函数程序中每一步发生情况的能力很重要。一旦你熟悉函数，就会学会将它们视为解决问题的黑盒。如果需要解决某个问题，你会制定一个规范，并在函数的范围内解决该一般性问题。然后，每当需要完成该任务时，只需用适当的实际参数调用该函数即可。

## 13.8 练习程序

这些问题的示例解答将于 2013 年初在以下网站提供：

http://www.cs.ucf.edu/~dmarino/ucf/transparency/cop3223/book/

以下每个问题都要求你编写一个函数。为了测试你的函数，你还必须编写一个调用该函数的 main 函数


你编写的。确保使用一组全面的测试用例来测试你编写的函数。

- 1) 编写一个函数，接收一个正整数，如果是质数则返回 1，否则返回 0。原型如下。注意，前几个质数是 2、3、5 和 7。因此，如果 n 为 1，你的函数应返回 0。

```c
int isPrime(int n);
```

- 2) 编写一个函数，将其输入参数（double 类型）从华氏温度转换为摄氏温度。原型如下：

```c
double convertToCelsius(double fahr);
```

- 3) 编写一个函数，将其输入参数（double 类型）从摄氏温度转换为华氏温度。

```c
double convertToFahrenheit(double fahr);
```

- 4) 编写一个函数，计算某个正整数 base 能整除另一个正整数 total 多少次。例如，整数 2 能整除 96 五次，因为 2^5 = 32 且 96 能被 32 整除，而 2^6 = 64 且 96 不能被 64 整除。使用如下函数原型：

```c
int numTimesFactor(int base, int total);
```

- 5) 编写一个函数，接收一个正整数 n 并返回 n!（n 的阶乘）。注意，n! = 1×2×3×4×...×n。你可以假设 n ≤ 12。使用如下函数原型：

```c
int factorial(int n);
```

- 6) 斐波那契数列定义如下：F(0)=0，F(1)=1，F(n)=F(n-1)+F(n-2)，适用于所有大于 1 的整数 n。因此，该数列的前几项为：0、1、1、2、3、5、8 等等。编写一个函数，接收一个非负整数 n 并返回第 n 个斐波那契数。你可以假设 n ≤ 46。使用如下函数原型：

```c
int fibonacci(int n);
```

- 7) 编写一个函数，接收一元二次方程的系数 a（不为 0）、b 和 c（均为 double 类型），并返回两个根中较小的那个（double 类型）作为结果。你可以假设该一元二次方程的根为实数。一元二次方程求根公式如下：
x = -b ± √(b² - 4ac) / 2a

- 8) 编写一个 void 函数，打印由指定字符组成的菱形图案。菱形由一个正奇整数 n 指定。该图案应有 n 行，其中中间行有 n 个星号。第一行和最后一行各有 1 个星号，菱形上半部分的每一行比前一行多 2 个星号，而下半部分的每一行比前一行少 2 个星号。以下是 n = 7 时应打印的菱形：

```
*
***
*****
*******
*****
***
*
```

```c
void printDiamond(char c, int n);
```

- 9) 编写一个函数，接收两个正整数：numProblems 和 maxNumber，并进行一个乘法游戏，包含 numProblems 个随机生成的乘法题目，每个乘法题目中的数字都在 1 到 maxNumber 之间（包含 1 和 maxNumber）。你的函数应返回用户答对的题目数量。编写该函数时，假设随机数生成器已经初始化种子，你可以直接使用 rand() 函数。原型如下：

```c
int multGame(int numProblems, int maxNumber);
```

- 10) 编写一个函数，接收六个整数参数：x1、y1、r1、x2、y2 和 r2，其中 (x1,y1) 是半径为 r1 的圆的圆心，(x2, y2) 是半径为 r2 的圆的圆心。你的程序应返回两个圆之间的交点数量。（提示：这个数量始终是 0、1 或 2。）函数原型如下：

```c
int numCross(int x1, int y1, int r1, int x2, int y2, int r2);
```

# 通过引用传递参数的函数

## 14.1 按引用传递的动机

### 交换变量

在许多计算机程序中，交换两个变量的值是一项非常常见的任务。例如，如果 x 等于 3 且 y 等于 7，人们可能希望交换这些值，使得操作后 x 等于 7 且 y 等于 3。在 if 语句章节的书桌示例中使用了交换操作。在那个示例中，由于我们尚未学习函数，我们在 main 函数内部执行了交换。由于这是一项非常常见的任务，我们可能会尝试编写一个函数来完成它：

```c
void swap(int a, int b) {
    int temp = a;
    a = b;
    b = temp;
}
```

现在，想象一个调用此 swap 的 main 函数：

```c
int main() {
    int x, y = 7;
    swap(x, y);
    printf("x = %d, y = %d\n", x, y);
    return 0;
}
```

我们可以跟踪这段代码。在进行 swap 调用时，情况如下所示：

| main | x | y | swap | a | b |
|---|---|---|---|---|---|
| | 3 | 7 | | 3 | 7 |

现在，当我们运行 swap 函数时，我们创建一个局部变量 temp 并将其设置为 3：

| main | x | y | swap | a | b | temp |
|---|---|---|---|---|---|---|
| | 3 | 7 | | 3 | 7 | 3 |

然后，a 将被设置为 7，接着 b 将被设置为 3，这是由 swap 函数的最后两行完成的：

| main | x | y | swap | a | b | temp |
|---|---|---|---|---|---|---|
| | 3 | 7 | | 7 | 3 | 3 |

发生了交换，但不是 main 中的 x 和 y 之间的交换，而是 swap 函数中 a 和 b 的交换，它们是独立的变量。当 swap 结束时，main 的状态与开始时相同：

```
main
x [3]   y [7]
```

很明显，这里的问题是，当将整数参数传递给函数时，该函数无法更改调用函数中变量的值。

为了按我们想要的方式执行交换，我们需要 swap 函数有能力更改 main 中标记为 x 和 y 的框里的值。

### 指针简介

C 允许一个函数通过指针访问另一个函数中的变量。指针是一种存储内存地址的变量类型。

计算机的内存可以被可视化为一个非常长的带编号的字节数组。内存中的每个字节都用其地址编号。也许一个简单的类比是，内存中的每个字节都是一条非常长街道上的一栋房子。这些房子按顺序编号。如果你想检索房子中的值，一种方法是使用正确的街道地址。这就是指针——一个指引你去某些信息存储位置的街道地址。

然而，这通常不是你访问或操作信息的方式。相反，你通过声明来创建变量。在内部，当你声明一个变量时，计算机所做的是找到一栋“房子”来存储该变量。一旦找到房子，它就会保存一个所有已声明变量及其所在房子的列表。在程序中任何时候你引用一个变量，它都会自动访问主列表中给定地址匹配的房子的内容。在某种意义上，你是通过住在那里的人来引用房子。（计算机负责查找那个人住在哪里。）

指针允许你做的是访问一个变量，而无需使用其名称。相反，指针只是存储一个内存位置，并通过该指针，你被允许更改该位置存储的变量的值。

首先，让我们了解如何声明指针的基本语法：

```c
int *p;
```

这字面意思是创建一个变量 p。变量 p 的类型是“指向整数的指针”，而不仅仅是“指针”。p 不能存储值，但可以存储内存地址。虽然略有不准确，但建模此变量声明的一个好方法是给 p 一个箭头，该箭头能够指向存储整数的框，而不是框本身：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_379_0.png)

在此声明之后，p 没有指向任何特定位置，因为它未初始化。

现在，假设我们有以下附加声明：

```c
int a = 7;
```

现在我们的图示如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_379_1.png)

与指针一起使用的一个有用语句是为它们指定一个指向的位置。但是，这个语句：

```c
p = a;
```

是非法的。左侧的类型是 int*，而右侧表达式的类型是 int，但在赋值语句中，左侧变量和右侧表达式的类型必须匹配。

与其检索变量 a 的值，我们实际上想要做的是获取 a 的内存地址。每当我们从键盘读取一个值到变量中时，我们实际上一直在访问变量的内存地址。'&' 字符字面意思是“地址”。因此，当此字符位于变量之前时，生成的表达式等于存储该变量的内存地址。这表明所需的语句是

```c
p = &a;
```

此语句使我们的图示如下所示：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_379_2.png)

一旦指针被设置为指向一个变量，该指针就可以用来引用该变量并更改其值。这可以通过“解引用”运算符 * 来完成。特别是，“解引用”意味着查找指针引用的值。从实际角度来看，对于上面的图示，变量 "a" 和 "*p" 是相同的。两者都引用变量 a。

请注意，* 被用于两种不同的方式。当我们声明指针时，我们使用 * 来表示一个变量是指针。但现在，我们看到 * 也允许我们解引用指针。以下是我们可以做的一个示例：

```c
*p = 3;
```




这表示找到 p 指向的变量并将其改为 3。如前所述，这行代码等价于代码 a = 3；对应的图片如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_380_0.png)

由于这个变量是 a，如果我们打印出 a 的值，你会看到：

```
printf("a = %d\n", a)
```

输出将是 a = 3。因此，我们能够在不直接使用标识符 a 的情况下改变 a 的值。这是因为 p 指向存储 a 的位置。这些基本上就是我们使用按引用传递变量所需的全部机制。

## 更准确的图片

显然，在计算机内存中并没有绘制任何箭头。相反，每个变量（甚至指针）内部都存储着数字。因此，代码段的更准确图片如下：

```
int* p;    // line 1
int a = 7; // line 2
p = &a;    // line 3
*p = 3;    // line 4
```

使用一个框表示 p，而不是箭头。现在第 1 行的图片如下所示：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_380_1.png)

请注意，放在 p 中的数字完全是任意的，因为 p 当前未初始化。（注：这是代码段执行过程中指针 p 中存储的实际值。）

执行第 2 行后，我们的图片如下所示。这次，a 的框也标记了其内存地址：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_380_2.png)

当我们求值 &a 时，得到 2293616。因此，第 3 行有以下效果：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_380_3.png)

最后，当我们使用表达式 *p 时，它指的是 p 指向的内存地址的内容。第 4 行只是将这些内容更改为 3：

p [2293616] a [3] 2293616

## 14.2 使用按引用传递的参数

### 允许函数修改另一个函数中的变量

如前一节所述，按引用传递的参数使我们能够从一个函数更改另一个函数中变量的值。因此，为了正确重写我们的 swap 函数，我们希望该函数有两个指针作为参数。这两个指针将指向 main（或任何其他函数）中需要交换的变量。通过解引用这些指针，我们将能够更改所需变量的值。

我们的函数原型将更改为以下内容：

```
void swap(int* ptrA, int* ptrB);
```

因此，ptrA 和 ptrB 不会有存储值的自己的框，而是将指向其他框并交换这些框中的值。

### 修正后的 Swap 函数

以下是修正后的 swap 函数：

```
void swap(int* ptrA, int* ptrB) {
    int temp = *ptrA;
    *ptrA = *ptrB;
    *ptrB = temp;
}
```

虽然这不是必需的，请注意两个形式参数的名称都以前缀 "ptr" 开头。这是为了指示这些变量是指针，以便其他人阅读代码时可以轻松判断它们不是常规整数。

还要注意，swap 函数中的局部变量是一个常规整数。我们需要第三个位置来存储整数值，而不是内存地址。我们想要存储在 temp 中的值是 ptrA 指向的变量的值。在第三行，我们将此值赋回 ptrB 指向的变量。

由于函数已更改，我们对函数的调用也必须更改。既然 swap 函数接收两个内存地址，我们必须将有效的内存地址传递给函数。我们不再可以传递任何求值为整数的任意表达式。

请考虑以下调整为调用此修正版本的 swap 的 main 函数：

```
int main() {
    int x = 3, y = 7;
    swap(&x, &y);
    printf("x = %d, y = %d\n", x, y);
    return 0;
}
```

x 和 y 不是内存地址，但 &x 和 &y 分别表示存储 x 和 y 的内存地址。

### Swap 函数的跟踪

现在，让我们跟踪此调整后代码的图片。

实际参数值复制到 swap 的形式参数后立即的图片如下所示：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_382_0.png)

当我们将 main 中 &x 的值复制到 swap 中的 ptrA 时，这会使 swap 中的 ptrA 指向 main 中的变量 x。同样，swap 中的 ptrB 将指向 main 中的变量 y。

现在，我们准备开始运行 swap 函数。第一步是为变量 temp 设置空间。然后我们将把它赋值为 *ptrA 的值。这表示 ptrA 指向的变量的值，即 3：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_382_1.png)

接下来求值的行是

```
*ptrA = *ptrB;
```

此时 *ptrB 的值为 7，因为这是 ptrB 指向的变量的值。ptrA 指向的变量被赋予此值：

main       swap
x [7] ------> ptrA temp [3]
y [7] -------> ptrB

函数的第三行将 *ptrB 赋为 3，即 temp 中存储的值：

main       swap
x [7] ------> ptrA temp [3]
y [3] -------> ptrB

此行之后，swap 函数完成并其内存消失，留给我们如下内容：

main
x [7]
y [3]

### 银行账户示例

想象一下，main 中的一个变量存储了银行账户的余额，我们想要编写一个函数来更新账户余额，以反映年底赚取的利息金额。我们可能会设计函数以获取两个信息：

- 1) 指向存储余额的变量的指针，以便函数可以修改它。
- 2) 表示银行账户利率的值，以百分比表示。

我们的函数的工作是适当修改余额。如果 balance 和 rate 是分别存储余额和利率的变量，那么我们用来调整余额的单条语句将是

```
balance = balance*(1 + rate/100.0);
```

但是，由于我们的函数将接收一个指针，它将如下所示：

```
void accrue_interest(double* ptrBal, double rate) {
 *ptrBal = *ptrBal*(1 + rate/100.0);
}
```

让我们看看使用此函数的简短程序：

```
#include <stdio.h>

void accrue_interest(double* ptrBal, double rate);

int main() {
    double money, perc;
    int years, i;
    printf("How much money do you want to invest?\n");
    scanf("%lf", &money);
    printf("What is the interest rate it accrues, as a percent?\n");
    scanf("%lf", &perc);
    printf("How many years do you want to invest?\n");
    scanf("%d", &years);

    for (i=1; i<= years; i++) {
        accrue_interest(&money, perc);
        printf("After %d years, you will have $%.2f.\n", i, money);
    }

    return 0;
}
```

```
void accrue_interest(double* ptrBal, double rate) {
    *ptrBal = *ptrBal*(1 + rate/100.0);
}
```

在此示例中，我们从用户那里获取有关其投资的信息。为了模拟投资资金，我们只需在每年年底调用 accrue_interest 函数，然后在此时打印结果。每次函数运行时，指针 ptrBal 都指向 main 中的变量 money，因为我们将此变量的地址传递给函数 accrue_interest。

从图片来看，当函数第一次被调用时，（如果用户输入 1000 作为金额，10 作为账户的百分比），我们有：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_384_0.png)

以这种方式，当我们执行行

```
*ptrBal = *ptrBal*(1 + rate/100.0);
```

我们实际上是在更改 main 中变量 money 的值。当用户分别输入 1000、10 和 8 时，程序运行的输出如下：

第 1 年后，你有 $1100.00。
第 2 年后，你有 $1210.00。
第 3 年后，你有 $1331.00。
第 4 年后，你有 $1464.10。
第 5 年后，你有 $1610.51。
第 6 年后，你有 $1771.56。
第 7 年后，你有 $1948.72。
第 8 年后，你有 $2143.59。

请注意，此银行账户的利率纯属虚构。典型的银行账户利率大约是示例中所示的十分之一！

## 14.3 更详细的银行示例

### 银行账户操作

标准银行账户允许取款和存款，此外还可以赚取利息。在以下示例中，编写了函数来执行取款和存款。用户只需输入初始银行余额和利率以启动程序。

### 程序

```
// Arup Guha
// 11/6/2005
// Example from Fall 2005 COP 3223 Lecture: Bank Account Program
// Illustrates pass-by-reference parameters.
// Edited for C Book on 4/10/2010

#include <stdio.h>

#define DEPOSIT 1
#define WITHDRAW 2
#define GETBAL 3
#define INTEREST 4
#define QUIT 5

void deposit(double* ptrBal);
void withdrawal(double* ptrBal);
void accrue_interest(double* ptrBal, double rate);
void menu();

int main() {
    double balance, perc;
    int ans;





// Get the starting account information.
printf("Enter your starting balance.\n");
scanf("%lf", &balance);
printf("What is the interest rate it accrues, as a percent?\n");
scanf("%lf", &perc);

// Read in the user's choice.
printf("\n");
menu();
scanf("%d", &ans);

// Continue until the user wants to quit.
while (ans != QUIT) {
    // Execute the appropriate choice.
    if (ans == DEPOSIT)
        deposit(&balance);
    else if (ans == WITHDRAW)
        withdraw(&balance);
    else if (ans == GETBAL)
        printf("Your current balance is $%.2f.\n", balance);
    else if (ans == INTEREST)
        accrue_interest(&balance, perc);
    // Print out a message for invalid selections.
    else if (ans != QUIT)
        printf("Invalid menu choice, please try again.\n");

    // Read in the user's next choice.
    printf("\n");
    menu();
    scanf("%d", &ans);
}
return 0;

// Pre-condition: ptrBal is pointing to a variable storing an amount
// of money rate is a percentage representing the rate
// of return for the account for a single year.
// Post-condition: the variable ptrBal points to will be changed to
// reflect the accruing interest for one year,
// according to rate.
void accrue_interest(double *ptrBal, double rate) {
    *ptrBal = *ptrBal*(1 + rate/100.0);
}

// Pre-condition: acct_bal is the current bank balance.
// Post-condition: The bank balance will be adjusted according to whatever the user enters as their deposit.
// No negative balances are processed.
void deposit (double *ptrBal) {
    // Get the deposit amount.
    double dep;
    printf("Enter the amount of your deposit.\n");
    scanf("%lf", &dep);

    // Only process the deposit if it's positive.
    if (dep > 0)
        *ptrBal += dep;

    // Error message for an invalid deposit.
    else
        printf("That deposit can not be executed.\n");
}

// Pre-condition: acct_bal is the current bank balance.
// Post-condition: The bank balance will be adjusted according
//    to whatever the user enters as their deposit.
// No negative withdrawals are allowed. Also, no
//    withdrawal greater than the current balance is
//    allowed either.
void withdraw(double *ptrBal) {
    // Get the withdrawal amount.
    double with;
    printf("Enter the amount of your withdrawal.\n");
    scanf("%lf", &with);

    // Only process the withdrawal if it's positive and less than
    // or equal to the account balance.
    if (with > 0 && with <= *ptrBal)
        *ptrBal -= with;

    // Error message for an invalid withdrawal.
    else
        printf("That withdrawal can not be executed.\n");
}

// Pre-conditions: none
// Post-conditions: Prints out a menu of choices for the user.
void menu() {
    printf("Please enter your next menu selection.\n");
    printf("1.Deposit money to your account.\n");
    printf("2.Withdraw money from your account.\n");
    printf("3.Print your current balance.\n");
    printf("4.Accrue interest for the year.\n");
    printf("5.Quit this program.\n");
}

在本示例中，进行了一些非常基本的错误检查。特别是，用户不得提取超过其账户余额的金额，也不能存入负数金额。这些任务在各自的函数中处理。

与 accrue_interest 函数一样，withdraw 和 deposit 都接受指向存储账户当前金额的变量的指针。

## 银行账户示例追踪

在程序开始时，我们从 1000 美元和 10% 的利率开始。

接着选择一个取款操作。在取款函数开始时，我们的内存图如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_388_0.png)

函数开始后，假设我们输入 200 作为要取出的金额。此时的内存图如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_388_1.png)

检查 if 语句后，我们发现 200 美元是一个有效的取款金额，因此执行以下代码行：

```
*ptrBal -= with;
```

执行此行后，我们得到以下内存图：

```
main                      withdraw
balance 800 --------------> ptrBal
perc 10                   with 200
ans 2
```

函数完成后，只有 main 的内存持久存在，反映了 balance 的变化。

现在，让我们选择选项 4：

```
main                      accrue_interest
balance 800 --------------> ptrBal
perc 10                   rate 10
ans 4
```

当我们执行以下代码行时：

```
*ptrBal = *ptrBal*(1 + rate/100.0);
```

计算出的值为 880（因为 800 × 1.1 = 880），然后将其存储到 ptrBal 指向的变量中：

```
main                      accrue_interest
balance 880 --------------> ptrBal
perc 10                   rate 10
ans 4
```

以这种方式，程序可以无限期地继续运行，对变量 balance 进行相应的更新。

## 14.4 使用按引用传递追踪代码

### 追踪问题的重要性

在调试和编写代码时，理解计算机处理按值传递和按引用传递参数的过程至关重要。以下示例说明了可能出现的许多情况的细节。

请记住，以下代码并非旨在解决问题。事实上，它被故意编写得令人困惑。但是，如果有人能追踪这个示例，她应该能够理解任何函数调用情况下正在发生的事情，至少就其运行机制而言。

### 程序

```
#include <stdio.h>

int f1(int *a, int b);
int f2(int a, int *b);

int main() {
    int a = 5, b = 2, c = 7, d = 9;    // line 8

    c = f1(&d, a);                     // line 10
    printf("a=%d,b=%d,c=%d,d=%d\n",a,b,c,d); // line 11
    a = f2(c = d, &a);                 // line 12
    printf("a=%d,b=%d,c=%d,d=%d\n",a,b,c,d); // line 13
    b = f1(&c, b);                     // line 14
    printf("a=%d,b=%d,c=%d,d=%d\n",a,b,c,d); // line 15
    d = f2(b, &a);                     // line 16
    printf("a=%d,b=%d,c=%d,d=%d\n",a,b,c,d); // line 17
    return 0;
}

int f1(int *a, int b) {                // line 21
    *a = b - 8;                        // line 22
    b = b + 2 - (*a);                  // line 23
    printf("a=%d,b=%d\n",*a,b);        // line 24
    return b - *a;                     // line 25
}

int f2(int a, int *b) {                // line 28
    a = *b + a;                        // line 29
    *b = 37 - *b;                      // line 30
    printf("a=%d,b=%d\n",a,*b);        // line 31
    return a;                          // line 32
}
```

### 追踪过程

执行第 8 行后，内存图如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_391_0.png)

当我们进行第 10 行的函数调用时，以下是 main 中的实际参数值（d 在 main 中的内存地址和 5）被复制到 f1 的形式参数后的内存图：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_391_1.png)

现在，我们在 f1 中运行第 22 行。该行计算 b - 8，结果为 -3，并将其存储到 *a 中，*a 是存储 main 中变量 d 的位置，因为 f1 中的指针 a 指向 main 中变量 d 所在的内存地址。因此，执行第 22 行后，我们的内存图如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_391_2.png)

第 23 行计算 2*b - (*a)，代入 b=5 和 *a=-3，得到 13，然后将其存储到 b 中：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_391_3.png)

此时将打印出以下内容：

a=-3,b=13

返回到 main 的值是 13 - (-3) = 16。在返回此值时，函数的内存会被释放。当 16 到达 main 时，main 使用第 10 行的赋值语句将 16 存储到 main 中的变量 c：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_391_4.png)

因此，程序输出的第二行是：

a=5,b=2,c=16,d=-3





当我们在第12行对f2进行函数调用时，在将实际参数（19和main中变量a的地址）复制到对应的形式参数后，我们的图示如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_392_0.png)

现在，我们运行第29行，它将变量a更改为5+19 = 24，因为f2中b所指向的变量的值是5。当我们运行第30行时，它将f2中b所指向的变量更改为37 - 5 = 32。因此，在运行完这两行代码后，我们的图示如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_392_1.png)

因此，程序产生的第三行输出是：

```
a=24, b=32
```

返回到main的值是24，该值通过第12行的赋值语句存储在main中的变量a中：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_392_2.png)

因此，程序产生的第四行输出是：

```
a=24, b=2, c=16, d=-3
```

在第14行，在将main中的实际参数值复制到f1的形式参数后，我们得到如下结果：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_392_3.png)

第22行将指针a所指向的变量的值更改为0：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_392_4.png)

第23行将f1中的b更改为16，因为2*8 - 0 = 16：

```
main                    f1
---------------------------
a  24  b  2  c  0  d -3   a  b  16
      ↖________________↗
```

然后函数打印：

a=0, b=16

然后值16被返回到main，并存储在main中的变量b中：

```
main
---------------------------
a  24  b  16  c  0  d -3
```

main打印：

a=24, b=16, c=0, d=-3

当我们开始第16行上的最后一个函数调用时，在将实际参数值16和变量a的地址复制到f2中的形式参数后，我们有：

```
main                    f2
---------------------------
a  24  b  16  c  0  d -3   a  16  b
      ↖________________↗
```

第29行将f2中的变量a更改为40，因为24+16 = 40。第30行将a所指向的变量更改为37 - 24 = 13。此时我们有：

```
main                    f2
---------------------------
a  13  b  16  c  0  d -3   a  40  b
  ↖________________↗
```

因此，该程序打印的第七行是：

a=40, b=13

第32行将值40返回到main，并存储在main中的变量d中：

```
main
---------------------------
a  13  b  16  c  0  d  40
```

最终输出行是：

```
a=13,b=16,c=0,d=40
```

总结一下，该程序的完整输出是：

```
a=-3,b=13
a=5,b=2,c=16,d=-3
a=24,b=32
a=24,b=2,c=16,d=-3
a=0,b=16
a=24,b=16,c=0,d=-3
a=40,b=13
a=13,b=16,c=0,d=40
```

## 14.5 将一维数组作为参数传递

### 数组本质上是指针

当数组在内存中声明时，与其关联的变量本质上是一个指针。事实上，如果你尝试在不使用索引的情况下打印数组，打印出的值将是数组起始位置的内存地址。就函数和参数而言，这意味着数组始终是按引用传递的，因为数组名就是对内存位置的引用。

### 数组参数的两种有效语法

由于数组本质上是指针，我们可以使用与按引用传递单个变量时完全相同的语法来指示数组正在作为参数传递给函数。例如，下面显示的函数原型可能是用于接受整数数组和整数的函数：

```
void print(int* array, int length);
```

显然，由于相同的语法可能表示数组或按引用传递的单个整数，此函数原型可能存在歧义。在这个特定示例中，有两个线索表明第一个参数指的是数组而不是按引用传递的单个整数：参数名是array，第二个参数名似乎表示数组的长度，而该长度并不包含在第一个参数中。

为了帮助消除这种歧义，C提供了一种替代语法来指示数组正在作为参数传递：

```
void print(int array[], int length);
```

如果你打算让函数接受数组作为参数，可以使用任一语法，没有任何可辨别的区别。但是，如果你按引用传递单个整数变量，必须使用带星号的语法。还要注意，在第一种语法中，星号可以紧挨着类型、紧挨着变量名，或者与两者分开。在第二种语法中，方括号必须紧跟在变量名之后，变量名与方括号之间可以有空格也可以没有。虽然这样可行，但不建议将指向普通整数的指针作为第二种原型函数的参数传递。在本节中，将专门使用第二种风格，但读者应尝试第一种风格以观察其效果。

### 打印数组示例

让我们完成之前引用的print函数，填充函数代码，然后跟踪其使用示例。

```
// Pre-condition: length specifies the length of array.
// Post-condition: Each value in array will be printed, in
// the order in which they are stored, separated
// by spaces, followed by a newline character.
void print(int array[], int length) {
    int i;
    for (i=0; i<length; i++)
        printf("%d ", array[i]);
    printf("\n");
}
```

考虑调用此print函数的以下main函数：

```
#include <stdio.h>

int main() {
    int vals[5] = {10, 4, 3, 8, 7};
    print(vals, 5);
    return 0;
}
```

main的第一行之后，我们的图示如下：

| | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| vals | 10 | 4 | 3 | 8 | 7 |

当函数调用开始时，图示如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_396_0.png)

关键在于，print函数的局部内存中没有数组的副本。相反，print中的变量array指向main中数组vals起始位置的内存地址。当对该变量进行索引时，它将准确访问vals数组中的相应元素。因此，print函数运行时将打印出以下内容：

10 4 3 8 7

其次，请注意，数组vals起始位置的内存地址不存储数组的长度。因此，为了让print函数知道何时停止，它必须通过第二个参数单独接收数组的长度。正因如此，几乎所有接受一维数组的函数也会接受该数组的长度。

### 排序数组示例

计算机科学中的一个经典问题是将数字数组按从小到大的顺序排序。尽管已有整本书专门讲解排序问题，但本节的目标要谦逊得多。排序问题的求解和测试非常适合研究接受数组作为参数的函数。我们将介绍一种相对简单且低效的排序方法，以突出传递数组作为参数的机制。

首先，让我们研究一种可以对数字数组进行排序的简单算法。

我们已经学习过查找数组中最大数的算法。仔细思考后，我们可以简单地多次重用该算法的步骤。具体来说，我们可以找到数组中的最大项，并将其交换到数组末尾。完成后，我们可以找到数组中下一个最大值，并将其交换到数组倒数第二个位置。继续此过程将得到一个有序数组。以下是未排序数组经历这些步骤的示例：

| | array[0] | array[1] | array[2] | array[3] | array[4] | array[5] |
|---|---|---|---|---|---|---|
| Original | 8 | 2 | 4 | 9 | 5 | 3 |
| After 1st iteration | 8 | 2 | 4 | 3 | 5 | 9 |
| After 2nd iteration | 5 | 2 | 4 | 3 | 8 | 9 |
| After 3rd iteration | 3 | 2 | 4 | 5 | 8 | 9 |
| After 4th iteration | 3 | 2 | 4 | 5 | 8 | 9 |
| After 5th iteration | 2 | 3 | 4 | 5 | 8 | 9 |

图表的第一行显示原始未排序数组。每个后续行都显示找到下一个最大值并将其交换到正确位置的结果。每个刚刚交换的项目都以粗体和下划线突出显示。在第一次迭代中，9是最大值，因此它与array[5]的内容交换。第二次迭代时，8是最大值，并与array[4]的内容交换。在第4次迭代中发生一件奇怪的事情：正确的最大值4已经在正确的位置array[2]上。在这种情况下，由于算法始终执行相同的步骤，该项目与其自身交换，可以说如此。请注意，这保持了算法的正确性。

创建一个识别未排序部分中存储最大值的索引的函数是很自然的。为了创建此函数，我们需要访问数组，以及访问我们正在搜索的数组长度。我们的返回值应该只是指定部分中存储最大值的索引。我们的函数原型如下所示：

```
int findMaxIndex(int array[], int length);
```

该函数的工作是返回数组中在列表array[0]、array[1]、...、array[length-1]中最大的项目的索引。

编写此函数后，我们的排序函数将只需使用适当参数反复调用此函数。让我们先设计findMaxIndex函数：

在设计此函数时，我们必须始终存储“迄今看到的最佳索引”。如果看到更好的索引，我们将改为存储该索引。在函数开始时，我们将简单地假设迄今看到的最佳值在索引0处。考虑到这一点，让我们来看看该函数：



```
int findMaxIndex(int array[], int length) {
    int bestIndex = 0, i;

    // Update the best index, as necessary.
    for (i=1; i<length; i++)
        if (array[i] > array[bestIndex])
            bestIndex = i;

    return bestIndex;
}
```

请注意，通过仔细思考排序问题，我们能够将一个相对简单的关键任务隔离到一个函数中。既然有了这个可用的函数，我们就可以相当容易地设计我们的排序函数。

当我们开始排序时，必须将数组及其实际长度作为参数运行 findMaxIndex。一旦这样做，我们就知道必须将数组最后一个索引处的内容与存储最大值的索引进行交换。下次运行该函数时，我们将传递给 findMaxIndex 函数的长度减一，这个新长度也将表示数组中需要交换的位置。

我们在本章前面概述了如下的 swap 函数：

```
void swap(int* ptra, int* ptrb) {
    int temp = *ptra;
    *ptra = *ptrb;
    *ptrb = temp;
}
```

有了这个分析和 swap 函数，我们可以设计如下的 sort 函数：

```
void sort(int array[], int length) {
    int i;
    for (i=length; i>1; i--) {
        int exchange = findMaxIndex(array, i);
        swap(&array[exchange], &array[i-1]);
    }
}
```

在将算法转换为代码时，请注意以下细节：

- 1) for 循环从 i = length 开始，因为 findMaxIndex 函数接收的是数组的长度，而不是最后一个元素的索引。
- 2) 传递给 swap 函数的第二个参数是 &array[i-1] 而不是 &array[i]，因为由于我们对变量 i 的赋值方式，i-1 是数组中适当的最后一个索引。
- 3) 最后一次循环迭代发生在 i = 2 时。一旦我们将正确的项放入 array[1]，默认情况下，array[0] 必须存储整个列表的最小值。

从这个分析中需要记住的关键点是，在处理数组和索引时，程序员必须仔细关注细节，并在整段代码中保持一致的索引方式。这段代码很容易在开头就写成 i = length -1，但随后其余代码必须与这个初始设置保持一致。

即使写完这段代码，我们也不知道它是否有效。为了开始验证其正确性，我们必须编写一个调用我们的 sort 函数的 main 函数。使用我们之前编写的 print 函数，我们可以按如下方式运行一个简单的测试：

```
#include <stdio.h>

int main() {
    int a[] = {6, 2, 4, 5, 1, 9, 3};
    print(a, 7);
    sort(a, 7);
    print(a, 7);
    return 0;
}
```

运行这个 main 时（假设文件中也包含其余所需的函数），我们得到以下输出：

```
6 2 4 5 1 9 3
1 2 3 4 5 6 9
```

## 测试排序函数

这表明对于特定的输入数组，我们的 sort 函数工作正确。然而，这并不能很好地证明该函数在一般情况下有效。如果我们想要更多正确性的证据，就必须进行更多测试。但如你所想象，手动编写足够多的单独测试用例可能会变得乏味。手动提出“边界”情况进行测试很重要，但尽可能的话，这应该辅以随机生成的用例。对于排序问题，应该测试只有一个值的数组、两个值且两种顺序的数组，以及三个值且所有六种可能顺序的数组。此外，两个很好的边界情况是按升序和降序排列的较大数组。所有这些测试都可以通过编辑之前显示的 main 并目视检查输出的方式合理地运行。但是，例如测试大小为 1000 的数组时，这种方法就不够了。因此，我们需要一个单独的策略来运行这些较大的测试。

手动生成大小为 1000 的数组会非常乏味。相反，让我们编写一个函数来完成这项工作。我们的函数应该接收要填充的数组、数组的长度以及数组中要存储的最大值。我们假设数组将存储从 1 到指定最大值的整数。我们还假设随机数生成器已经被设置种子。

以下是该函数：

```
void fillRandomArray(int array[], int length, int max) {
    int i;
    for (i=0; i<length; i++)
        array[i] = rand()%max + 1;
}
```

我们可以按如下方式编辑 main 来测试这个函数：

```
#include <stdio.h>
#define SIZE 10
#define MAXVAL 100
int main() {
    srand(time(0));
    int a[SIZE];
    fillRandomArray(a, SIZE, MAXVAL);
    print(a, SIZE);
    sort(a, SIZE);
    print(a, SIZE);
    return 0;
}
```

程序运行一次后，产生了以下输出：

```
42 68 35 1 70 25 79 59 63 65
1 25 35 42 59 63 65 68 70 79
```

这个测试当然比我们自己输入一个要好，但为了使随机测试用例有用，我们必须运行许多这样的测试。然而，手动目视检查成百上千个数组会太耗时。如果可能，最好能编写一个函数来验证我们的数组是否已排序。虽然这种函数无法在所有程序中用于检查正确性，但尽可能这样做是好的。因此，我们将添加一个函数，它接收一个数组及其长度，如果数组已排序则返回 1（true），否则返回 0（false）。

只要每对连续的数字都按顺序排列，数组就是已排序的。因此，如果存在一对连续的数字顺序错误，数组就不是已排序的。我们的函数将遍历每对连续的值。如果它们顺序错误，将立即返回 0。如果我们检查完所有值且没有返回 0，我们将返回 1 以表示数组已排序。以下是该函数：

```
int isSorted(int array[], int length) {
    int i;
    for (i=0; i<length-1; i++)
        if (array[i] > array[i+1])
            return 0;
    return 1;
}
```

有了这个函数，我们可以按如下方式重写 main：

```
#include <stdio.h>
#define SIZE 1000
#define MAXVAL 10000

int main() {
    srand(time(0));
    int a[SIZE];
    fillRandomArray(a, SIZE, MAXVAL);
    sort(a, SIZE);

    if (isSorted(a, SIZE))
        printf("The sort worked properly.\n");
    else
        printf("There was a problem with the sort.\n");

    return 0;
}
```

当我们运行 main 时，如果得到第一行作为输出，我们就可以验证大小为 1000 的数组已正确排序，而无需查看所有 1000 个值。

最后，我们拥有编写更彻底测试所需的所有工具。与其只排序一个数组，不如排序相当多的数组。我们可以编辑 main，以基本上运行之前 main 中的测试 1000 次。与其打印每次排序是否成功，不如统计成功的次数并打印出一个最终结果。以下是实现此目的的 main 函数：

```
#include <stdio.h>
#define SIZE 1000
#define MAXVAL 10000
#define NUMTRIALS 1000
int main() {
    int i, correct = 0;
    srand(time(0));
    // Run each trial.
    for (i=0; i<NUMTRIALS; i++) {
        // Fill, sort and check.
        int a[SIZE];
        fillRandomArray(a, SIZE, MAXVAL);
        sort(a, SIZE);
        if (isSorted(a, SIZE))
            correct++;
    }
    printf("%d out of %d trials worked.\n", correct, NUMTRIALS);
    return 0;
}
```

由于这段代码执行了许多操作（接近五亿次），运行需要几秒钟。但是，经过这个测试，加上我们提到的几个特殊测试，我们可以相当有信心 sort 函数工作正常。

## 排序程序的详细跟踪

在本节中，我们将展示完整的排序代码并进行详细的跟踪，以便准确展示计算机内存中发生的情况。在跟踪过程中，请仔细注意每个函数中每个变量的名称以及按引用传递的使用。为了使这个示例更易于处理，程序的常量将被设置为较小的值，并且将在开始时使用 print 函数。

```
// Arup Guha
// 9/9/2012
// Sorting Program to Illustrate Arrays as Function Parameters
#include <stdio.h>
```



从程序开头开始运行。执行第一行代码后，我们的初始图像如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_405_0.png)

现在，我们有一个对 fillRandomArray 的函数调用。函数实例化后立即，我们有以下图像：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_405_1.png)

接下来，我们在 fillRandomArray 中声明变量 i，并用它依次对数组进行索引。在此过程结束时，就在函数结束之前，我们的图像如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_405_2.png)

由于 array 只是指向 vals 的指针，当函数结束时，我们的内存如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_405_3.png)

我们已经查看过 print 函数的跟踪，所以让我们继续查看 sort 函数开始附近的内存状态，就在变量 i 声明之后：

```
main
vals
0 1 2 3 4
23 54 56 3 60

sort
length 5 i [ ]
array
```

接下来，我们将 i 设置为 5，然后调用 findMaxIndex 函数。以下是 findMaxIndex 函数中 i 被赋值为 1 后的图像：

```
main
vals
0 1 2 3 4
23 54 56 3 60

sort
length 5 i 5
array

findMaxIndex
array i 1
length 5
bestIndex 0
```

当循环开始运行时，我们发现 array[1] 大于 array[0]，导致以下变化：

```
main
vals
0 1 2 3 4
23 54 56 3 60

sort
length 5 i 5
array

findMaxIndex
array i 1
length 5
bestIndex 1
```

在循环结束之前，bestIndex 会变为 2 然后变为 4。最后，值 4 将从 findMaxIndex 函数返回到 sort 函数：

```
main _______________
0   1   2   3   4
vals| 23| 54| 56| 3 | 60|

sort _______________
length| 5 | i | 5 |
array
exchange| 4 |
```

接下来，我们将调用 swap 函数，传入 array[length-1] 的地址和 array[exchange] 的地址，它们碰巧是相同的：

```
main _______________
0   1   2   3   4
vals| 23| 54| 56| 3 | 60|

sort _______________
length| 5 | i | 5 |
array
exchange| 4 |

swap _______________
ptrA
ptrB
```

在这种情况下，60 与自身交换，数组保持不变。在 sort 的下一次循环迭代中，i 被设置为 4，并再次调用 findMaxIndex 函数。就在函数结束之前，内存状态如下：

```
main _______________
0   1   2   3   4
vals| 23| 54| 56| 3 | 60|

sort _______________
length| 5 | i | 5 |
array

findMaxIndex _______________
array
i | 4 |
length| 4 |
bestIndex| 2 |
```

从这个状态，2 被返回到 sort 函数：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_408_0.png)

从此处，我们使用 array[exchange] 和 array[length-1] 的内存地址调用 swap 函数。以下是 temp 被赋值后的图像：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_408_1.png)

在 swap 函数的第二行之后，我们有：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_408_2.png)

最后，在 swap 函数的第三行之后，我们有：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_409_0.png)

此后，swap 函数结束，sort 函数继续，i 设置为 3。以同样的方式，sort 和 swap 函数将对 main 中的数组 vals 进行必要的更改，直到 sort 函数结束，内存如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_409_1.png)

此时，我们调用 isSorted 函数：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_409_2.png)

当此函数开始运行时，我们比较 3 和 23，然后是 23 和 54，然后是 54 和 56，最后是 56 和 60。经过这四次比较后，i 变为 4，for 循环终止并返回，因为比较的所有四对数字都按顺序排列。

请注意本例中按引用传递的优雅之处。编写了许多小函数以按需要相互交互。每个函数都获得了它需要访问的内存指针以完成其工作。这避免了可能出现的大量不必要的复制。（显然，有些值是按值传递并复制的，例如数组的长度。）

## 14.6 将二维数组作为参数传递

将二维数组作为参数传递的工作方式与将一维数组作为参数传递几乎相同。在这两种情况下，数组名称本质上是指向数组起始位置的指针。因此，数组的长度通常必须传递给接收二维数组的函数。二维数组的长度只是其第一维的大小。一个重要的细节是，第二维必须在形式参数列表中指定，因为计算机需要此信息来计算每个数组槽的内存地址位置。

在本节中，我们将展示第 12 章中使用函数的改进版魔方阵程序，并快速跟踪该代码。

### 带函数的魔方阵代码

```cpp
// Arup Guha
// 11/9/07
// Program with functions to check to see if a square is
// a Magic Square.

#include <stdio.h>

#define SIZE 3
#define MAXNUM 9

int main() {
    int square[SIZE][SIZE], i;

    // Read in the user's magic square.
    printf("Please enter your magic square.\n");
    for (i=0; i<SIZE*SIZE; i++)
        scanf("%d", &square[i/SIZE][i%SIZE]);

    // Output the result.
    if (checksquare(square))
        printf("You have a magic square\n");
    else
        printf("Not a magic square\n");
    return 0;
}
```

```cpp
// Returns 1 if square is a magic square, 0 otherwise.
int checksquare(int square[][SIZE]) {
    return checknum(square)&checknum(square);
}
```

```cpp
// Returns 1 if the square contains each of the integers from 1 to
// 9 exactly once.
// Returns 0 otherwise.
int checknum(int square[][SIZE]) {
    int freq[MAXNUM+1];
    int i,j;

    for (i=0; i<MAXNUM+1; i++)
        freq[i] = 0;

    // Go through each value in the square.
    for (i=0; i<SIZE; i++) {
        for (j=0; j<SIZE; j++) {
            // Invalid value - not a magic square.
            if (square[i][j] < 1 || square[i][j] > MAXNUM)
                return 0;

            // Adjust the appropriate frequency counter.
            freq[square[i][j]]++;
        }
    }

    // If any number from 1 to 9 doesn't appear once,
    // it's not a magic square.
    for (i=1; i<MAXNUM+1; i++) {
        if (freq[i] != 1)
            return 0;
    }

    // Passed all the tests for this function.
    return 1;
}
```





```cpp
// Returns 1 if the sum of each row, column and diagonal is 15.
// Returns 0 otherwise
int checkSum(int square[][SIZE]) {

   int i, j, sum;

   // Check each row
   for (i=0; i<SIZE; i++) {
      // Here we find the sum of the values on row #i.
      sum = 0;
      for (j=0; j<SIZE; j++)
         sum += square[i][j];

      // If this row doesn't pass, immediately return the result.
      if (sum != SIZE*(SIZE*SIZE+1)/2)
         return 0;
   }

   // Check each column.
   for (j=0; j<SIZE; j++) {
      // Here we find the sum of column j.
      sum = 0;
      for (i=0; i<SIZE; i++)
         sum += square[i][j];

      // If this column doesn't pass, immediately return the result.
      if (sum != SIZE*(SIZE*SIZE+1)/2)
         return 0;
   }

   sum = 0; // check forward diagonal
   for (i=0; i<SIZE; i++) {
      sum += square[i][i];
   }
   if (sum != SIZE*(SIZE*SIZE+1)/2)
      return 0;

   sum = 0; // check backward diagonal
   for (i=0; i<SIZE; i++) {
      sum += square[i][SIZE-1-i];
   }
   if (sum != SIZE*(SIZE*SIZE+1)/2)
      return 0;

   // Yeah, it's a magic square!
   return 1;
}
```

## 魔方阵追踪过程

由于上一节进行了如此详尽的追踪，且二维数组的机制与一维数组几乎相同，本次追踪不会深入那么多细节。让我们先看看用户输入方阵后的内存情况：

```
main
square
| 8 | 1 | 6 |
| 3 | 5 | 7 |
| 4 | 2 | 9 |
```

接下来，main 调用 checksquare，checksquare 又调用 checknum。请注意，由于 SIZE 被定义为所有函数都可访问的常量，我们无需传入数组长度。checknum 开始后不久的情况如下：

```
main ------------------------ checksquare
      \                      square
       \                     checknum
        \                    square
         \                   freq
          square             0 0 0 0 0 0 0 0 0 0
          8 1 6
          3 5 7
          4 2 9
```

函数完成前夕，情况如下：

```
main ------------------------ checksquare
      \                      square
       \                     checknum
        \                    square
         \                   freq
          square             0 1 1 1 1 1 1 1 1 1
          8 1 6
          3 5 7
          4 2 9
```

由于该方阵通过了校验和测试，校验和函数向 checksquare 函数返回 1。从那时起，checksquare 调用 checksum：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_414_0.png)

请注意，从那时起，checksum 会根据需要访问 main 中的 square，以确定每个所需的和是否达到预期值。当该函数结束时，它向 checksquare 返回 1，checksquare 又向 main 返回 1。本示例中函数的使用与排序示例一样有利。它允许我们设计更模块化的程序并重用代码，而不会占用显著更多内存，因为我们只存储指向原始二维数组的指针。

## 14.7 练习程序

这些问题的示例解答将于2013年初在以下网站提供：

http://www.cs.ef.edu/~dmarino/ucf/transparency/cop3223/book/

以下每个问题都要求你编写一个函数。为了测试你的函数，你还必须编写一个调用你编写的函数的 main 函数。请务必使用一组全面的测试用例来测试你编写的函数。

- 1) 编写一个函数，将传入的引用变量加一。

  ```cpp
  void increment(int *ptrValue);
  ```

- 2) 想象一个赌场，每个筹码售价10美元。编写一个名为 buyChips 的函数，允许用户用一定金额购买尽可能多的筹码。该函数应按引用接收两个参数：用户拥有的金额（存储在整数中）和当前拥有的筹码数量。你的函数应将金额更改为交易后剩余的金额（小于10），并将相应数量的筹码添加到存储筹码数量的变量中。该函数的原型如下：

  ```cpp
  void buyChips(int* ptrMoney, int *ptrNumChips);
  ```

  例如，如果变量 money 存储 97，变量 chips 存储 3，那么函数调用 buyChips( &money, &chips) 会导致 money 变为 7，chips 变为 12。

- 3) 编写一个函数，用于更新汽车的里程表和油量表。该函数将接收存储里程表和油量表读数的变量的引用，以及一个表示汽车每加仑行驶英里数的 double 值和驾驶者打算行驶的英里数。该函数应相应地更新里程表和油量表读数。如果行驶英里数超过了用户剩余燃料所能行驶的距离，则只需让汽车行驶至油尽为止。该函数的原型如下：

  ```cpp
  void drive(double* ptrOdom, double* ptrFuel,
             double mpg, double distToDrive);
  ```

- 4) 编写一个名为 loanUpdate 的函数，它接收指向贷款当前价值的指针、贷款的月利率（以小数表示）以及指向月还款额的指针。该函数应在处理该还款后更新贷款价值和月还款额。具体来说，贷款价值应先计息，然后减去还款额。月还款额应保持不变，除非某个月的贷款总价值小于月还款额。在这种情况下，月还款额应更新为最后一个月的还清金额。该函数的原型如下：

  ```cpp
  void makeLoanPay(double* ptrLoan, double monRate,
                   double* ptrMonPay);
  ```

- 5) 编写一个函数，接收一个数组和一个表示数组长度的整数，并将数组中每个元素加1。函数原型如下。

  ```cpp
  void addOne(int values[], int length);
  ```

- 6) 编写一个函数，接收一个数组和一个表示数组长度的整数，并反转数组的内容。函数原型如下。

  ```cpp
  void reverse(int values[], int length);
  ```

- 7) 编写一个函数，接收一个数组和一个表示数组长度的整数，并将数组中每个元素向左移动一个位置，将索引0处的元素放到数组末尾。（这称为循环左移。）函数原型如下。

  ```cpp
  void cyclicLeftShift(int values[], int length);
  ```

- 8) 编写一个函数，接收一个 double 数组和数组长度，并计算数组中存储值的标准差。函数原型如下：

  ```
  double stddev(double data[ ] , int length) ;
  ```

- 9) 编写一个函数，接收一个3x3字符数组（用于表示井字棋棋盘）和一个字符（'O' 或 'X'），如果给定字符在同一行出现三次，则返回1，否则返回0。函数原型如下：

  ```
  int winsrow(char board [ ] [3], char piece) ;
  ```

- 10) 编写一个函数，接收一个表示8x8棋盘的二维字符数组，以及该棋盘上的行值和列值，并返回从给定位置出发的骑士可以移动到的棋盘上有效方格的数量。骑士先水平移动两格再垂直移动一格，或者先水平移动一格再垂直移动两格。出于本题的目的，要使移动被视为有效，它必须落在棋盘上，且目标方格必须包含下划线字符（'_'）。函数原型如下：

  ```
  int numknightmoves(char board [ ] [8], int row, int col) ;
  ```





# Strings

## 15.1 字符串基础

### 如何声明字符串变量

字符串仅仅是字符序列。在许多编程语言中，会指定特定类型用于字符串。但在 C 语言中，字符串只是一个字符数组，有一个稍后将提到的特殊之处。声明字符串就像声明常规字符数组一样。你只需要知道可能存储在该变量中的任何字符串的最长可能长度，并需要让数组比这个长度多一个字符。例如，如果你知道永远不需要存储超过 19 个字符的字符串，则以下变量声明就足够了：

```c
char word[20];
```

### 空字符

上述声明的一个问题是，我们可能希望同一个变量在程序的不同点存储不同长度的字符串。我们如何知道字符串的实际长度？C 语言通过使用空字符来解决这个问题。作为字符常量，该字符表示为 '\0'。在 C 语言中使用字符串时，必须始终在字符串最后一个字符的后一个位置存储空字符。例如，字符串 "hello"，如果存储在变量 word 中，必须按以下方式存储：

| 0 | 1 | 2 | 3 | 4 | 5 | 6 ... | 17 | 18 | 19 |
|---|---|---|---|---|---|---|---|---|---|
| 'h' | 'e' | 'l' | 'l' | 'o' | '\0' | ... | | | |

请注意，索引 6 到 19 未初始化，可能存储任何任意字符。所有处理字符串的函数都利用了 C 字符串以空字符结尾的事实。这也是为什么必须让数组长度比可能存储在数组中的最长字符串多一个空间，因为必须有空间来存储空字符。

### 如何初始化字符串变量

对于常规数组，我们看到初始化每个元素的过程相当繁琐。要么我们需要遍历每个槽位并单独初始化它们，要么我们可以列出每个初始值，用逗号分隔。利用后一种想法，我们可以按如下方式初始化字符串变量 word：

```c
char word[20] = {'h','e','l','l','o','\0'};
```

初始化字符串的另一种简单方法是使用 scanf 和 fscanf 分别从键盘或文件读取它。以下是读取用户输入到变量 word 的 scanf：

```c
scanf("%s", word);
```

这里需要注意的一点是通常在 scanf 中看到的取地址符的缺失。之所以这样，是因为数组变量在 C 语言中本身就是一个内存地址。因此，我们已经在不添加取地址符的情况下指定了一个内存地址。此语句将读取用户输入的所有字符，直到遇到空白字符（空格、制表符、换行符），并将该字符串连同终止空字符一起存储到指定的字符串变量中。因此，如果用户输入

hello

然后，数组 word 的状态将与前一页所示的图片完全相同。

初始化字符串的第三种方法是通过 strcpy 函数，该函数将稍后讨论。

## 15.2 标准库 (string.h) 函数

### 简介

由于字符串非常常见，C 提供了一个函数库来利用和操作字符串。初学者常犯的一个错误是，他们使用适用于 int 等原始变量类型的运算符来处理字符串。这根本无法实现，并会产生错误的结果。例如，字符串之间的相等性不能使用 == 来确定。相反，必须使用 string.h 库中的函数。在某些系统中，这些函数会自动包含，不需要显式的包含行。

在本节中，将解释 string.h 库中的四个函数。还有其他函数，但这些是最常用的。

### strcpy

为了将一个字符串的内容复制到另一个字符串中，赋值运算符是不够的。相反，必须使用 strcpy 函数。其描述如下：

```c
// The contents of s2 are copied into s1.
int strcpy(char * s1, const char * s2);
```

首先，注意参数列表中 char* 的使用。记住，数组名只不过是内存地址，因此我们可以在参数列表中这样引用它们。将原型写成以下形式是等价的：

```c
int strcpy(char s1[], const char s2[]);
```

重要的是要记住，数组始终是按引用传递的，可以说，因此函数本身没有传递给它的两个字符串的单独副本。相反，s1 和 s2 在函数运行时指向原始字符串的相应内存地址。

另外，注意第二个参数前的关键字 const。这意味着 strcpy 函数不能对 s2 的内容做任何更改。

最后，函数返回一个 int。它返回的整数是传递给函数的第一个字符串的内存地址。程序员很少需要使用这个值。因此，几乎总是，strcpy 函数单独占一行调用。我们可以使用此函数来初始化字符串，如下所示：

```c
char word[20];
strcpy(word, "hello");
```

通常，如果我们需要这样做，我们会使用此函数来存储字符串的副本：

```c
char word[20], saveword[20];
printf("Enter a word.\n");
scanf("%s", word);
strcpy(saveword, word);
```

此时，我们可以对字符串 word 进行更改，但仍将 word 的原始内容存储在 saveword 中。

### strlen

此函数计算输入字符串的长度。其规范如下：

```c
// Returns the number of characters in s before '\0' is
// encountered.
int strlen(const char * s);
```

当然，对于此函数，返回值至关重要。假设我们想要编写一段代码来统计输入字符串中字符 's' 出现的次数。此代码将与数组章节中的示例非常相似，在该示例中我们统计了整数数组中特定值出现的次数。我们可以按以下方式解决当前问题：

```c
int i, num_s = 0;
char word[20];
printf("Enter a word.\n");
scanf("%s", word);
```

```c
for (i=0; i<strlen(word); i++)
    if (word[i] == 's')
        num_s++;
printf("Your word had %d s's in it.\n", num_s);
```

由于我们有一个可以计算字符串长度的函数，因此不需要在单独的变量中存储字符串的长度。相反，我们可以像上面所示地利用该函数，来确定循环应运行多长。请注意，比较字符时，我们可以使用双等号。但是，我们不能对整个字符串这样做。下一个函数向我们展示了如何比较两个字符串。

### strcmp

此函数按字典顺序比较两个字符串。术语字典顺序与字母顺序非常相似，但不同之处在于字符串之间的比较基于字符的 ascii 值，而不是它们代表的字母。因此，在字典顺序比较中，字符串 "apple" 排在字符串 "Zoo" 之后，因为字符 'a' 的 ascii 值为 97，而字符 'Z' 的 ascii 值为 90。如果两个字符串要么全部小写，要么全部大写，那么字典顺序比较就与字母顺序比较相同，因为所有大写字母的 ascii 值（65 – 90）基于字母顺序，所有小写字母的 ascii 值（97 – 122）也基于字母顺序。

因此，两个字符串之间字典顺序比较的工作方式如下：

- 比较对应字符，直到发生以下情况之一：
  - a) 一个字符串结束
  - b) 对应字符存在差异。

如果发生第一种情况，则较短的字符串（即另一个字符串的前缀）被指定为在字典顺序中排在前面。如果发生第二种情况，则具有较低 ascii 值的字符的字符串被指定为排在前面。

在以下示例中，字典顺序中排在前面的字符串为粗体：

| String 1 | String 2 | Reason |
| :--- | :--- | :--- |
| **dog** | cat | 'c' 的 ascii 值低于 'd' |
| **Dog** | cat | 'D' 的 ascii 值低于 'c' |
| **Dog** | cat | 'e' 的 ascii 值低于 'k'，这是重要的比较，因为两个单词的前三个字母相同。 |
| baseball | **base** | base 是 baseball 的前缀。 |
| **base!** | baseball | '!' 的 ascii 值低于 'b' |





以下是 strcmp 的函数原型和说明：

```
// if s1 precedes s2 lexicographically, a negative integer is
// returned. If the two are identical, 0 is returned. Otherwise
// a positive integer is returned.
int strcmp(const char * s1, const char * s2);
```

需要注意的是，函数定义完全未指定当两个字符串不同时，返回的是什么负整数或正整数。不同的 C 实现可能会返回不同的值。因此，程序员不能必然地从返回值中获取关于两个字符串的任何信息，例如，即使知道返回值是 6 或 -5，也只能知道哪个字符串在词典顺序中排在前面。（有些实现总是返回 -1、0 或 1，而其他实现则返回不同对应字符的 ASCII 值之差。）

假设我们要编写一个程序，提示用户输入两个字符串，并简单地打印出哪个字符串在词典顺序中排在前面。程序中需要有两个字符串变量，读取信息后，再适当地使用 strcmp。程序如下：

```
#include <stdio.h>
#include <string.h>

int main() {

    char word1[20], word2[20];

    printf("Enter the first word.\n");
    scanf("%s", word1);
    printf("Enter the second word.\n");
    scanf("%s", word2);

    if (strcmp(word1, word2) < 0)
        printf("%s comes first.\n", word1);
    else
        printf("%s comes first.\n", word2);

    return 0;
}
```

现在假设我们想要读取字符串，并在它们顺序不正确时交换它们，以便按词典顺序打印出来。我们可以通过在上面的 printf 中简单地添加一个字符串来实现这一点，但下面的示例仅用于说明在交换两个字符串变量时使用 strcpy。以下是调整后的示例：

```
#include <stdio.h>
#include <string.h>

int main() {
    char word1[20], word2[20], temp[20];

    printf("Enter the first word.\n");
    scanf("%s", word1);
    printf("Enter the second word.\n");
    scanf("%s", word2);

    if (strcmp(word1, word2) > 0) {
        strcpy(temp, word1);
        strcpy(word1, word2);
        strcpy(word2, temp);
    }

    printf("The strings in order are %s and %s.\n", word1,
           word2);

    return 0;
}
```

## strcat

strcat 函数用于将两个字符串连接在一起（粘合在一起）。例如，将字符串 "hello" 和 "world" 连接会产生字符串 "helloworld"。strcat 函数的规格说明如下：

```
// Concatenates s2 to s1 and stores the result in s1. A pointer
// to s1 is returned.
char *strcat(char *s1, const char *s2);
```

这是另一个返回值很少被使用的函数。原因是对字符串 s1 的更改已经完成，因此这个“新”字符串在调用 strcat 的函数中可用。因此，大多数情况下，该函数单独占一行调用。其次，s2 前面的 const 表示第二个参数不会被函数更改。

一个重要的问题是，连接操作会向 s1 中的原始字符串添加字符。重要的是，字符串 s1 的原始数组必须有足够的额外空间来容纳来自 s2 的所有额外字符。C 不会检查这一点。因此，程序员的任务是确保传递给函数的第一个字符串有足够的额外空间来容纳来自 s2 的所有字符。

下面的示例要求用户输入五个单词，并将它们全部粘合成一个字符串，单词之间用短横线分隔。我们将要求用户输入每个单词不超过 10 个字母。

```
#include <stdio.h>
#include <string.h>

int main() {
    char sentence[55];
    char word[11];

    printf("Enter 5 words (10 letters or fewer)\n");
    scanf("%s", sentence);

    int i;
    for (i=0; i<4; i++) {
        scanf("%s", word);
        strcat(sentence, "-");
        strcat(sentence, word);
    }

    printf("Your sentence is %s.\n", sentence);
    return 0;
}
```

让我们跟踪这个示例，假设用户输入的单词为“Writing”、“C”、“programs”、“is”、“fun”。

在循环开始之前，我们的变量状态如下：

| W | r | i | t | i | n | g | \0 | | | ... |
|---|---|---|---|---|---|---|---|---|---|---|

（注意 word 未初始化，因此未显示。）

循环开始后立即，我们将字符串“C”读入 word，图示如下：

| C | \0 | | | | | | | | | |
|---|---|---|---|---|---|---|---|---|---|---|

接下来，我们运行第一个 strcat 函数调用，它获取字符串 "-" 并将其连接到 sentence 的内容中。这会改变 sentence，如下所示：

| W | r | i | t | i | n | g | - | - | \0 | | | ... |
|---|---|---|---|---|---|---|---|---|---|---|---|---|

然后，我们运行第二个 strcat 函数，它获取 word 的内容并将其连接到 sentence，得到：

| W | r | i | t | i | n | g | - | - | C | \0 | | ... |
|---|---|---|---|---|---|---|---|---|---|---|---|---|

此时 i 设置为 1，循环继续。我们读入 "programs"，因此 word 的新状态如下：

| p | r | o | g | r | a | m | s | \0 | | | | | | |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|

运行这两个连接行会改变 sentence，如下所示：

| W | r | i | t | i | n | g | - | C | - | p | r | o | g | r | a | m | s | \0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|

程序以这种方式继续，直到所有五个单词都连接到变量 sentence 中。数组 sentence 至少需要大小为 55，因为所有五个单词长度可能都是 10（最多提供 50 个字符），并且我们需要空间容纳四个短横线和空字符。相加得到 50 + 4 + 1 = 55。

不过，通常情况下，由于我们拥有大量内存，很容易高估可能需要的空间并将 sentence 设得很大。在本示例中，将其大小设为 100 也是完全可以的。

## 15.3 将字符串作为参数传递给函数

### 简介

字符串是字符数组，因此，将字符串传递给函数的规则与将常规数组传递给函数的规则没有区别。特别是，数组的变量名指的是数组起始处的内存地址。因此，当字符串作为参数传递给函数时，不会复制字符串的内容。

如果字符串库中不存在执行所需操作或计算类型的此类函数，或者函数仅需要知道字符串的内容才能完成其工作，那么编写接受字符串作为参数的函数是有意义的。

### 字符计数示例

本章前面我们看到一段代码，用于统计字符 's' 在字符串中出现的次数。将此任务推广似乎相当容易。与其专门计算字符 's'，我们难道不能计算任何指定的字符吗？也就是说，为什么不创建一个函数，它接受一个字符串和一个字符，并确定该字符在字符串中出现的次数呢？我们的代码将与之前的相应代码段非常相似。唯一的区别在于，我们将把字符存储在形式参数中，而不是使用字面量值。函数如下：

```
int countChar(char word[], char c) {
   int i = 0, count = 0;
   while (word[i] != '\0') {
      if (word[i] == c)
         count++;
      i++;
   }
   return count;
}
```

在此实现中，我们没有使用 strlen 函数，而是选择利用 C 语言中字符串以空字符结尾的事实。我们按顺序查看数组 word 中的每个项目，直到找到空字符。在查看每个字符时，我们不再将其与 's' 比较，而是将其与 c（我们要计数的字符）比较。调用此函数的人可以使用它来计算他们想要计数的任何字符，而不仅仅是 's'。

### 大写函数

库 ctype.h 包含多个处理字符的宏。其中一个宏是 toupper。该宏接受一个字符并返回其大写版本。例如，以下代码行：

```
printf("%c", toupper('h'));
```

将打印出一个大写的 'H'。

有了这个宏，我们可以使用它来编写一个函数，将字符串转换为其大写版本。（也就是说，字符串中的所有小写字母都将被替换为其大写对应字符。其余字符保持不变。）





## 15.3 将字符串作为参数传递给函数

```
void to_upper(char *word) {
    int index = 0;
    while (word[index] != '\0') {
        word[index] = toupper(word[index]);
        index++;
    }
}
```

考虑调用此函数的以下代码段：

```
char location[30];
printf("What city are you currently in? (No spaces.)\n");
scanf("%s", location);
to_upper(location);
printf("You are in %s.\n", location);
```

假设用户输入“Orlando,Fla”。当用户输入此内容时，main 中的图景如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_428_0.png)

现在，当调用函数 to_upper 时，它会获得与 main 分离的自己的内存。首先，我们将实际参数 location 复制到形式参数 word 中。这仅涉及复制内存地址。我们的图景将显示，to_upper 函数内存中的变量 word 只是引用与 location 相同的内存地址：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_428_1.png)

现在 to_upper 正在运行，我们首先检查当前字符 word[0] 是否为空字符。由于不是，我们确定 toupper(word[0])，即 'O'，并将 word[0] 改为此。在这种情况下，未做任何更改。我们将 index 递增到 1 并继续。当 index 为 1 时，我们计算 toupper(word[1])，即 'R'，并将 word[1] 改为此：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_429_0.png)

就在我们更改 'Fla' 中的 'a' 之后，我们的图景如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_429_1.png)

然后，我们在循环的最后一行将 index 改为 11。当我们将 word[11] 与空字符比较时，发现它们相等并退出循环。循环退出后，函数 to_upper 消失，我们剩下以下内容：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_429_2.png)

### 反转函数

考虑反转字符串内容的问题。我们可以先交换第一个字符和最后一个字符。然后，我们可以继续交换第二个字符和倒数第二个字符，依此类推。但是，考虑如果用以下示例“Break”遍历整个字符串会发生什么：

| B | r | e | a | k | (原始) |
|---|---|---|---|---|---|
| k | r | e | a | B | (交换 'B' 和 'k') |
| k | a | e | r | B | (交换 'r' 和 'a') |
| k | a | e | r | B | (将 'e' 与其自身交换) |
| k | a | e | r | B | (交换 'a' 与 'r') |
| k | r | e | a | B | (交换 'k' 与 'B') |

这里的问题是，我们本应在中途停止。

我们之前编写了以下 swap 函数，可用于即将进行的任务：

```
void swap(int* ptrA, int* ptrB) {
    int temp = *ptrA;
    *ptrA = *ptrB;
    *ptrB = temp;
}
```

因此，我们应该遍历字符串长度的一半，将每个元素与相应的元素（从字符串末尾）交换。索引比较棘手。让我们为长度为 9 的字符串制作一个图表，列出需要交换的字符串索引：

| 第一个索引 | 第二个索引 |
|-------------|--------------|
| 0 | 8 |
| 1 | 7 |
| 2 | 6 |
| 3 | 5 |

请注意，第二列中的第一个索引 8 比字符串长度少 1，从这一点开始，随着列向下，我们从该值中减 1。本质上，第二列的值是 8 减去第一列中的值。这为我们提供了找出字符串中正确索引所需的信息。

以下是 reverse 函数：

```
void reverse(char *word) {
    int index, len;
    len = strlen(word);
    for (index=0; index<len/2; index++) {
        swap(&word[index], &word[len-1-index]);
    }
}
```

让我们针对以下代码段跟踪此函数：

```
char word[20];
strcpy(word, "program");
reverse(word);
```

字符串复制后的图景如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_431_0.png)

当首次调用 reverse 时，图景如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_431_1.png)

现在，swap 第一次被调用时，图景如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_431_2.png)

接下来，我们执行以下行：

```
int temp = *ptrA;
```

来自 swap 函数。这将把 temp 设置为 'p'：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_432_0.png)

执行 swap 函数中的接下来两行（更改 *ptrA 和 *ptrB 的内容）后，我们得到：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_432_1.png)

然后，swap 函数的内存消失，控制权返回到 reverse，我们更改 index 的值：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_432_2.png)

这一次，因为 index 是 1，swap 函数以两个参数调用：&word[1]、&word[5]。在 swap 的第一条语句运行后，图景如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_433_0.png)

swap 完成后，交换 'r' 和 'a'，我们将 index 递增到 2：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_433_1.png)

从此可以清楚，在完成 reverse 函数之前，我们将交换索引 2 和索引 4 的内容。当我们返回到调用函数时，图景如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_433_2.png)

此整个跟踪说明，在任何时间点都不存在字符串的多个副本。相反，原始函数中的 word 和 reverse 函数中的 word 都指向同一内存地址。此外，指针 ptrA 和 ptrB 指向单个字符串中的不同位置。局部变量 temp 根据需要存储单个字符，以执行交换。

## 15.4 字符串数组

### 简介

正如搜索一组数字有意义一样，搜索一组字符串也有意义。一组数字可以存储在 int 数组中。逻辑上，一组字符串可以存储在字符串数组中。但等等——字符串本身就是一个数组。因此，我们可以将一组字符串存储在数组的数组中，更常被称为二维数组。

例如，如果我们想要声明一个可容纳最多 10 个单词（每个单词长度不超过 19 个字符）的结构，可以执行以下操作：

```
char words[10][20];
```

我们只需提供一个索引而不是两个索引即可访问单个字符串。因此，如果我们想要将字符串“apple”复制到第一个位置，将执行：

```
strcpy(words[0], "apple");
```

如果随后执行

```
strcpy(words[3], "dog");
words[2][1] = 'Q';
```

我们的内存图景如下：

| | a | p | p | l | e | \0 | | |
|---|---|---|---|---|---|---|---|---|
| | | Q | | | | | | |
| d | o | g | \0 | | | | | |
| | | | | | | | | |
| | | | | | | | | |
| | | | | | | | | |
| | | | | | | | | |
| | | | | | | | | |
| | | | | | | | | |
| | | | | | | | | |

上述空白处均为未初始化。请注意，虽然我们不会经常这样做，但可以通过指定两个索引来引用单个字符变量。

### 存储一组单词

让我们考虑从文件读取一组单词的问题。为此问题，假设文件恰好有 10 个单词，每行一个。让文件名为“words.txt”。以下代码段将打开文件并将所有单词读入字符串数组：

```
char words[10][20];
FILE* ifp;
ifp = fopen("words.txt", "r");
int i;
for (i=0; i<10; i++)
    fscanf(ifp, "%s", words[i]);
```

请注意，表达式 words[i] 仅指第 i 个字符串的内存地址。

如果您的文件包含单词：apple、bat、cat、dog、elephant、fox、goat、house、igloo 和 jello，执行此代码段后，图景如下：

| | | | | | | | | |
|---|---|---|---|---|---|---|---|---|
| a | p | p | l | e | \0 | | | |
| b | a | t | \0 | | | | | |
| c | a | t | \0 | | | | | |
| d | o | g | \0 | | | | | |
| e | l | e | p | h | a | n | t | \0 |
| f | o | x | \0 | | | | | |
| g | o | a | t | \0 | | | | |
| h | o | u | s | e | \0 | | | |
| i | g | l | o | o | \0 | | | |
| j | e | l | l | o | \0 | | | |

### 在单词列表中搜索单词

字符串的常见任务是在字符串数组中搜索单词。让我们编写一个函数来完成此任务。该函数需要接收字符串数组以及要搜索的字符串。正如在二维数组章节中提到的，将二维数组作为参数传递给函数时，必须指定第二个维度。让我们继续我们的示例，并假设其大小为 20。最后，我们必须告诉函数如何



数组中有许多字符串，因为函数需要知道何时停止搜索。（如果你回头看那个在整数数组中搜索整数的函数，我们确实将数组长度作为参数传递了，所以这个示例与那个示例一致。）

这里是函数：

```
int searchForWord(char list[][20], int length, char word[]) {
    int i;

    for (i=0; i<length; i++) {
        if (strcmp(list[i], word) == 0)
            return i;
    }

    return 0;
}
```

与读取示例一样，我们通过顺序索引字符串数组，使用一个索引逐个访问每个字符串。这一次，我们不是读取任何内容，而是使用 strcmp 函数将该字符串中的内容与字符串 word 进行比较。使用这个函数而不是双等号非常重要。注意：当我们调用这个函数时，我们只需在调用函数中使用适当的二维数组的名称作为第一个参数，不需要任何方括号。

## 在字符串数组中查找字母顺序第一的字符串

此任务与前一个任务非常相似。我们需要遍历所有字符串，并使用 strcmp 函数。为了简化问题，假设我们的返回值是字母顺序上第一个字符串在二维数组中的索引。因此，我们需要存储“迄今为止看到的第一个字符串”的索引。这是函数：

```
int firstStringAlpha(char list[][20], int length, char word[]) {
    int i;
    int best = 0;

    for (i=1; i<length; i++) {
        if (strcmp(list[i], list[best]) < 0)
            best = i;
    }

    return best;
}
```

我们只是添加了整数 best，用于存储第一个字符串的索引。要使一个字符串排在另一个字符串之前，strcmp 必须返回一个负整数。这会触发变量 best 的重置，以指示找到了新的“第一”字符串。在 for 循环结束时，在考虑完所有字符串后，best 存储了 list 中按字母顺序（根据 strcmp）排在第一位的字符串的索引。

### 使用字符串数组的字符频率示例

在数组章节中，我们学习了如何统计一组字符的频率。在那个示例中，我们只是一次读取一个字符。在这个示例中，我们将完成相同的任务，但输入来自存储在字符串数组中的数据。另外，我们的函数不是返回频率数组，而是将频率数组作为输入。我们假设在调用函数之前，该数组已被清零。（也就是说，调用函数的前提条件是频率数组的大小为 26 且存储全零。）与前一个示例一样，将使用宏 isalpha 和 tolower。

这里是函数：

```
void calcfreq(char words[][20], int freq[], int len) {
    int wordcnt, let;

    for (wordcnt=0; wordcnt<len; wordcnt++) {
        for (let=0; let<strlen(words[wordcnt]); let++) {
            if (isalpha(words[wordcnt][let]))
                freq[tolower(words[wordcnt][let])-'a']++;
        }
    }
}
```

外层循环只是遍历数组中的所有单词。因此，索引 wordcnt 存储我们当前处于哪个单词。内层循环遍历当前单词中的每个字母。自然地，这个循环从 0 开始。但是，因为不同的单词长度可能不同，这个循环可能运行不同的次数。当前单词可以称为 words[wordcnt]。

因此，它包含的字符数可以通过调用 strlen 函数来计算。

然后，我们必须使用表达式 words[wordcnt][let] 来访问相关的单个字母。

在更改任何字母频率之前，我们必须使用 isalpha 宏检查这个字符是否为字母。如果是，则递增相应的计数器。这个递增语句与前一个示例中的几乎完全相同。当函数完成时，传递给它的位于 freq 位置的数组将存储相关的频率。

## 15.5 练习程序

这些问题的示例解答将于 2013 年初在以下网站提供：

http://www.cs.ucf.edu/~dmarino/ucf/transparency/cop3223/book/

- 1) 编写一个函数，接收一个字符串，如果字符串中的所有字符都是字母则返回 1，否则返回 0。你可以使用 ctype.h 中的宏 isalpha，并假设字符串以空字符结尾。函数原型如下：

```
int isalphastr(char word[]);
```

- 2) 编写一个函数，接收一个字符串并将其中的每个字母字符转换为小写。使用 ctype.h 中的宏 tolower。函数原型如下：

```
void to_lower_case(char word[]);
```

- 3) 编写一个函数，接收一个字符串，如果该字符串是回文则返回 1，否则返回 0。回文是指正读反读都完全相同的字符串。（"racecar" 和 "madam" 是回文。）字母之间的比较应不区分大小写。函数原型如下：

```
int is_pal(char word[]);
```

- 4) 编写一个函数，接收两个字符串，并确定第二个字符串是否作为子字符串出现在第一个字符串中。子字符串是字符串中连续字符的序列。例如，"newspaper" 包含子字符串 "spa"，但不包含子字符串 "nap"。函数原型如下：

```
int has_substring(char line[], char str[]);
```

- 5) 修改问题 #4 中的函数，使其在存在子字符串匹配时返回第一个匹配的起始索引，否则返回 -1。因此，substring_at("hello", "lo") 应该返回 3，而 substring_at("newspaper", "nap") 应该返回 -1。函数原型如下：

```
int substring_at(char line[], char str[]);
```

- 6) 编写一个函数，接收两个字符串并返回一个匹配分数以表示单词的相似程度。如果两个字符串长度不同，则你的函数应返回 0。否则，如果两个字符串长度相同，返回的分数应为对应位置相同的字符数量。例如，"host" 和 "hast" 之间的匹配分数应为 2，"paper" 和 "caper" 之间的匹配分数应为 4。函数原型如下：

```
int match_score(char word1[], char word2[]);
```

- 7) 编写一个程序，从用户处读取 5 个大写字母字符串，并确定这 5 个字符串是否按字母顺序输入。

- 8) 编写一个程序，从文件 "dictionary.txt" 中读取一组单词字典，然后提示用户输入一个字符串。确定该字符串是否在字典中，并打印相应的消息。"dictionary.txt" 的文件格式是：第一行包含一个正整数 n，表示字典中的单词数量。接下来的 n 行，每行包含一个单词。每个单词只包含小写字母字符。

- 9) 使用你在问题 #8 中的程序，在程序读取字典后，提示用户输入一个只包含小写单词的文本文件的名称。你可以假设该文件只包含字典中存储的有效单词。统计第二个文本文件中每个单词出现的次数。将每个单词及其出现次数的列表打印到屏幕上。例如，如果文本文件存储了："this book is a great book to read"，那么你的程序应该打印出：

```
a 1
book 2
great 1
is 1
read 1
this 1
to 1
```

- 10) 编写一个程序，从文件中读取两个按字母顺序排序的单词列表，并将同时出现在两个列表中的所有单词按字母顺序打印到屏幕上。输入文件将以一行开始，该行只包含一个正整数 n，表示第一个列表中的单词数量。接下来的 n 行将包含单词，全部为小写。随后是一行，包含一个正整数 m，表示第二个列表中的单词数量。接下来的 m 行将包含第二个列表中的单词，也全部为小写。你可以假设 n≤100，m≤100 且每个单词少于 20 个字母。





# 结构体

## 16.1 如何定义

### 动机

数组允许我们将相关信息（同一类型）存储在同一个变量中，可以说。然而，有时相关信息并不全是同一类型。考虑存储员工信息。例如，我们可能希望存储他们的名和姓、ID号以及时薪。前两项信息应存储在字符串中，第三项存储在整型中，最后一项存储在双精度浮点型中。单一数组无法满足这些需求。

出于这个原因，C允许程序员定义自己的类型。C的发明者不可能预测程序员可能想要存储的所有不同数据类型。因此，C仅提供int、double和char等非常基本的类型，并允许程序员将语言内置的基本类型组合起来构建自己的类型。C允许程序员定义自己的类型的方式是通过结构体。

### 结构体定义

在定义自己的类型时，你需要思考该类型的变量中需要存储什么样的信息。以我们的员工示例为例，我们会有四个独立的信息项。在定义存储员工的结构体时，我们需要指定每个组件的类型并为每个组件指定变量名。声明结构体的一般语法如下：

```c
struct <struct_name> {
    <type1> <var1>;
    <type2> <var2>;
    <type3> <var3>;
    ...
    <typen> <varn>;
};
```

通常，此定义会放在文件顶部附近，紧跟在任何 #include 和 #define 之后，任何函数原型之前。（这样做的原因是函数原型可能会引用结构体。）对于我们的员工示例，可以执行以下操作：

```c
struct employee {
    char first[30];
    char last[30];
    int ID;
    double hourlypay;
};
```

### 如何访问结构体变量的组件

声明结构体后，声明该结构体类型的变量非常简单。例如，如果我们想创建 struct employee 类型的变量，可以执行以下操作：

```c
struct employee worker;
```

执行这行代码后，分配情况如下图所示：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_444_0.png)

要访问这些组件中的任何一个，必须使用点运算符。具体来说，我们只需使用变量名，后跟点号，后跟要访问的组件。以下是如何将 worker 的 ID 设置为 526：

```c
worker.ID = 526;
```

同样，考虑执行以下三条语句来初始化此结构体变量：

```c
strcpy(worker.first, "John");
strcpy(worker.last, "Stevens");
worker.hourlypay = 10.50;
```

执行这四条语句后，情况如下图所示：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_444_1.png)

当然，如果我们想访问字符串 first 或 last 中的单个字符，可以简单地使用 worker.first[x] 格式的表达式，其中 x 是求值为整数的表达式。

### 结构体中使用 typedef

有人认为在某种意义上编写 struct 这个词是多余的，因此我们可以使用 typedef 命令为结构体提供一个替代名称。例如，如果我们想在声明该类型变量时输入 `employee_t` 而不是 `struct employee`，可以将最初的结构体定义更改为如下形式：

```c
typedef struct {
    char first[30];
    char last[30];
    int ID;
    double hourlypay;
} employee_t;
```

### 简单示例程序

在以下示例中，我们将创建一个包含两名员工的程序。一名员工的信息从一开始就设定好，另一名员工的信息将从用户输入中读取。程序随后将简单地说明谁每小时赚得更多。

在示例中，请注意如何将信息读入第二个变量。特别是，没有做任何花哨的操作。以下表达式

```c
person2.first
person2.last
&person2.ID
&person2.hourlypay
```

它们都指用户输入的信息需要被读入的内存地址。

此外，一旦信息被读入，我们以完全相同的方式访问它，如以下 if 语句所示：

```c
if (person1.hourlypay > person2.hourlypay)
```

为简单起见，该程序未考虑两个薪资相等的情况。

```c
#include <stdio.h>

typedef struct {
    char first[30];
    char last[30];
    int ID;
    double hourlypay;
} employee_t;

int main() {
    employee_t person1, person2;

    strcpy(person1.first, "Jason");
    strcpy(person1.last, "Smith");
    person1.ID = 17;
    person1.hourlypay = 9.50;

    printf("What is your name, first followed by last?\n");
    scanf("%s%s", person2.first, person2.last);
    printf("What is your ID number?\n");
    scanf("%d", &person2.ID);
    printf("What is your hourly pay?\n");
    scanf("%lf", &person2.hourlypay);

    if (person1.hourlypay > person2.hourlypay)
        printf("%s %s gets paid more.\n", person1.first,
               person1.last);
    else
        printf("%s %s gets paid more.\n", person2.first,
               person2.last);

    return 0;
}
```

## 16.2 如何将结构体传递给函数

### 按值传递

按值传递的语法与你想象的一样。你只需列出带有类型的形式参数，后跟形式参数名。例如，打印 struct employee 的函数可能如下所示：

```c
void print(employee_t worker) {
    printf("%d %s %s, hourly pay = $%.2f\n", worker.ID,
           worker.first, worker.last,
           worker.hourlypay);
}
```

调用此函数时，实际参数只需放置相应的结构体变量。

让我们跟踪一下从 main 调用此函数的情况。考虑以下代码片段（在 main 中）：

```c
employee_t person1;

strcpy(person1.first, "Jason");
strcpy(person1.last, "Smith");
person1.ID = 17;
person1.hourlypay = 9.50;
print(person1);
```

前四行之后，情况如下图所示：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_447_0.png)

调用 print 函数时，我们首先为形式参数 worker 设置空间。接下来，我们将 person1 的所有内容复制到 worker 中。结果如下图所示：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_447_1.png)

这里的关键点是，所有内容都会被复制。对 worker 所做的更改（尽管 print 没有做任何更改）在函数结束后不会反映在变量 person1 中。这一观察对于结构体中所有静态分配的内存都成立。迄今为止，本书中显示的所有变量声明都是静态分配的内存。（在下一章中，你将学习如何使用 malloc 函数动态分配内存。）

从这一点开始，当我们打印时，我们访问 worker 的组件，打印出相应的信息，然后结束函数。当我们这样做时，函数的所有内存（包括 worker 及其所有组件）都会被清除，我们带着原始图像返回 main。

### 按引用传递

尽管程序员在这里不需要做额外工作，但可以看出，这一复制步骤可能效率低下，尤其是当结构体特别大时。因此，通常建议按引用传递结构体。

以下是使用按引用传递重写的 print 函数：

```c
void print(employee_t* worker) {
    printf("%s: %s %s, hourly pay = $%.2lf\n", (*worker).ID,
           (*worker).first, (*worker).last,
           (*worker).hourlypay);
}
```

如前一章中讨论按引用传递时所述，变量 worker 是一个指针，*worker 指向 worker 所指向的结构体。然后，要访问该结构体的任何组件，使用点运算符。让我们考虑跟踪调用此 print 函数的以下代码：

```c
employee_t person1;
strcpy(person1.first, "Jason");
strcpy(person1.last, "Smith");
person1.ID = 17;
person1.hourlypay = 9.50;
print(&person1);
```

显然，在函数调用之前，情况是相同的，因为没有更改任何代码。区别在于函数调用的设置方式。由于 worker 现在是一个指针，它不会为整个结构体获取内存。相反，它将简单地指向实际参数指定的内存地址，即 main 中 person1 的内存地址：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_448_0.png)





现在，我们可以看到在这个复制阶段完成的工作更少了。当我们通过 worker 访问组件时，它们实际上是 main 中 person1 的组件。在这种情况下，如果 print 通过 worker 对任何组件进行更改，那么在 print 执行完毕后，这些更改将反映在 main 中。当然，对于特定的函数 print，我们希望确保该函数绝对不会对传递给它的变量做任何更改。我们可以通过在形式参数列表中使用关键字 const 来确保这一点。

```c
void print(const employee_t * worker) {
    printf("%d %s, hourly pay = $%.2f\n", (*worker).ID,
           (*worker).first, (*worker).last,
           (*worker).hourlypay);
}
```

（很明显，如果你确实希望函数进行更改，那么需要省略 const。）

### Alternate Syntax for Pass by Reference Structs

按引用传递结构体并声明指向结构体的指针是很常见的。由于使用星号和点号的语法对某些人来说可能显得别扭，C 提供了表示相同含义的替代语法。特别是，形式如下的表达式：

```c
(*worker).ID
```

可以替换为形式如下的表达式

```c
worker->ID
```

这里的想法是，箭头表示法（一个减号后跟一个大于号）对指针的概念更直观。大多数 C 程序员会在可能的情况下使用后一种语法。

## 16.3 Struct Example with Both Pass by Value and Reference

### Block Struct

在本示例中，我们将使用以下结构体，它存储关于孩子可能玩耍的积木的信息：

```c
struct block {
    int number;
    char letter;
    char color[15];
};
```

该示例允许用户输入三个积木的信息，打印出该信息，然后还判断三个积木中是否有任何两个相等。请注意，因为结构体 block 在 C 中不是原始类型，所以绝对不能使用双等号来确定相等性。相反，已经编写了一个函数，用于检查问题结构体的每个组件。

在查看代码之前，最后一个说明：本示例使用结构体块的数组。这种技术非常常见。（可以想象，工资单可以在结构体员工的数组上执行。）正如所想象的，如果变量声明如下：

```c
struct block my_set[3];
```

那么我们可以按以下方式引用单个块：

```c
my_set[0], my_set[1] or my_set[2].
```

### Struct Block Program

```c
#include <stdio.h>

struct block {
  int number;
  char letter;
  char color[15];
};

void setup_block(struct block *b);
void print_block(struct block b);
int equal(struct block a, struct block b);

#define SIZE 3

int main() {
  int i, j;
  struct block my_set[SIZE];

  // Set up and print out each block.
  for (i=0; i<SIZE; i++) {
    setup_block(my_set[i]);
    print_block(my_set[i]);
  }

  // See if any pairs are equal
  for (i=0; i<SIZE; i++) {
    for (j=i+1; j<SIZE; j++) {
        if (equal(my_set[i],my_set[j]))
            printf("Blocks %d and %d are identical.\n",i,j);
    }
  }
}

// Post-condition: b will be initialized
// with information entered by the user.
void setup_block(struct block *b) {
    printf("Enter number, letter & color\n");
    scanf("%d %c %s", &b->number, &b->letter, b->color);
}

// Post-condition: b's components will be
// printed out.
void print_block(struct block b) {
    printf("%d %c %s\n", b.number, b.letter, b.color);
}

// Post-condition: Will return 1 if each
// corresponding component of blocks a and b
// are equal, 0 otherwise.
int equal(struct block a, struct block b) {
    if (a.number == b.number && a.letter == b.letter &&
    !strcmp(a.color, b.color))
    return 1;
    else
    return 0;
}
```

### Struct Block Trace Through

在程序开始时，main 的图示如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_452_0.png)

当我们第一次调用 setup 函数时，我们将 my_set[0] 的地址传递给它。当此函数开始时，图示如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_452_1.png)

假设用户在 setup 函数中输入 7、'W' 和 "red"。由于 b 引用 main 中的 my_set[0]，函数结束时的结果将是：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_452_2.png)

紧接着，setup 的内存（包括指针 b）消失。然后，我们调用 print，按值传递 my_set[0]。print 函数开始时的相应图示如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_453_0.png)

现在，print 将遍历并打印其本地副本 b 中的信息。随后，print 的内存（包括 b）消失。接下来，我们使用 my_set[1] 的内存地址调用 setup：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_453_1.png)

这一次，假设用户输入 3、'R' 和 'green'。请注意，我们只需传递相应的内存地址，就能使用相同的 setup 函数来设置数组中的不同块。函数结束后的结果如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_453_2.png)

假设用户为第三个块再次输入 '3'、'R' 和 'green'。现在考虑同时运行嵌套 for 循环的 i 和 j。起初 i = 0, j = 1。然后，i = 0, j = 2。接着是 i = 1, j = 2。让我们看看此时的图示，就在 equal 函数被调用之后：

| | i | j |
|---|---|---|
| main | 1 | 2 |

| | number | letter | color |
|---|---|---|---|
| my_set[0] | 7 | W | red |
| my_set[1] | 3 | R | green |
| my_set[2] | 3 | R | green |

| | a | b |
|---|---|---|
| number | 3 | 3 |
| letter | R | R |
| color | green | green |

在这种情况下，当我们比较 a.number 和 b.number 时，两对都相等。最后，如果比较两个相等字符串，strcmp 返回 0（被解释为假）。因此，如果对这个返回值取反（使用 !），我们也会得到真。因此，这会触发两个块被视为相等，当我们返回 main 时，索引 1 和 2 会被打印为相等块。

一个很好的练习是修改此示例，使其仅使用按引用传递。在练习中适当使用关键字 const。

## 16.4 Array in a Struct

### Introduction

从技术上讲，我们已经见过结构体内部有数组的示例了，因为字符串是数组。然而，查看结构体内部数组不是字符串的示例是有教益的。尽管下面的示例只使用 int 数组，但结构体内部拥有其他结构体数组并无不可。

在本示例中，我们将模拟人们入住酒店。每个入住的人都会被分配第一个可用房间。一个很好的练习是为此示例添加一个退房函数。

在本示例中，我们将使用数组来存储房间。1 表示房间可用，0 表示房间已满。（如果需要，可以轻松切换此约定。）此外，我们将保留一个变量，用于存储酒店结构体中当前可用的房间数量。请注意，程序可以使用多个 hotel 变量，但本程序只使用一个。

### Hotel Example

以下是程序：

```c
#include <stdio.h>

#define SIZE 10

struct hotel {
	int rooms[SIZE];
	int available;
};

void init_hotel(struct hotel *h);
void get_room(struct hotel *h);
int find_room(struct hotel *h);

int main() {
	struct hotel plaza;
	int ans;
	init_hotel(&plaza);

	printf("Would you like to check out a room?(y=1,n=0)\n");
	scanf("%d", &ans);

	while (ans == 1) {
		get_room(&plaza);
		printf("Would you like to check out a room?(y=1,n=0)\n");
		scanf("%d", &ans);
	}

	return 0;
}

void init_hotel(struct hotel *h) {
	int i;
	for (i=0;i<SIZE;i++)
	    h->rooms[i] = 1;
	h->available = SIZE;
}

void get_room(struct hotel *h) {
    int room_no;
    room_no = find_room(h);
    if (room_no == -1)
        printf("Sorry, we are full.\n");
    else {
        printf("You will stay in %d.\n", room_no);
        h->available--;
        h->rooms[room_no] = 0;
    }
}

int find_room(struct hotel *h) {
    int i;
    for (i=0; i<SIZE; i++) {
        if (h->rooms[i] == 1)
            return i;
    }
    return -1;
}
```

### Hotel Example Trace Through

在程序开始时（在声明变量 plaza 之后），我们的图示如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_456_0.png)





当 init 被调用时，请注意结构体是按引用传递的。因此，在 init 结束前的图景如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_457_0.png)

init 结束后，假设用户输入 1。然后我们调用 get_room 函数。以下是该函数中第二行代码之前的图景：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_457_1.png)

在这第二行代码中，get_room 调用 find_room。该函数第一行代码之后的图景如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_457_2.png)

很明显，在此示例中 find_room 将返回 0，以指示房间 0 可用。当它返回到 get_room 时，图景如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_457_3.png)

由于此返回值不是 -1，代码指示我们执行以下操作：

```
printf("You will stay in %d.\n", room_no);
h->available -= 1;
h->rooms[room_no] = 0;
```

注意带箭头的指针 h 的用法。这将正确修改 main 中变量 plaza 的内容，因此在运行这三行代码后，我们的图景如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_458_0.png)

这应该相当清楚地勾勒出每个函数的工作。也就是说，按引用传递允许每个函数访问 main 中的同一结构体，并根据需要进行必要的更改。访问结构体和数组部分的语法规则是一致的，只需按正确顺序应用即可。

## 16.5 结构体嵌套结构体

### 简介

由于结构体由多个组件组成，想象其中一些组件本身也可能是结构体，这并不牵强！例如，如果我们有一个 school 结构体，它可能包含一个 classroom 结构体数组和一个 student 结构体数组。在以下示例中，我们将在先前介绍的结构体块基础上进行扩展。

一般来说，在结构体嵌套结构体的情况下访问组件的规则，与原始规则所规定的完全相同。你始终使用点号来访问结构体的组件，并使用箭头通过指向该结构体的指针来访问结构体的组件。将结构体作为参数传递的所有规则保持不变。

```
struct doll, struct toys
```

对于本示例，以下两个结构体将添加到我们先前的结构体块中：

```
struct doll {
    char name[20];
    double price;
};
```

```
struct toys {
    struct block rubix;
    struct doll barbie;
};
```

这里的基本思想是，我们有一个名为 doll 的不同结构体，用于存储另一种类型的玩具。最终，一个 toys 结构体包含一个 block 和一个 doll。

### 玩具示例

我们将添加以下用于打印和设置 doll 的函数：

```
void setup_doll(struct doll *d) {
    printf("Enter name and cost of the doll.\n");
    scanf("%s%lf", (d->name), &(d->price));
}
```

```
void print_doll(struct doll d) {
    printf("Name %s, Price: %lf\n", d.name, d.price);
}
```

这些应该与 setup_block 和 print_block 类似。

现在，让我们来看看两个作用于 toys 结构体的新函数：

```
void init(struct toys *t) {
    setup_block(&t->rubix);
    setup_doll(&t->barbie);
}
```

```
void print_all(struct toys t) {
    print_block(t.rubix);
    print_doll(t.barbie);
}
```

这两个函数都接收一个 toys 结构体变量——一个按引用传递，另一个按值传递。请注意，这些函数并非亲自完成所有工作，而是基本上将工作外包给其他函数。仿佛我们有操作 block 和 doll 的函数，而操作 toys 的函数只是调用这些函数。这种层次结构很典型，各种函数在不同级别工作。低级函数执行直接工作，而其他级别的函数主要调用较低级别的其他函数。此外，将函数与结构体关联的概念正是面向对象编程语言所做的。虽然这超出了本课程的范围，但这在编程中是一个非常常见的概念。

### 玩具跟踪示例

以下是我们将跟踪的利用 toys 结构体的 main 函数：

```
int main() {
    struct toys mine;
    init(mine);
    print_all(mine);
    return 0;
}
```

以下是第二行代码开始时的图景，此时实际参数已复制到形式参数中：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_460_0.png)

现在，init 中的第一行调用 setup_block，将 t 内部 rubix 的内存地址作为实际参数。相应的图景是：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_460_1.png)

我们之前已经见过 setup_block 的运作情况。无论用户输入什么，都会填充 b 指向的 block。mine 内部的 doll 也会发生同样的情况。当 init 完成时，以下是图景（填入了用户可能输入的信息）：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_461_0.png)

当我们调用 print_all 时，由于 toys 结构体按值传递，我们的图景如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_461_1.png)

![](img/bbbd8c71a6bd5bba7787e429c04163d6_461_2.png)

同样，print_all 调用 print_block 并按值传递 t.rubix，结果如下图所示：

| main | print_all | print_block |
|------|-----------|-------------|
| mine | t | b |
| rubix | rubix | rubix |
| 数字 5 | 数字 5 | 数字 5 |
| 字母 T | 字母 T | 字母 T |
| 颜色紫色 | 颜色紫色 | 颜色紫色 |
| barbie | barbie | |
| 姓名 sandra | 姓名 sandra | |
| 价格 11.95 | 价格 11.95 | |

请注意，由于按值传递，在三个独立函数中，在同一时间点上，原始 block 实际上有三个副本。相比之下，当使用按引用传递时，每个函数只是持有一个指向同一原始结构体的指针。从此，print_block 打印出关于 block 的信息。然后，调用 print_doll。会制作一个 doll 的副本并将其打印。然后 print_all 结束，整个程序结束。

在研究本示例时，请仔细注意何时使用点号、何时使用箭头、何时使用取地址符以及何时不使用。这些细节将揭示，所有这些符号的用法均与所介绍的原始规则集保持一致。

## 16.6 练习程序

这些问题的示例解答将在 2013 年初之前包含在以下网站中：

```
http://www.cs.ucf.edu/~dmarring/ucf/transparency/cop3223/book/
```

1) 调整酒店程序，使结构体存储每个房间住宿的人数。在询问团体入住时，询问团体中有多少人，并将团体中的所有人安排在下一个可用房间中。添加一个计算酒店中客人总数的函数，并在菜单中添加一个选项以打印当前客人总数。

2) 调整 #1 中的程序，使每个房间都有容量。（你可以将这些设置为你认为合适的任何值。）现在，当团体入住时，你必须将他们安排在一个容量足以容纳整个团体的单个房间中。如果不存在这样的房间，该团体无法在酒店住宿。

3) 创建一个 card 结构体，用于存储标准扑克牌的花色和点数。然后，创建一个大小为 52 的 card 结构体数组，并用每种扑克牌各一张填充该数组。创建一个适当的打印函数来打印单张扑克牌，并让你的程序打印出一整副扑克牌。

4) 在 #3 的程序基础上，创建第二个结构体，用于存储最多 52 张牌的集合。该结构体应包含一个大小为 52 的数组和一个整数，用于跟踪集合中实际有多少张牌。创建用于向该结构体添加和删除牌的函数。编写一个 main 函数来测试这些函数。

5) 在 #4 的程序基础上，编写一个按顺序适当填充一整副牌的函数，并编写第二个函数来洗牌一副已填充的牌。通过依次调用这两个函数，然后打印出整副牌来测试你的程序。

6) 在 #5 的程序基础上，编写一个黑杰克程序，允许发牌员从一副完整的牌开始，并从牌中分别向两名玩家各发两张随机牌。为简化游戏，A 牌始终算作 11 点。继续询问每个用户是否想要再要一张牌，并在他们说不之前继续发牌。让用户 1 先拿完所有额外牌，然后用户 2 开始拿他的。报告游戏的获胜者。

7) 修改 #6 的程序，使得当用户持有 A 牌时，除非这样做会导致他们爆牌，否则自动将其计为 11 点。在后一种情况下，将该 A 牌设为 1 点。也就是说，对于所有持有 A 牌的用户，尝试给他们最大的小于或等于 21 的分数。如果即使所有 A 牌都计为 1 点也无法做到，则该用户将爆牌。

8) 创建一个 money 结构体，用于存储美元金额和美分金额，两者均为整数。编写函数以便于金钱交易，例如添加和减去两个 money 结构体。通过编写适当的 main 函数来测试这些函数。

9) 创建一个结构体，用于存储职业篮球运动员的信息。使用一个基于得分、篮板、助攻、盖帽和抢断的计分系统来“评分”篮球运动员。从文本文件读取数据，然后按分数总和对球员进行排序。一种可能的计分方案如下：每个得分值 1 分，每个篮板和助攻各值 2 分，每个盖帽和抢断各值 5 分。将排序后的球员输出写入文件。自行设计文件格式等。





10) 编写一个程序，使用本章第一节中的 employee 结构体。从文件中读取关于多个员工的数据到一个 struct employee 数组中。按小时工资率从大到小排序数据。如果两个员工的工资率完全相同，则按姓氏字母顺序排序。如果员工的姓氏相同，则按名字打破平局。没有两个员工会有相同的名和姓。输入文件格式如下：

输入文件的第一行将包含一个单个正整数 n（n < 100），存储员工数量。接下来的 n 行将采用以下格式：

```
FIRST LAST ID PAY
```

其中 FIRST 是员工的名，仅由大写字母组成，LAST 是员工的姓，仅由大写字母组成，ID 是介于 1000000 和 9999999 之间的整数，PAY 是员工的小时工资率，一个介于 7.00 和 300.00 之间的双精度浮点数。

### 示例输入文件

```
5
Ben Johnson 1234567 9.99
Anna Smith 2222222 10.35
Jennifer Smith 3213213 9.99
Adam Johnson 1234568 9.99
Jason Delaney 3333333 20.00
```

### 示例输出文件

```
Jason Delaney 3333333 20.00
Anna Smith 2222222 10.35
Adam Johnson 1234568 9.99
Ben Johnson 1234567 9.99
Jennifer Smith 3213213 9.99
```

# 链表

## 17.1 动态内存分配

### 静态分配内存与动态分配内存

目前为止我们定义的所有变量都是静态分配的。这意味着在编译时，在程序运行之前，我们可以准确预测每个函数的内存需求。

然而，我们可能会遇到使这不可能的程序要求。想象编写一个读取未知数量学生记录的程序。在这种情况下，能够根据运行时的条件分配内存将非常好。例如，每次输入一个新学生时，当时为学生分配内存。

使用静态分配内存时，变量的生命周期和所占空间是预先确定的。变量的内存在声明时精确分配，一旦离开变量的作用域，其内存就会被回收。变量的作用域简单来说就是它有效的范围。这仅仅是从声明处直到与其声明前最近的左花括号匹配的右花括号为止。

考虑下面提供的函数：

```
void sort(int array[], int length) { // line 1
    // line 2
    int i; // line 3
    for (i = length-1; i >= 0; i--) { // line 4
        int j; // line 5
        for (j = 0; j < i; j++) { // line 6
            if (array[j] > array[j+1]) { // line 7
                int temp = array[j]; // line 8
                array[j] = array[j+1]; // line 9
                array[j+1] = temp; // line 10
            } // line 11
        } // line 12
    } // line 13
} // line 14
```

array 和 length 的作用域是整个函数。i 的作用域是从第 3 行到第 14 行。j 的作用域是从第 5 行到第 13 行。temp 的作用域是从第 8 行到第 11 行。

然而，我们可能希望在函数内分配一些内存，并使其在函数作用域之外可访问，或者至少在上述右花括号之外可访问。C 允许我们使用动态分配内存来做到这一点。问题是，由于内存不会自动回收，程序员的工作是告诉计算机她不再需要使用该内存的确切时间，以及何时可以“释放”该内存。

### malloc 函数

C 中有多个动态分配内存的函数，但我们用于链表的唯一函数是 malloc，它代表“内存分配”。以下是函数原型：

```
void *malloc(size_t size);
```

该函数分配 size 字节的内存，并返回指向内存中该内存位置的指针。它返回 void* 是因为 malloc 可用于为任何类型的信息分配内存。预期用户将 malloc 的返回值强制转换为适当的类型。（注意：如果 malloc 返回 NULL，这意味着它无法找到请求的内存量。由于计算机有大量内存，除非程序在执行过程中请求大量内存，否则这种情况很少发生。）

例如，如果我们想为单个整数动态分配内存，可以这样做：

```
int * ptrX = (int *)malloc(sizeof(int));
```

sizeof 函数接受一个类型或变量，并返回存储该类型或变量所需的字节数。在不同系统上，int 可能需要不同的存储空间。因此，以这种方式指定整数的大小比直接写 4 更安全，4 目前是大多数系统上 int 使用的字节数。

上述语句的效果如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_468_0.png)

正如我们在按引用传递参数中看到的，ptrX 不会得到一个存储整数的框，而只是具有指向存储整数的内存位置的能力。

我们将 malloc 的返回值强制转换为 int*，因为我们将把 malloc 的返回值赋给的指针的类型是 int*。这表明刚刚分配的内存中将存储一个整数。虽然这个强制转换并不关键，但包含它是良好的编程实践。大多数编译器会生成警告，指出在没有强制转换的情况下对 void 指针进行了赋值。

现在，这个整数变量没有显式名称（这是动态分配内存与静态分配内存之间的另一个区别），将继续存在，直到我们指定释放其内存。

### free 函数

当程序员不再需要使用曾经动态分配的内存时，他可以通过指向该内存的指针将其释放。用于释放内存的指针不必与用于分配内存的指针相同。以下是释放前面示例中刚刚分配的内存的语句：

```
free(ptrX);
```

每个 malloc 应该与匹配的 free 调用配对。以下是一个简短示例，说明内存可以由不同的指针分配和释放：

```
int* ptrX = (int *)malloc(sizeof(int)); // line 1
int* ptrY = ptrX; // line 2
*ptrY = 13; // line 3
ptrX = (int *)malloc(sizeof(int)); // line 4
*ptrX = 17; // line 5
free(ptrY); // line 6
ptrY = ptrX; // line 7
*ptrY = 6; // line 8
free(ptrY); // line 9
```

第 1 行后的图片如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_469_0.png)

现在，第 2 行后：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_469_1.png)

第 3 行后：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_469_2.png)

第 4 行后（注意 ptrX 指向新分配的内存）：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_469_3.png)

第 5 行后：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_470_0.png)

假设，出于任何原因，此时我们不再需要访问 ptrY 指向的值。第 6 行后我们的图片如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_470_1.png)

第 7 行后：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_470_2.png)

第 8 行后（注意我们可以使用 ptrX 或 ptrY 来更改动态分配的 int 中的值）：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_470_3.png)

第 9 行后，两个指针都不再指向任何东西。注意每个 malloc 都对应一个 free，尽管两个 malloc 都是通过 ptrX 完成的，而两个 free 都是通过 ptrY 完成的。

## 17.2 链表：定义

### 动机

为了存储许多数据，我们使用了数组。然而，数组的局限性在于其大小需要事先知道。有时，程序可能需要处理的数据量高度可变。（例如，我们可能读取少至 10 条记录，或多至 200,000 条。）在这种情况下，一个


可能希望在读取或处理项目时分配内存，而不是一次性分配大量内存。

链表允许用户在只为新数据分配内存的同时，轻松地将单个数据添加到现有数据中。这样，就不会浪费大量内存。然而，要实现这个想法，每个数据都与一个指针耦合，该指针指向下一个数据的位置。在我们的示例中，存储链表单个节点的结构将有两个组件：一个整数和一个指向下一个节点的指针。如果用户想在每个节点中存储更多数据，可以使用更复杂的结构体来创建链表。

以下是整数链表的可视化表示：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_471_0.png)

最后一个带有 'X' 的框表示指向空的指针。在 C 语言中，我们称其为 NULL。如果指针未设置为 NULL，虽然它可能没有指向任何特定的东西，但它可能并未指向 NULL。因此，只有当我们显式地将其设置为 NULL 时，才能假设指针指向 NULL。（这类似于除非我们显式设置，否则不能假设整数变量设置为 0。）这一点非常重要，因为程序员通常通过检查指针是否指向 NULL 来判断指针是否指向有意义的内容。忘记将应该为 NULL 的指针设置为 NULL 会因此产生严重后果。

## 结构体定义

以下是用于存储上述链表单个节点的结构体定义：

```
struct node {
    int value;
    struct node* next;
};
```

请注意，该指针指向另一个结构体节点，因此其类型必须是 struct node*（而不是 int* 或其他类型）。其次，请注意，用于存储链表的节点的指针组件传统上命名为 next，尽管这当然不是强制要求。

通常情况下，我们永远不会声明 struct node 类型的普通变量。相反，我们会使用一些 struct node* 类型的变量来指向列表中的节点。如果我们想创建新节点，就必须使用 malloc。如果没有创建新节点，那么就不需要为 malloc 使用 *。当我们不再需要某个节点时，可以将其释放。

## 17.3 链表：函数

### 打印链表中的所有项

与其研究如何构建列表，不如先专注于编写一些操作链表的函数。对于任何数据结构，可以编写的最基本函数类型就是遍历整个结构并打印出其中存储的每个值。我们将分两种方式探讨如何对链表完成此任务：

- 1) 从定义链表的函数内部打印值
- 2) 从被调用的独立函数中打印值

在以下代码片段中，我们使用一个辅助指针 help_ptr 来“遍历列表，以免丢失列表的头部。”

```
struct node *help_ptr;
help_ptr = my_list;

while (help_ptr != NULL) {
    printf("%d ", help_ptr->value);
    help_ptr = help_ptr->next;
}
```

在代码开始时，help_ptr 和 my_list 都指向同一个位置：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_472_0.png)

但是，在打印出 3 之后，我们使用以下语句将 help_ptr 移动到下一个节点：

```
help_ptr = help_ptr->next;
```

这是将指针移动到链表下一项的标准语句。现在，我们的图示如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_472_1.png)

如图所示，由于 help_ptr 仍不为 NULL，循环继续，我们打印 1。最后，help 指针移动到列表中的最后一个节点：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_473_0.png)

即使在这张图中，help_ptr 也不为 NULL，因此 while 循环继续并打印 7。如果我们查看 help_ptr->next 的框，会发现它存储的是 NULL，因此，当我们最后一次移动 help_ptr 时，它将指向 NULL，循环将在打印 3、1 和 7 后终止。

现在，让我们看看一个打印链表中所有值的函数：

```
void print(struct node *front) {
    while (front != NULL) {
        printf("%d ", front->value);
        front = front->next;
    }
    printf("\n");
}
```

这段代码似乎违反了不丢失列表头部的原则。但是，请记住，调用此函数的函数（可能是 main）持有列表头部的副本。让我们看一个场景：my_list 是 main 中的变量，它指向我们在前面示例中使用的列表。现在，想象来自 main 的函数调用：

```
print(my_list);
```

以下是函数开始运行前（在形式参数设置后）的一切情况图示：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_473_1.png)

基本上，当我们将 my_list 传递给 print 函数时，front（因为它是指针）将指向与 my_list 相同的位置。在 print 中 front 移动时，main 中的 my_list 保持不动，因为 print 函数无法更改 my_list 的指向。在 print 中移动 front 没问题，因为我们没有理由再次从 print 访问列表的头部。

### 在链表中查找值

既然我们已经了解了何时以及如何需要辅助指针，就可以查看操作链表的函数了。考虑在未排序链表中查找特定值的任务。这个任务与打印类似，因为我们希望遍历（逐一查看）列表中的每个节点恰好一次。与打印每个节点不同，我们只需检查该节点中存储的值是否等于我们要查找的值。

以下是该函数：

```
int search(struct node *front, int target) {
    while (front != NULL) {
        if (front->value == target)
            return 1;
        front = front->next;
    }
    return 0;
}
```

我们将打印替换为一个 if 语句，用于检查当前节点中存储的值是否等于我们要查找的目标值。如果两者相等，则无需做其他事情，可以立即返回 1 以指示目标值存储在链表中。如果我们遍历了整个链表却始终未找到该值，则可以得出结论：该值不在列表中，并返回 0。

再次强调，由于此函数将从其他位置调用，而调用它的函数会存储指向列表头部的指针，因此在此函数中无需使用临时指针。我们移动指针 front 是可以的。

### 判断列表是否按数值排序

让我们开发一个函数，它接收指向链表头部的指针，并确定列表中的项目是否按从小到大的顺序排列。顺便提一下，我们知道长度为 0 和 1 的列表自动处于有序状态，因此在做其他任何事情之前，我们应该先处理这些情况下的返回值。事实上，NULL 指针错误（当我们尝试通过指针访问结构体的组件，而该指针未指向结构体时发生）非常常见，因此防范它们很重要。最好的方法是在函数开头始终检查长度为 0 或 1 的列表这些特殊情况。

如果我们指向列表头部的指针是 front，那么函数开头的样子如下：

```
if (front == NULL || front->next == NULL)
    return 1; // To indicate that the list is in order.
```

一旦越过函数的这部分，我们就保证列表中至少有两个节点。我们的策略如下：

- 1) 存储一个“前一项”。
- 2) 遍历列表，查看当前项是否小于前一项。
- 3) 如果是，我们立即知道列表无序，并可以返回 0 以指示这一点。
- 4) 否则，将前一项的值重置为当前项。
- 5) 如果我们遍历了整个列表而未发现任何问题，则列表是有序的。

以下是代码：

```
int inorder(struct node *front) {
    // Lists of size 0 or 1 are automatically in order.
    if (front == NULL || front->next == NULL)
        return 1;

    // Set up the previous value.
    int previous = front->data;

    // Set up front to start at the second node.
    front = front->next;

    // Go through the whole list.
    while (front != NULL) {
        // Found a pair that is out of order, return false!
        if (front->data < previous)
            return 0;

        // Update previous and then front.
        previous = front->data;
        front = front->next;
    }

    // If no discrepancy was found, the list was sorted.
    return 1;
}




## 17.4 链表：插入

为了构建链表，我们必须能够将项目插入到现有链表中。通常，列表最初为空，并向其中插入值。为了使初始插入正常工作，重要的是将初始列表设置为 NULL，因为这是我们检测空列表的方式。此外，始终显式地将列表的最后一个节点设置为 NULL 也很重要，因为我们将使用该 NULL 值来检查是否到达了列表的末尾。

### 向头部插入

在某些链表中，项目的存储顺序无关紧要。在这种情况下，插入操作最高效的做法是将项目插入到列表的前面，因为不需要遍历到现有列表的末尾来插入项目。将项目插入到现有链表前面所需的时间是常数。也就是说，它不取决于现有列表的大小。无论现有列表有多长，我们的代码都会执行相同数量的步骤。

我们的策略如下：

- 1) 创建一个新节点以插入到列表中，用于存储我们想要插入的项目。将使用 malloc 来创建这个新节点。
- 2) 将所需值存储到这个新节点中。
- 3) 通过更改新节点的 next 指针，将这个新节点连接到现有列表的前面。
- 4) 由于我们正在编写一个函数来执行此任务，并且该函数无法更改调用函数中的指针，因此我们必须返回生成的链表的新头部。调用 insert 的函数必须存储这个返回值。（这将在稍后说明。）

首先，让我们查看此函数的代码：

```
struct node* insert_front(struct node *front, int num) {
    struct node *temp;

    // Create the new node.
    temp = (struct node*)malloc(sizeof(struct node));

    // Store the new data in this node.
    temp->data = num;

// Link this new node to the original list.
temp->next = front;

// Return the new head of the list.
return temp;
}
```

从字面上看，我们策略中的列表与此函数中的四行实质性代码之间存在一一对应关系。

让我们跟踪一下此函数从 main 函数调用的一个示例。

让我们假设在 main 中我们创建了一个指向名为 my_list 的链表前面的指针，并且 my_list 指向一个包含三个值 3、1 和 7 的列表，如我们之前的示例所示。从这个位置来看，考虑来自 main 的以下函数调用：

```
my_list = insert_front(my_list, 4);
```

在函数调用之前，图片如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_477_0.png)

函数调用后立即，我们的图片将如下所示：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_477_1.png)

在 malloc 行之后，我们有：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_477_2.png)

以下两行代码会产生此图片：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_478_0.png)

此时，我们将 temp 返回到 main。从那里，main 重新分配 my_list 以指向函数期间 temp 所指向的内容。当此赋值完成时，insert_front 中的所有变量都已消失，但动态分配的内存（存储 4 的节点）仍然存在，main 中的最终图片如下所示：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_478_1.png)

因此，函数完成后，我们已将所需项目插入到原始列表的前面。如果原始列表为空，请注意此函数仍然有效，因为在函数调用之前 my_list 将指向 NULL。考虑 main 中的以下代码行：

```
struct node* my_list = NULL;
my_list = insert_front(my_list, 7);
```

在函数中运行代码行 temp->next = front; 后，图片如下所示：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_478_2.png)

关键在于，当 insert_front 完成时，由于 my_list 最初为 NULL，现在存储 7 的节点的 next 组件将为 NULL。从这个示例中，我们可以清楚地看到多次调用此函数将如何构建列表。

### 按顺序插入

将项目插入到链表前面的机制已经讨论过了。现在，我们必须利用这些信息来创建一个按顺序将项目插入到链表中的函数。关键思想是，我们需要使用一个辅助指针（iter）来遍历我们的列表。特别是，我们需要该辅助指针最终位于我们想要插入新节点的节点之前。考虑下面的示例，我们正在将存储 7 的节点插入到显示的列表中：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_479_0.png)

请注意，最终，我们需要将 5 的 next 指针移动到 temp。如果 iter 指向 9，我们将无法访问 5 的 next 指针，因此这正是我们希望 iter 指向的位置。

从这一点开始，我们需要做两个更改：

- (1) 使 temp 的 next 指向 9（即 iter->next）
- (2) 使 iter 的 next 指向 7（即 temp）

处理 (1) 的代码行是

```
temp->next = iter->next;
```

![](img/bbbd8c71a6bd5bba7787e429c04163d6_479_1.png)

现在，让我们看看 (2) 的效果：

```
iter->next = temp;
```

![](img/bbbd8c71a6bd5bba7787e429c04163d6_480_0.png)

现在我们已经解决了这个问题，唯一要处理的问题是如何将 iter 移动到正确的位置。由于它需要移动到“前一个位置”，我们需要在选择移动 iter 之前实际查看 iter->next->data。假设我们的列表不是 NULL，以下代码将有效：

```
iter = front;
while (iter->next != NULL && iter->next->value < num)
    iter = iter->next;
```

请注意这里短路求值的关键用法。特别是，如果 iter->next 是 NULL，我们永远不会求值 iter->next->value。如果我们要插入的值大于列表中的所有值，那么 iter 将简单地指向 front 指向的列表中的最后一个值。

现在我们已经了解了所有这些具体细节，我们可以将这些想法与之前关于将项目插入列表前面的想法相结合，来创建一个按顺序将项目插入链表的函数。以下是该函数任务的分解：

- (1) 创建一个新节点以存储要插入的项目。
- (2) 处理向空列表插入的情况。（在这里，我们必须返回指向列表新前面的指针。）
- (3) 处理将项目插入为列表第一个元素的情况。（在这种情况下，我们也必须返回指向列表新前面的指针。）

如果我们已经越过了这一点，我们知道我们必须将新项目插入到列表中间（或末尾）的某个位置。以下是这些步骤：

- (4) 将我们的 iter 指针移动到我们要插入的节点的前一个节点。
- (5) 将要插入的节点连接到列表。
- (6) 将 iter 指针连接到要插入的节点。
- (7) 返回列表的原始前面。

```
struct node* insert_inorder(struct node *front, int num) {
    struct node *temp;
    struct node *iter;

    // Create the new node.
    temp = (struct node*)malloc(sizeof(struct node));
    temp->data = num;
    temp->next = NULL;

    // Take care of case inserting into an empty list.
    if (front == NULL)
        return temp;

    if (num < front->value) {
        temp->next = front;
        return temp;
    }

    // Start iter at the front of the linked list.
    iter = front;

    // Use front to iterate to the right spot to insert temp.
    while (iter->next != NULL && iter->next->value < num)
        iter = iter->next;

    // Patch temp to rest of the list.
    temp->next = iter->next;

    // Patch temp fully into the list by linking to it.
    iter->next = temp;

    // Return a pointer to the front of the list.
    return front;
}
```

## 17.5 链表：删除

在本章的开头部分，我们了解到每个 malloc 都应该有一个相应的 free。因此，最终，一旦使用完链表，列表中每个节点的内存都应该被释放。此外，在链表的生命周期中，想要从列表中删除一些节点是完全合理的。想象将电话簿存储在链表中。随着时间的推移，一些新朋友的



信息将被添加，而其他人的信息将被删除。在本节中，我们将学习如何删除链表的头节点，以及如何删除存储特定值的节点。

## 删除头节点

起初，删除链表头节点的任务似乎微不足道地简单。为什么不直接释放第一个节点呢？问题是，如果我们释放了第一个节点的内存，我们通往第二个节点的唯一链接就没了！我们意识到，在释放第一个节点的内存之前，必须保存一个指向列表中第二个节点的指针。其次，就像上一节中展示的两个插入函数一样，我们的函数必须返回指向列表新头节点的指针。如果我们尝试删除空列表的头节点，我们的函数应该什么都不做并返回 NULL。

因此，我们在函数中必须采取的步骤如下：

- 1) 处理空列表的情况。
- 2) 保存一个指向列表中第二个节点的指针。（如果不存在，则该指针将指向 NULL。）
- 3) 释放列表中第一个节点的内存。
- 4) 返回指向列表新头节点的指针。

函数的代码如下：

```
struct node* delete_front(struct node* front) {
    if (front == NULL)
        return NULL;

    // Stores the return value.
    struct node* newfront = front->next;

    // Free the memory for the first node in the list.
    free(front);

    // Return the new front of the list.
    return newfront;
}
```

让我们跟踪该函数在包含值 4、2 和 9 的列表上的运行情况。

在函数调用之前，让 main 中的内存图如下所示：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_483_0.png)

考虑来自 main 的以下函数调用：

```
my_list = delete_front(my_list);
```

调用完成后，我们的图如下所示：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_483_1.png)

由于 front 不是 NULL，我们继续创建变量 newfront 并按如下方式赋值：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_483_2.png)

free 产生以下效果：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_483_3.png)

front 所指向的内存被释放，包括列表中旧第一个节点的指针，并且 front 不一定指向任何特定内容。请注意，my_list 没有移动，但它所指向的位置不再保证存储链表节点。

最后，我们返回 newfront。根据所示的函数调用，my_list 被重新赋值以指向 newfront 所指向的位置，结果如下图所示：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_484_0.png)

通过其他示例进行类似的练习应该能证明该函数在所有情况下都能正常工作。

## 删除特定值

在大多数从链表中删除值的实际场景中，要删除的项目的值是给定的，且该项目可能不在列表的头部。既然我们已经知道如何从列表头部删除项目，让我们讨论如何删除列表中间或末尾的项目。很明显，需要一个辅助指针。起初，似乎将辅助指针迭代到要删除的项目所在位置是合理的。考虑一个包含 3、7、8 和 6 的列表，我们想要删除 8。如果我们将辅助指针 (iter) 迭代到存储 8 的节点，我们的图如下所示：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_484_1.png)

这里的问题是，我们希望存储 7 的节点的 next 指针指向存储 6 的节点，但我们无法访问这个指针。因此，我们绝对不能迭代到要删除的节点，而应该迭代到它的前一个节点：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_484_2.png)

请注意，插入的一组步骤也是以这种方式开始。从这里开始，为了删除值为 8 的节点，我们需要执行以下操作：

- 1) 创建一个指针指向值为 8 的节点。
- 2) 使存储 7 的节点的 next 指针指向存储 6 的节点。
- 3) 通过步骤 1 中创建的指针释放存储 8 的节点。

在代码中，这些步骤如下：

```
struct node* temp = iter->next;
iter->next = temp->next;
free(temp);
```

这完成了列表转换，剩下的唯一步骤是返回列表的头节点。

将所有内容结合起来，我们得出了以下 delete 函数：

```
struct node* delete(struct node* front, int num) {
    if (front == NULL)
        return NULL;

    // Delete the first value.
    if (num == front->value) {
        struct node* newfront = front->next;
        free(front);
        return newfront;
    }

    // Place iter pointer right before node to delete.
    struct node* iter = front;
    while (iter->next != NULL && iter->next->value != num)
        iter = iter->next;

    // Double check that there's a node to delete and do so.
    if (iter->next != NULL) {
        struct node* temp = iter->next;
        iter->next = temp->next;
        free(temp);
    }

    // Here we have maintained the same front.
    return front;
}
```

让我们通过以下示例跟踪这段代码：

考虑一个存储 3、6、4 和 12 的列表，我们打算删除 12。让 my_list 指向 main 中的链表。让函数调用如下所示：

```
my_list = delete(my_list, 12);
```

在函数调用之前，我们有以下图示：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_486_0.png)

函数调用开始后立即，我们有以下图示：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_486_1.png)

由于 front 不是 NULL 且它所指向的节点不存储 12，我们设置指针 iter：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_486_2.png)

在 while 循环的第一次迭代中，我们将列表中的第二个项目 6 与 12 进行比较。看到它们不相等，我们推进 iter。接下来，我们将 4 与 12 进行比较。再次看到它们不相等，我们将再次推进 iter。

在这个时间点，我们的图如下所示：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_487_0.png)

现在，当我们将 iter->next->data 与 num 进行比较时，我们看到它们相等并退出 while 循环。接下来，我们检查 iter->next 是否为 NULL。它不是。这意味着 iter 所指向节点之后的节点确实存在并且应该被删除。我们进入 if 语句并设置指针 temp：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_487_1.png)

此时，请注意 temp->next 是 NULL。因此，iter->next 将在下一行被设置为 NULL：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_487_2.png)

最后，我们释放 temp 所指向的节点并返回 front。函数调用完成后，结果如下图所示：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_488_0.png)

## 17.6 练习程序

这些问题的示例解答将于 2013 年初在以下网站上提供：

http://www.cs.ucf.edu/~dmarino/ucf/transparency/cop3223/book/

对于本节中的所有问题，请使用以下 struct 来表示链表中的一个节点：

```
struct node {
    int value;
    struct node* next;
};
```

- 1) 编写一个函数，接收指向链表头节点的指针并返回链表中值的数量。函数原型如下所示：

  ```c
  int num_nodes(struct node* front);
  ```

- 2) 编写一个函数，接收指向链表头节点的指针并返回链表中值的总和。函数原型如下所示：

  ```c
  int sum_nodes(struct node* front);
  ```

- 3) 编写一个函数，接收指向链表头节点的指针并返回列表中每隔一个值的总和，从第一个值开始。确保你的函数不会发生任何 NULL 指针错误。函数原型如下所示：

  ```c
  int sum_every_other_node(struct node* front);
  ```

- 4) 编写一个函数，接收指向链表头节点的指针并返回链表中能被 7 整除的值的总和。函数原型如下所示：

  ```c
  int sum_nodes_div7(struct node* front);
  ```





- 5) 编写一个函数，该函数接受指向链表头部的指针，将列表的第一个节点移动到列表末尾，并返回指向列表新头部的指针。如果列表包含零个或一个元素，则无需进行任何更改，并应返回原始头部。函数原型如下：

```
struct node* front_to_back(struct node* front);
```

- 6) 编写一个函数，该函数接受指向链表头部的指针，将列表的最后一个节点移动到列表头部，并返回指向列表新头部的指针。如果列表包含零个或一个元素，则无需进行任何更改，并应返回原始头部。函数原型如下：

```
struct node* back_to_front(struct node* front);
```

- 7) 编写一个函数，该函数接受指向链表头部的指针和一个整数，创建一个存储该整数的节点并将其插入到给定链表的末尾，返回指向结果列表头部的指针。函数原型如下：

```
struct node* insert_back(struct node* front);
```

- 8) 编写一个函数，该函数接受指向链表头部的指针并删除列表中的第一个节点，返回指向列表其余部分的指针。如果原始列表为空，则不执行任何操作并返回 NULL。函数原型如下：

```
struct node* delete_front(struct node* front);
```

- 9) 编写一个函数，该函数接受指向链表头部的指针并删除列表中的最后一个节点，返回指向列表头部的指针。如果原始列表为空，则不执行任何操作并返回 NULL。函数原型如下：

```
struct node* delete_last(struct node* front);
```

- 10) 编写一个函数，该函数接受指向两个按递增数值顺序存储的链表的指针，并打印出两个列表共有的值。函数原型如下：

```
struct node* print_common_vals(struct node* lista,
struct node* listb);
```

![](img/bbbd8c71a6bd5bba7787e429c04163d6_493_0.png)

www.pearsonlearningsolutions.com

## PEARSON

## 始终学习

ISBN-13: 978-1-256-92763-1
ISBN-10: 1-256-92763-5
90000 >

