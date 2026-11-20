

## STEP 5

按 F5 保存代码并执行。在 Shell 中输入一个四个字母的单词开始，你应该会收到返回消息，表明该单词是四个字母。现在再次按 F5 并重新运行程序，但这次输入一个五个字母的单词。Shell 将显示它不是一个四个字母的单词。

![](img/e4c13757d4e90165bf028d9da386af01_40_0.png)

## STEP 6

现在扩展代码以包含另一个条件。最终，它可能会变得相当复杂。我们已添加针对三个字母单词的条件：

```
word=input("Please enter a four-letter word: ")
word_length=len(word)
if word_length == 4:
    print (word, "is a four-letter word. Well done.")
elif word_length == 3:
    print (word, "is a three-letter word. Try again.")
else:
    print (word, "is not a four-letter word.")
```

![](img/e4c13757d4e90165bf028d9da386af01_40_1.png)

## LOOPS

循环在外观上与条件语句非常相似，但在操作上有些不同。循环会多次运行相同的代码块，通常在条件的支持下进行。

## STEP 1

让我们从一个简单的 While 语句开始。与 IF 类似，它会检查某事是否为 TRUE，然后运行缩进的代码：

```
x = 1
while x < 10:
    print (x)
    x = x + 1
```

![](img/e4c13757d4e90165bf028d9da386af01_40_2.png)

## STEP 3

For 循环是另一个示例。For 用于遍历一系列数据，通常是存储在方括号内的变量列表。例如：

```
words=["Cat", "Dog", "Unicorn"]
for word in words:
    print (word)
```

![](img/e4c13757d4e90165bf028d9da386af01_40_3.png)

## STEP 2

if 和 while 的区别在于，当 while 到达缩进代码的末尾时，它会返回并检查语句是否仍为 true。在我们的示例中，x 小于 10。每次循环时，它打印 x 的当前值，然后将该值加一。当 x 最终等于 10 时，它停止。

![](img/e4c13757d4e90165bf028d9da386af01_40_4.png)

## STEP 4

For 循环也可以在倒计时示例中使用 range 函数：

```
for x in range (1, 10):
    print (x)
```

这里不需要 x=x+1 部分，因为 range 函数会在使用的第一个和最后一个数字之间创建一个列表。

![](img/e4c13757d4e90165bf028d9da386af01_40_5.png)

## Python Modules

我们之前提到过模块，（Math 模块）但由于模块是充分利用 Python 的重要组成部分，因此值得花更多时间来了解它们。在此示例中，我们使用的是 Python 3 的 Windows 版本。

### MASTERING MODULES

将模块视为导入到 Python 代码中的扩展，以增强和扩展其功能。有无数个模块可用，正如我们所见，你甚至可以制作自己的模块。

### STEP 1

虽然 Python 内置的函数很好，但功能有限。然而，使用模块可以让我们制作更复杂的程序。如您所知，模块是被导入的 Python 脚本，例如 import math。

![](img/e4c13757d4e90165bf028d9da386af01_41_0.png)

### STEP 3

结果是在 IDLE Shell 中出现错误，因为 Pygame 模块在 Python 中未被识别或未安装。要安装模块，我们可以使用 PIP（Pip Installs Packages）。关闭 IDLE Shell 并进入命令提示符或 Terminal 会话。在提升的管理员命令提示符中，输入：

```
pip install pygame
```

![](img/e4c13757d4e90165bf028d9da386af01_41_1.png)

### STEP 2

某些模块，尤其是在 Raspberry Pi 上，默认包含，Math 模块就是一个典型的示例。遗憾的是，其他模块并不总是可用。在非 Pi 平台上，一个很好的示例是 Pygame 模块，它包含许多有助于创建游戏的函数。尝试：import pygame。

![](img/e4c13757d4e90165bf028d9da386af01_41_2.png)

### STEP 4

PIP 安装需要提升的权限，因为它在不同位置安装组件。Windows 用户可以通过开始按钮搜索 CMD，右键单击结果，然后单击以管理员身份运行。Linux 和 Mac 用户可以使用 Sudo 命令，例如 sudo pip install package。

![](img/e4c13757d4e90165bf028d9da386af01_41_3.png)

### STEP 5

关闭命令提示符或 Terminal 并重新启动 IDLE Shell。当您现在输入 `import pygame` 时，模块将无任何问题导入到代码中。您会发现，从互联网下载或复制的大多数代码都会包含一个模块，主流的、独特的，这些通常是执行错误的来源，因为它们缺失。

![](img/e4c13757d4e90165bf028d9da386af01_42_0.png)

### STEP 8

您可以在代码中导入多个模块。要扩展我们的示例，请使用：`import random` `import math` `for i in range(5):` `print(random.randint(1, 25))` `print(math.pi)`

![](img/e4c13757d4e90165bf028d9da386af01_42_1.png)

### STEP 6

模块包含在您自己的代码中实现特定结果所需的额外代码，正如我们之前实验过的那样。例如：`import random` 导入随机数生成器模块的代码。然后您可以使用此模块创建类似：`for i in range(10):` `print(random.randint(1, 25))` 的内容。

![](img/e4c13757d4e90165bf028d9da386af01_42_2.png)

### STEP 9

结果是一串随机数，后跟从 Math 模块函数(math.pi) 提取的 Pi 值。您还可以使用 from 和 import 命令从模块中提取某些函数，例如：`from random import randint` `for i in range(5):` `print(randint(1, 25))`

![](img/e4c13757d4e90165bf028d9da386af01_42_3.png)

### STEP 7

保存并执行此代码后，将显示 1 到 25 之间的十个随机数。您可以调整代码以显示更多或更少的数字，并从更大或更小的范围内显示。例如：`import random` `for i in range(25):` `print(random.randint(1, 100))`

![](img/e4c13757d4e90165bf028d9da386af01_42_4.png)

### STEP 10

这有助于创建更精简的编程方法。您也可以使用 import module*，它将导入命名模块中定义的所有内容。然而，这通常被视为资源浪费，但它确实有效。最后，模块可以作为别名导入：`import math as m` `print(m.pi)` 当然，添加注释有助于告诉其他人正在发生什么。

![](img/e4c13757d4e90165bf028d9da386af01_42_5.png)

## Working with Data

![](img/e4c13757d4e90165bf028d9da386af01_43_0.png)

> "软件开发中最重要的单一方面是清楚你正在尝试构建什么。"
> 
> – Bjarne Stroustrup（C++ 的开发者和创建者）

数据就是一切。有了它，您可以按照自己的要求显示、控制、添加、删除、创建和操作 Python。在接下来的页面中，我们将探讨如何创建列表、元组、字典和多维列表，以及如何使用它们来打造激动人心且有用的程序。

此外，您将学习如何使用日期和时间函数、向系统中的文件写入数据，甚至创建图形用户界面，这将把您的编程技能提升到新水平，并带来新的项目构思。

- 46 列表
- 48 元组
- 50 字典
- 52 拆分和连接字符串
- 54 格式化字符串
- 56 日期和时间
- 58 打开文件
- 60 写入文件
- 62 异常
- 64 Python 图形

![](img/e4c13757d4e90165bf028d9da386af01_44_0.png)

## Lists

列表是您在 Python 中会遇到的最常见的数据结构类型之一。列表只是一组项目（或者如果您愿意，称为数据），可以整体访问，也可以单独访问（如果需要）。

![](img/e4c13757d4e90165bf028d9da386af01_45_0.png)

### WORKING WITH LISTS

### STEP 1

列表是一系列称为项目的数据值。您创建列表名称，后跟等号，然后是方括号和用逗号分隔的项目；请注意，字符串使用引号：

```
numbers = [1, 4, 7, 21, 98, 156]
mythical_creatures = ["Unicorn", "Balrog", "Vampire", "Dragon", "Minotaur"]
```

![](img/e4c13757d4e90165bf028d9da386af01_45_1.png)

### STEP 3

您还可以通过在项目编号前使用减号来访问或索引列表中的最后一个项目 [-1]，或倒数第二个项目 [-2]，依此类推。尝试引用列表中不存在的项目，例如 [10]，将返回错误：

```
numbers[-1]
mythical_creatures[-4]
```

![](img/e4c13757d4e90165bf028d9da386af01_45_2.png)

### STEP 2

定义列表后，您可以通过引用其名称后跟一个数字来调用每个项目。列表将第一个项目条目作为 0，后跟 1、2、3，依此类推。例如：

```
numbers
```

要调用列表的全部内容。

```
numbers[3]
```

要调用列表中从零开始的第三个项目（在此例中为 21）。

![](img/e4c13757d4e90165bf028d9da386af01_45_3.png)

### STEP 4

切片与索引类似，但您可以通过用冒号分隔项目编号来检索列表中的多个项目。例如：

```
numbers[1:3]
```

将输出 4 和 7，即项目编号 1 和 2。请注意，返回的值不包括第二个索引位置（即 numbers[1:3] 不会返回 4、7 和 21）。

![](img/e4c13757d4e90165bf028d9da386af01_45_4.png)

