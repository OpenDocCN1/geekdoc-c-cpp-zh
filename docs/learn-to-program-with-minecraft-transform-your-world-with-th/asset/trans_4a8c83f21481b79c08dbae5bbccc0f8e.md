

![](img/2b5b059d88b6dd261650731fcdce517a_174_0.png)

图 8-2: 地下的三个美味西瓜

修改代码，通过六次调用你的函数来总共放置六个方块。创建一个新文件并将其保存为 functions 文件夹中的 melon_function.py。将清单 8-2 复制到你的文件中，并重构代码以使用函数。调用新函数 makeMelon()。

### 奖励目标：脚下的方块

向你的 makeMelon() 函数添加参数，以控制方块类型、休眠时间或玩家下方的距离。

## 使用文档字符串进行注释

在 Python 代码中使用注释是解释代码功能的一种方法。当 Python 运行程序时，它会忽略注释中的所有内容，因此注释不会影响代码的运行方式。注释的主要目的是向可能查看或使用你的代码的其他人解释你的代码应该做什么。注释对你未来的自己也是有用的提醒。

因为函数应该是可重用的，所以解释其用途是有意义的。为了为我们的函数编写说明，我们将使用称为文档字符串（docstring）的长说明。文档字符串是放置在函数开头的多行注释，用于解释其用途。

以下示例中的 duplicateString() 函数带有一个解释其任务的文档字符串：

```
def duplicateString(stringToDbl):
    """ Prints a string twice on the same line.
    stringToDbl argument should be a string """
    print(stringToDbl * 2)
```

文档字符串应位于函数的第一行。文档字符串以一组三个引号（“””）开始和结束，可以根据需要跨多行编写。

## 参数中的换行

为了使长参数列表对程序员来说更易读，Python 允许你将参数分布在多行上。例如，此程序中的函数调用将其参数分成多行以提高可读性：

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

pos = mc.player.getPos()
width = 10
height = 12
length = 13
block = 103
mc.setBlocks(pos.x, pos.y, pos.z,
             pos.x + width, pos.y + height, pos.z + length, block)
```

参数中的换行在以下情况特别有用：当你想对参数使用数学运算符时，当你使用长变量名作为参数时，或者当你需要向函数提供多个参数时。

## 函数返回值

函数有两种类型：返回值的函数和不返回值的函数。到目前为止，你创建的函数都不返回值。让我们来看看那些会返回值的函数。

从函数返回值非常有用，因为它允许函数处理数据，然后将值返回到程序的主体中。例如，假设你卖饼干。为了计算每块饼干的售价以获得足够利润，你会在制作饼干所付的金额上加上两枚金币，然后将总和乘以 10。通过使用返回值的函数，你可以编写此计算并在 Python 中重复使用它。

创建自己的函数时，可以使用 return 关键字从函数返回值。例如，以下是计算饼干售价的代码：

```
def calculateCookiePrice(cost):
    price = cost + 2
    price = price * 10
    return price
```

要返回值，只需编写 return 后跟你想要的值，在此例中即 price。要使用返回值的函数，请在期望值的位置调用它。例如，要设置 priceOfCookie 变量，请调用 calculateCookiePrice() 函数并输入成本，例如 6：

```
priceOfCookie = calculateCookiePrice(6) # Value will be 80
```

你可以使用返回值的函数来设置变量的值，并且可以在任何期望放置值的地方使用它们，甚至可以作为另一个函数的参数。

不返回值的函数不能用于设置变量的值。让我们快速看看区别。

因为以下函数返回值，所以它可以在任何可以使用值的地方使用，例如设置变量，甚至作为另一个函数调用中的参数：

```
def numberOfChickens():
    return 5

coop = numberOfChickens()
print(numberOfChickens())
```

运行此代码以查看其输出。你可以将函数的结果视为值，甚至可以对其进行数学运算。这里我将 4 加到返回值上，并将其存储在名为 extraChickens 的变量中：

```
extraChickens = 4 + numberOfChickens() # Value of 9
```

但是，以下函数没有 return 语句，这意味着你不能将其用作值的替代。你所能做的就是调用函数：

```
def chickenNoise():
    print("Cluck")

chickenNoise()
```

在文本编辑器中编写此代码并运行它会打印“Cluck”，尽管它不能用于其他语句，因为它不向程序返回值。例如，我可以尝试将函数与字符串连接，如下所示：

```
multipleNoises = chickenNoise() + ", Bork"
```

如果我运行此程序，我会得到以下错误消息：

```
Traceback (most recent call last):
  File "pyshell#39", line 1, in <module>
    multipleNoises = chickenNoise() + ", Bork"
TypeError: unsupported operand type(s) for +: 'function' and 'str'
```

此错误意味着你无法将此函数与字符串组合，因为该函数不返回值。但是，如果我将代码更改为返回值而不是仅打印它：

```
def chickenNoise():
    return "Cluck"

multipleNoises = chickenNoise() + ", Bork"
print(multipleNoises)
```

该文件将运行并显示以下输出：

```
Cluck, Bork
```

请记住此区别。在需要时记得包含 return 语句，在函数不需要返回值时则排除它。你对函数越熟练，就越容易决定是否希望函数返回值。

## 任务 #43：方块 ID 提醒

因为 Minecraft 有太多方块，很难记住所有方块 ID。我总是记得西瓜（103）和空气（0）的值，但会忘记其他值，所以我喜欢用西瓜建造房子！

为了让记忆更容易，我希望你为我创建一个返回不同方块值的程序。你的程序应该有许多帮助我记住方块 ID 的函数。每个函数的名称应与它返回值的方块名称相同。例如，清单 8-3 有一个名为 melon() 的函数，用于返回西瓜方块的值（103）。

```
def melon():
    """ Returns the value of the melon block """
    return 103
```

清单 8-3：帮助我记住方块 ID 的程序的开头

在 IDLE 中创建一个新文件并将其保存为 functions 文件夹中的 blockids.py。将清单 8-3 复制到文件中，并添加返回以下方块值的函数（参见第 285 页的“方块 ID 速查表”）：

- 水
- 羊毛
- 岩浆
- TNT
- 花
- 钻石方块

添加函数后，通过调用函数来创建方块以测试它们。因为你的新函数返回方块的值，所以你可以使用它们来设置变量的值，然后传递给 setBlock() 函数。以下代码可帮助你入门：

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

# Functions go here

block = melon()
pos = mc.player.getTilePos()
mc.setBlock(pos.x, pos.y, pos.z, block)
```

图 8-3 显示了带有 melon() 函数测试的完成程序的结果。请注意，任何方块的放置都已硬编码到此程序中；它将始终在你当前位置放置一个方块。

![](img/2b5b059d88b6dd261650731fcdce517a_178_0.png)

图 8-3：现在我不必再记住方块类型了，全都要归功于这个方便的函数。

要放置钻石方块、TNT 或任何其他类型的方块，你首先需要定义返回所需方块值的函数。然后，你需要在代码中调用该函数，就像我在本示例中调用 melon() 函数一样。

### 奖励目标：更多方块

为你想要的任何其他方块类型添加额外函数。

