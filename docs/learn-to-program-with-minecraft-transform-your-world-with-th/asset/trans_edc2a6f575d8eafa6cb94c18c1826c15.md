

```
# Add the for loop here
# Call the function here
```

## 清单 10-3：创建支柱的函数

setPillar() 函数用于创建支柱。它接受四个参数：x、y 和 z 坐标以及支柱高度。要完成程序，请添加一个调用 setPillar() 函数的 for 循环。我们希望创建一排 20 个支柱，每个支柱相隔 5 个方块。为此，请使用带有三个参数的 range() 函数来确定将创建多少个支柱以及它们之间的间距。通过将 for 循环变量中存储的值添加到 setPillar() 函数调用中的 x 或 z 变量，可以使每个支柱保持相等的距离。图 10-3 显示了一些支柱。

![](img/2b5b059d88b6dd261650731fcdce517a_225_0.png)

图 10-3：一排璀璨的支柱

## 任务 #58：金字塔

延续使用 for 循环构建酷炫事物的主题，让我们来建造一个金字塔。金字塔由许多层组成。底层最宽，顶层——即尖顶——最窄。每一层都是一个方块正方形。我们将制作一个每层都窄两个方块的金字塔。例如，如果底层宽七个方块，下一层就宽五个方块，然后是三个方块，最后顶层宽一个方块。

清单 10-4 创建一个金字塔。将其复制到名为 pyramid.py 的新文件中，并保存在 forLoops 文件夹里。

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()
block = 24 # sandstone
① height = 10
② levels = range(height)
pos = mc.player.getTilePos()
③ x, y, z = pos.x + height, pos.y, pos.z
④ for level in levels:
⑤     mc.setBlocks(x - level, y, z - level, x + level, y, z + level, block)
y += 1
```

## 清单 10-4：一个倒置的金字塔程序

虽然清单 10-4 创建了一个金字塔，但它包含一个你需要修复的小错误！我们将金字塔的高度存储在 height 变量 ① 中。你可以将 height 变量的值更改为任何你想要的值。levels 变量使用 range() 函数创建一个列表，该列表包含金字塔每一层的一个项目 ②。当我们设置 x、y 和 z 变量时，height 变量会被添加到玩家的 x 坐标 ③。如果不这样做，当金字塔建成时，玩家将被困在金字塔中心。

for 循环遍历 levels 列表中的每一层 ④。创建金字塔每一层的代码行使用 level 变量来计算它创建的每个方块正方形的宽度 ⑤。每个金字塔层的宽度和长度始终是 level 变量大小的两倍。

还记得我之前提到的那个错误吗？运行程序看看问题出在哪里。金字塔是倒置的！

要修复这个问题并让金字塔正立起来，你需要对 levels 变量使用 reversed() 函数来创建一个随时间变小的列表。或者你可以耍点小聪明，使用负值调用 range() 函数。

图 10-4 显示了完成的金字塔。

![](img/2b5b059d88b6dd261650731fcdce517a_226_0.png)

图 10-4：一座宏伟的金字塔

### 遍历字典

你也可以使用 for 循环来遍历字典。当使用 for 循环处理字典时，语法与处理列表的 for 循环相同；但是，循环只会遍历字典的键。

例如，以下代码在每次循环迭代时打印循环变量。在这种情况下，它打印字典中每个项目的键：

```
inventory = {'gems': 5, 'potions': 2, 'boxes': 1}

for key in inventory:
    print(key)
```

此代码打印以下内容：

```
gems
potions
boxes
```

要打印字典中每个项目关联的值，你需要使用 dictionary[key] 语法。以下是修改代码以同时打印每个项目的值和键的方法：

```
inventory = {'gems': 5, 'potions': 2, 'boxes': 1}

for key in inventory:
    print(key + ' + ' + str(inventory[key]))
```

此示例现在打印以下内容：

```
gems 5
potions 2
boxes 1
```

请注意，此输出比字典本身更易读。通过使用循环输出字典的值，你可以更好地控制信息的显示方式。

### 任务 #59：记分板

回顾任务 #54（第 192 页）中的 swordHitsScore.py 游戏。该游戏记录了玩家在一分钟内击中的方块数量。分数连同玩家姓名一起存储在字典中。虽然程序运行良好，但程序末尾的记分板并未以非常易读的格式输出分数和姓名。它只是打印了一个没有任何格式的字典。

为了改进程序，在此任务中，你将修改 swordHitsScore.py，使其以易读的格式输出记分板字典。为此，你将使用一个 for 循环。

打开你的 swordHitsScore.py 程序（它应该在 lists 文件夹中），并将其另存为 forLoops 文件夹中的 scoreboard.py。在程序中，找到并删除这一行：

```
print(scoreboard)
```

用一个 for 循环替换这一行，该循环打印每个玩家的姓名和分数。这些值存储在 scoreboard 字典中：每个玩家的姓名是字典中的键，他们的分数是键的值。

图 10-5 显示了更新后的输出。

![](img/2b5b059d88b6dd261650731fcdce517a_228_0.png)

图 10-5：程序的输出现在更易读。

## FOR-ELSE 循环

你也可以将 else 语句与 for 循环一起使用。当将 else 与 for 循环一起使用时，它会在 for 循环到达列表末尾后执行。如果 for 循环没有到达列表末尾，else 语句将不会执行。

例如，以下是一段打印三明治配料然后使用 else 语句的代码：

```
sandwich = ["Bread", "Butter", "Tuna", "Lettuce", "Mayonnaise", "Bread"]
for ingredient in sandwich:
    print(ingredient)
else:
    print("This is the end of the sandwich.")
```

运行此代码时，它打印以下内容：

- 面包
- 黄油
- 金枪鱼
- 生菜
- 蛋黄酱
- 面包
这是三明治的结尾。

你可能认为这段代码与编写以下内容完全相同：

```
for ingredient in sandwich:
    print(ingredient)
print("This is the end of the sandwich.")
```

没错，确实如此。这两段代码做的事情是一样的。那么，将 else 与 for 循环一起使用有什么意义呢？嗯，当与 break 语句一起使用时，else 语句的行为会有所不同。我们接下来看看。

## 中断 FOR-ELSE 循环

使用 break 语句退出 for 循环是防止 else 语句执行的一种方法。

以下示例在 if 语句中包含一个 break 语句。如果当前项目是 "Mayonnaise"，循环将中断：

```
sandwich = ["Bread", "Butter", "Tuna", "Lettuce", "Mayonnaise", "Bread"]

for ingredient in sandwich:
    if ingredient == "Mayonnaise":
        print("I don't like mayonnaise on my sandwich.")
        break
    else:
        print(ingredient)

else:
    print("This is the end of the sandwich.")
```

你能预测输出结果吗？在运行此代码之前先思考一下，然后运行代码看看会发生什么。

## 任务 #60：钻石勘探者

有时当我和朋友一起玩 Minecraft 时，他们不让我使用 Python 程序来生成钻石方块。但我仍然需要钻石来制作盔甲、工具和建造钻石城堡。直挖下去寻找钻石虽然容易，但并不总能找到。

为了节省时间，我编写了一个程序来检查我正下方是否有钻石矿石。该程序获取我当前的位置，然后使用 for 循环逐个检查我下方的方块，看它们是否是钻石矿石。如果找到钻石矿石，程序会告知矿石的深度；如果未找到钻石矿石，程序会在聊天中发布一条消息，说明我下方没有钻石矿石。

创建一个新程序，并将其保存为 forLoops 文件夹中的 diamondSurvey.py。

使用 for 循环，每次迭代时将 y 变量的值更改为 -1。总共，循环应重复 50 次以检查 50 个方块的深度。每次迭代时，使用 if 语句检查该位置的方块是否是钻石矿石（方块 ID 56）。如果是钻石矿石方块，则在聊天中发布消息说明该方块在玩家下方多远，并中断循环。如果未找到钻石矿石方块，请在 for 循环中使用 else 语句发布一条消息，说明玩家正下方没有钻石矿石方块。

图 10-6 显示了正常工作的程序。

![](img/2b5b059d88b6dd261650731fcdce517a_230_0.png)

图 10-6：看起来我下方四个方块处有一个钻石矿石方块。是时候开始挖掘了！

**奖励目标：那些山里有金子**

修改 diamondSurvey.py 程序，使其也查找其他矿石方块，例如铁矿石或金矿石。

## 嵌套 FOR 循环和多维列表

在你的程序中，出于各种原因，你可以一起使用多个列表。可以在列表中包含列表，这称为多维列表。在本节中，我们将使用二维（2D）和三维（3D）列表在 Minecraft 中构建结构。

