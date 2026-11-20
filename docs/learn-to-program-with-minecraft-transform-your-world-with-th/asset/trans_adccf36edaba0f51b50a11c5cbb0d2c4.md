

## 使用 * 导入所有函数

你也可以导入模块中的所有函数，这样每次使用时就不需要在函数名前加上模块名和点号了。你只需在 import 语句末尾输入星号（*），如下所示：

```
from pickle import *
locations = {'John': 'Forest', 'Phillipa': 'Mountains', 'Pete': 'City'}
secretfile = open('secretfile', 'wb')
dump(locations, secretfile)
locations = load(secretfile)
print(locations['Phillipa'])
```

因为这段代码使用星号①导入了模块中的所有函数，所以在调用 dump() ② 和 load() ③ 函数时不需要使用点号。

*选项* 非常方便，但也有风险！如果你同时使用多个模块，两个模块可能会有相同的函数名。出现这种情况时，Python 会感到困惑，你可能会遇到错误。因此，在使用许多模块时，最好避免使用 *选项*，而只导入你需要使用的函数。

## 为模块起个绰号

有时你会想给模块重命名，因为它的名字太长，你想在程序中使用更短的名字。或者，你想改变模块的名字以便更容易记住。或者，也许你想改变它的名字，因为该模块与另一个模块同名，你想避免冲突。

你可以在 import 语句中使用 as 子句为模块赋予一个别名——一个绰号。例如，这段代码导入 pickle 模块并将其重命名为 p：

```
import pickle as p
```

现在，每次你想使用 pickle 模块时，都可以在程序中写 p 而不是 pickle。下面是实际应用的示例：

```
p.dump(locations, secretfile)
```

注意，这里使用的是 p.dump() 而不是 pickle.dump()。这样可以节省时间，因为你不需要一直输入 pickle！

## 任务 #65：保存建筑

在 Minecraft 中，建造东西是我最喜欢的部分。我花了几个小时建造房屋、城堡、村庄和许多其他东西。但当我搬到地图的另一部分或不同的世界时，我不得不把我的作品留在身后。我相信你也不得不放弃过一些很棒的作品。

如果你能保存自己的建筑，并在搬到不同世界时把它们带走，那该多酷？好吧，使用 pickle 和 Python API，你可以做到！

在此任务中，你将开发两个程序，用于在 Minecraft 游戏中保存和加载建筑。一个程序用于存储建筑，另一个用于加载建筑。这两个程序都基于第 10 章（第 225 页）的 duplicateArea.py。

### 第一部分：保存建筑

第一个程序将把建筑保存到文件中。清单 11-3 包含复制建筑的代码。将清单复制到 IDLE 中的一个文件，并将其保存为 files 文件夹中的 saveStructure.py。

saveStructure.py

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

import pickle

def sortPair(val1, val2):
    if val1 > val2:
        return val2, val1
    else:
        return val1, val2

def copyStructure(x1, y1, z1, x2, y2, z2):
    x1, x2 = sortPair(x1, x2)
    y1, y2 = sortPair(y1, y2)
    z1, z2 = sortPair(z1, z2)

    width = x2 - x1
    height = y2 - y1
    length = z2 - z1

    structure = []

    print("Please wait..." )

    # Copy the structure
    for row in range(height):
        structure.append([])
        for column in range(width):
            structure[row].append([])
    for depth in range(length):
        block = mc.getBlock(x1 + column, y1 + row, z1 + depth)
        structure[row][column].append(block)

    return structure
```

```
# Get the position of the first corner
input("Move to the first position and press ENTER in this window")
pos1 = mc.player.getTilePos()

x1 = pos1.x
y1 = pos1.y
z1 = pos1.z

# Get the position of the second corner
input("Move to the opposite corner and press ENTER in this window")
pos2 = mc.player.getTilePos()

x2 = pos2.x
y2 = pos2.y
z2 = pos2.z

structure = copyStructure(x1, y1, z1, x2, y2, z2)

# Store the structure in a file
```

清单 11-3：将建筑存储到文件中的不完整代码

copyStructure() 函数将游戏中的一个区域复制到一组三维列表中①。它接受两组坐标作为参数。与 duplicateArea.py 相比，我在 copyStructure() 函数中做了一点小改动。我使用了 getBlockWithData() 函数而不是 getBlock() 函数②。getBlockWithData() 函数不仅获取某个坐标处方块的 ID，还会获取方块的状态。这对于楼梯等方块很有用，因为楼梯的方向存储在方块状态中。当复制结构时，楼梯和其他朝向特定方向的方块将以正确的方向建造。

我加入了一些巧妙的代码，让你可以使用玩家的位置来设置要复制的建筑的坐标。运行程序时，它会要求你移动到结构的第一个角，然后在 Python shell 中按 ENTER ③。程序使用玩家的位置来获取建筑的第一组坐标。接下来，它要求你移动到结构的对角并做同样的操作④。这样一来，你只需站在想要开始复制建筑的位置，而无需编写坐标或将它们硬编码到程序中。

这些坐标变量的值在⑤被传递给函数 copyStructure()。返回值存储在名为 structure 的变量中。

要收集代码，你需要使用 pickle 打开一个新文件。将新文件命名为“pickleFile”。然后编写代码将建筑存储到文件中。方法是使用 pickle 模块将 structure 变量的值写入文件⑥。

图 11-3 显示了我在 Minecraft 世界中建造的一座塔。

![](img/2b5b059d88b6dd261650731fcdce517a_266_0.png)

图 11-3：我想要复制的塔

使用 saveStructure.py 复制塔时，我移动到一个角并在 IDLE 中按 ENTER（图 11-4）。

![](img/2b5b059d88b6dd261650731fcdce517a_266_1.png)

图 11-4：站在塔的一个角旁边

然后我飞到塔的对角，并在 IDLE 中第二次按 ENTER（图 11-5）。

![](img/2b5b059d88b6dd261650731fcdce517a_267_0.png)

图 11-5：飞到塔的对角

按照相同的步骤使用 saveStructure.py 保存你自己的一个建筑。接下来，我们将完成过程的另一半，将保存的建筑加载到游戏中。

### 第二部分：加载建筑

第二个程序需要从文件（由 saveStructure.py 创建的名为 pickleFile.py 的文件）中将建筑加载到游戏中。清单 11-4 包含来自 duplicateArea.py 程序（第 225 页）的代码，用于放置存储在列表中的建筑。将清单复制到 IDLE 中的一个文件，并将其保存为 files 文件夹中的 loadStructure.py。

loadStructure.py

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

import pickle

def buildStructure(x, y, z, structure):
    xStart = x
    zStart = z
    for row in structure:
        for column in row:
            for block in column:
                mc.setBlock(x, y, z, block.id, block.data)
                z += 1
            z = zStart
            y += 1
        x = xStart
```

```
# Open and load the structure file
structure =
pos = mc.player.getTilePos()
x = pos.x
y = pos.y
z = pos.z
buildStructure(x, y, z, structure)
```

清单 11-4：完成后，此程序将从文件构建一个建筑。

buildStructure() 函数➊完成了此程序中的大部分工作。它使用四个参数在游戏中构建结构：x、y 和 z 坐标以及存储在三维列表中的结构。

导入 pickle 模块，以便将结构加载到程序中，然后在➋将其存储在 structure 变量中。使用 open() 函数，打开你保存结构的 pickleFile 文件。然后使用 pickle 的 load() 函数将其加载到 structure 变量中。加载结构后，使用 pickle 的 close() 函数关闭 pickleFile。

清单 11-4 中还包含一些代码，用于获取玩家的位置，以在➌作为结构的起始位置。

加载结构并设置坐标后，将结构连同一个位置在➍传递给 buildStructure() 函数，它将构建保存的结构。

图 11-6 展示了程序的实际运行情况。我之前保存的建筑已被加载到游戏中，并在新位置重建。亲自试试吧——现在你有能力随身携带你的作品，无论走到哪里！

![](img/2b5b059d88b6dd261650731fcdce517a_268_0.png)

图 11-6：看，这是我塔的复制品！

但是，如果你创建了一个整个村庄并想把它带走怎么办？你可以使用 pickle 将每个建筑保存在单独的文件中，但这不太方便。pickle 模块非常适合保存单个建筑，但不太适合保存一堆建筑。这时就该轮到 shelf 模块出场了。让我们接下来看看。

