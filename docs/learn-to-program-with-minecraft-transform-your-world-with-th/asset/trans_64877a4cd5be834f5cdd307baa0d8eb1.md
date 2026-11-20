

from mcpi.minecraft import Minecraft
mc = Minecraft.create()

import time

pos = mc.player.getTilePos()
x = pos.x + 1
y = pos.y
z = pos.z

# Add 10 glass blocks (ID 20) to this empty list
blocks = [ ]
barBlock = 22 # Lapis lazuli

count = 0
while count < len(blocks):
    mc.setBlock(x, y, z, blocks[0])
    mc.setBlock(x, y + 1, z, blocks[1])
    mc.setBlock(x, y + 2, z, blocks[2])
    # Add setblock() for the remaining blocks in the list

    count += 1

# Delete the last block in the list

# Insert a lapis lazuli block at the first position in the list

time.sleep(2)

清单 9-2：用于制作进度条的不完整代码

要完成清单 9-2 中的程序，你需要执行以下操作：

- 1. 在空的 blocks 列表（位置 1）中添加 10 个玻璃方块（ID 20）。
- 2. 使用 setBlock() 函数将列表中的全部 10 个方块（位置 2）设置到游戏世界中。前三个方块已为你设置好。
- 3. 编写一条语句，删除列表中的最后一个方块（索引位置 9）（位置 3）。请记住，你使用 del 关键字从列表中删除一个项目。
- 4. 在列表开头插入一个新的青金石方块（位置 4）。使用带 barBlock 变量的 insert() 函数在索引位置 0 插入一个新的青金石方块。

代码中包含注释，以帮助你找到需要执行这些任务的位置。

## 附加目标：再次上下移动

目前，progressBar.py 中的进度条只能向上计数，并在满时停止。你能想出如何让进度条向相反方向倒计数吗？

## 将字符串视为列表

字符串可以像列表一样处理，因为字符串也是一种数据序列。你可以使用索引访问字符串中的单个字符；但是，你不能使用 append 或 insert 函数更改每个索引位置的字符，因为字符串是不可变的。这意味着它们无法被更改。

以下代码将打印字符串 "Grape" 中的第二个字母：

```
>>> flavor = "Grape"
>>> print(flavor[1])
r
```

这表明你可以像访问列表中的项目一样访问字符串的部分。例如，你可以访问某人名和姓的首字母来打印他们的首字母缩写：

```
>>> firstName = "lyra"
>>> lastName = "jones"
>>> initials = firstName[0] + " " + lastName[0]
>>> print(initials)
l j
```

通过使用索引位置访问字符串部分而获得的新字符串 "l j" 称为子字符串。请注意，字符串的索引也从零开始计数！

## 元组

元组是一种不可变的列表类型。但与其他列表一样，它们是任何变量类型的项目序列。元组使用圆括号而不是方括号，并使用逗号分隔项目。

例如，假设一个国家唯一的奥运选手，来自一个资金不足的训练项目，记录了他们跳远的若干距离（以米为单位）：

```
>>> distance = (5.17, 5.20, 4.56, 53.64, 9.58, 6.41, 2.20)
```

如果运动员只跳了一次，你也可以创建一个只有一个值的元组。要编写只有一个值的元组，你仍然必须包含一个逗号：

```
>>> distance = (5.17,)
```

在定义元组时，圆括号是可选的，因此你可以通过在值之间放置逗号来定义元组，如下所示：

```
>>> distance = 5.17, 5.20, 4.56, 53.64, 9.58, 6.41, 2.20
```

要访问元组的值，请使用与常规列表相同的方括号表示法。让我们将 distance 元组中索引 1 的值赋给变量 jump：

```
>>> jump = distance[1]
>>> print(jump)
5.20
```

列表和元组的主要区别在于元组是不可变的：你无法更改其内容。你不能在元组末尾追加项目、插入项目、删除项目或更新任何值。当你的程序不需要更改元组中项目的值时，你会使用元组而不是列表。

## 使用元组设置变量

元组的一个有用特性是，你可以使用它们同时设置多个变量。这可以节省空间，并使相关变量聚集在一起。

通常，你会像引用列表一样引用元组，即使用单个变量名：

```
measurements = 6, 30
```

然而，假设我们想将值存储在两个变量中而不是一个。这样做的语法并不复杂。你用逗号分隔变量名，然后使用等号，然后在等号的另一侧写出元组。每个元组值将分配给相应位置的变量。让我们来看一下。

在此示例中，两个变量 width 和 height 分别被设置为值 6 和 30：

```
width, height = 6, 30
```

现在我们有两个变量。一个名为 width，值为 6，另一个名为 height，值为 30。而且我们只用一行代码就完成了！

## 任务 #49：滑行

使用元组设置变量是节省程序空间的快速简便方法。它还可用于在程序的一个位置一起设置相关变量。例如，在整本书中，你使用过类似这样的代码来设置 x、y 和 z 变量的值：

```
x = 10
y = 11
z = 12
```

相反，你可以使用元组在一行中设置所有这些值：

```
x, y, z = 10, 11, 12
```

接下来，你将运用你新学到的编码能力！你的任务是创建一个程序，让玩家在游戏世界中以小步随机移动，看起来像是在冰上滑行。我为你在清单 9-3 中启动了程序；有些部分缺失，你需要完成它们。

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

import random
import time

1 # Get the player's position
2 # Set the x, y, and z variables on the same line using a tuple

while True:
    3 x += random.uniform(-0.2, 0.2)
    # Change the z variable by a random float
    4 z +=
    5 y = mc.getHeight(x, z)

    mc.player.setPos(x, y, z)
    time.sleep(0.1)
```

清单 9-3：让玩家在地图上滑行的代码开头

将清单 9-3 复制到一个新文件，并将其保存为起始文件夹中的 sliding.py。要完成程序，你需要获取玩家的起始位置 1 并设置 x、y 和 z 变量的值 2。使用元组来设置这些变量。该程序还使用 uniform() 函数（位置 3），它类似于 randint() 函数（参见第 62 页“Playing with Random Numbers”），但返回随机浮点数而不是整数值。在循环中使用 uniform() 函数更改 z 变量的值（位置 4）。这已经为 x 变量完成（位置 5）。

图 9-3 显示我的玩家在我的游戏中缓慢滑行。

![](img/2b5b059d88b6dd261650731fcdce517a_200_0.png)

![](img/2b5b059d88b6dd261650731fcdce517a_200_1.png)

图 9-3：在我的花园里缓慢向后滑行

## 附加目标：滑动方块

sliding.py 程序让玩家在游戏中随机滑行。你能想出如何修改程序，使方块滑动吗？

## 返回元组

Python 的一些内置函数返回元组。当你定义自己的函数时，它们也可以将结果作为元组返回。要做到这一点，你在 return 关键字后面放置一个元组。例如，让我们创建一个将日期转换为元组的函数。我们将日期作为字符串参数传递，函数将在元组中返回年、月、日。以下是代码：

```
def getDateTuple(dateString):
    year = int(dateString[0:4])
    month = int(dateString[5:7])
    day = int(dateString[8:10])
    return year, month, day
```

当我们调用函数并将其作为字符串传递日期时，它将按该顺序返回一个包含年、月、日的元组：

```
>>> getDateTuple("1997-09-27")
(1997, 9, 27)
```

当我们调用函数时，我们可以随意存储返回的元组。此代码将每个值存储在单独的变量中：

```
year, month, day = getDateTuple("1997-09-27")
```

现在我们可以快速将日期字符串转换为单独的变量。在我作为软件开发人员的工作中，我经常使用非常类似的代码。

## 列表的其他有用特性

你可以用列表完成许多其他任务。本节解释了如何查找列表长度、如何从列表中随机选择一个项目，以及如何使用 if 语句检查某个值是否在列表中。

### 列表长度

len() 函数是查找 Python 中任何列表长度的快速方法。当列表用作参数时，该函数返回列表中的项目数。让我们看看它的实际效果：

```
>>> noodleSoup = ["water", "soy sauce", "spring onions", "noodles", "beef", "vegetables"]
>>> print(len(noodleSoup))
6
```

虽然 Python 从零开始计算索引，但它使用常规计数数字来计算列表中有多少个项目。此列表中的最高索引是 5，但 Python 知道总共有 6 个项目！

