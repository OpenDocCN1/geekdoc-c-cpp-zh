

## 任务 #31：限制传送位置

还记得你在第 2 章中创建的传送程序吗？它叫做 teleport.py。在这个任务中，你将使用范围检查和 if 语句来限制玩家可以传送到的位置。如果你在树莓派上使用 Minecraft，游戏世界之外有一些不存在的地方，但你的程序仍然会让你传送到那里。如果你使用的是 Minecraft 桌面版，你的世界要大得多，因此你没有树莓派版游戏中相同的限制，但这个程序仍然很有用。例如，你可以在捉迷藏游戏中使用它来限制玩家可以藏匿的区域。

清单 6-6 应该从用户输入中获取 x、y 和 z 坐标，并将玩家传送到该位置。但程序不完整。

```python
from mcpi.minecraft import Minecraft
mc = Minecraft.create()
valid = True

x = int(input("Enter x: "))
y = int(input("Enter y: "))
z = int(input("Enter z: "))

if not -127 < x < 127:
    valid = False

# check if y is not between -63 and 63
# check if z is not between -127 and 127

if valid:
    mc.player.setPos(x, y, z)
else:
    mc.postToChat("Please enter a valid location")
```

清单 6-6：限制玩家可传送位置的程序

为了限制玩家可以传送到的位置，我们创建一个名为 valid 的变量。这个变量将存储 True 或 False，以表示目的地的所有坐标是否有效。我们要求用户输入 x、y 和 z 的值。然后我们有一个 if 语句来检查 x 变量是否不在 -127 到 127 之间。如果不在，这个 x 坐标无效，valid 变量将被设置为 False。

当程序到达最后的 if 语句时，只有当 valid 为 True 时才会调用 setPos()。只有当所有三个条件都满足时，valid 才会为 True。否则，玩家无法传送，我们会发布一条聊天消息告诉用户输入一个有效的位置。

在 IDLE 中创建一个新文件，并将清单 6-6 复制到其中。将程序保存为 teleportLimit.py，放在 ifStatements 文件夹中。

完成程序，使其对 y 和 z 变量使用 if 语句和范围检查，并在值无效时将 valid 设置为 False。

当你认为程序已完成时，运行它。当你输入 x 和 z 变量在 -127 到 127 范围内，y 变量在 -63 到 63 范围内的值时，程序应该将你传送。当你输入不在这些范围内的值时，程序不应该传送你。图 6-6 显示了当用户输入无效数字时游戏的样子。

![](img/2b5b059d88b6dd261650731fcdce517a_141_0.png)

图 6-6：z 变量太大了，所以我没有传送。

## 奖励目标：保持在地面之上

传送程序的一个问题是它可能会把你传送到地下，把你困在那里。你可以对程序进行更改，防止玩家传送到地下。将用户输入的 y 坐标与 getHeight() 函数进行比较，以检查玩家是否会传送到地面之上，如果会传送到地下则阻止他们。

## 布尔运算符和 if 语句

在之前的任务中，你在 if 语句中使用了 not。你也可以使用 and 或 or。在这种情况下，if 语句的行为就像只有一个简单条件一样：如果整个表达式的求值结果为 true，语句的主体将运行。这是一个询问某人是否有蛋糕以及是否愿意给我们一些蛋糕的程序：

```python
hasCake = input("Do you have any cake? Y/N")
wouldShare = input("Would you give me some cake? Y/N")
if hasCake == "Y" and wouldShare == "Y":
    print("Yay!")
else:
    print("Boo!")
```

这段代码使用 and 运算符，因此只有当此人有蛋糕（hasCake == “Y”为 True）并且愿意分享它（wouldShare == “Y”为 True）时，Python 才会打印“Yay!”。如果其中任何一个比较结果不是 True，else 语句内的代码将打印“Boo!”。

你可以将 and 替换为 or 运算符，以便 Python 在此人要么有蛋糕，要么愿意分享蛋糕时打印“Yay!”：

```python
hasCake = input("Do you have any cake? Y/N")
wouldShare = input("Would you give me some cake? Y/N")
if hasCake == "Y" or wouldShare == "Y":
    print("Yay!")
else:
    print("Boo!")
```

如果 hasCake == "Y" 或 wouldShare == "Y" 为 True，整个表达式的求值结果为 True，我们打印“Yay!”。只有当两个条件都不是 True 时，我们才会打印“Boo!”：此人没有蛋糕，而且即使有也不愿意分享。

让我们尝试在 if 语句中使用 not 运算符：

```python
wearingShoes = input("Are you wearing shoes? Y/N")
if not wearingShoes == "Y":
    print("You're not wearing shoes.")
```

这个程序要求用户如果穿着鞋子则输入 Y，如果没有穿则输入 N。它将输入存储在 wearingShoes 中。接下来是 wearingShoes 与“Y”之间的比较，以查看它们是否相等。not 运算符会反转比较的结果——True 变为 False，False 变为 True——因此如果用户输入了 Y，比较一开始为 True，not 将其变为 False，使整个表达式为 False。我们不打印消息。如果用户没有输入 Y，比较结果为 False，not 将其变为 True。整个表达式的求值结果为 True，我们打印“You're not wearing shoes.”。

## 任务 #32：洗澡

最好的 Minecraft 房子非常注重细节。许多人在房子里加入木地板、壁炉和图片，使它们更像家。我们将更进一步，制作一个可用的淋浴间。

要让淋浴间工作，你需要使用范围检查和布尔运算符。你将创建一个淋浴区域，当玩家走进淋浴间时，水就会打开。换句话说，当玩家走到一组坐标范围内时，程序应该在他们上方创建水方块。

清单 6-7 提供了程序的基本结构，并包含一些代码行来帮助你入门。填写其余部分是你的工作。

```python
shower.py
from mcpi.minecraft import Minecraft
mc = Minecraft.create()
shwX =
shwY =
shwZ =
width = 5
height = 5
length = 5
pos = mc.player.getTilePos()
x = pos.x
y = pos.y
z = pos.z
if shwX < x < shwX + width and
shwY < y < shwY + height, shwZ,
mc.setBlocks(shwX + width, shwY + height, shwZ + length, 8)
else:
mc.setBlocks(shwX, shwY + height, shwZ,
shwX + width, shwY + height, shwZ + length, 0)
```

清单 6-7：淋浴程序的开头

将清单 6-7 复制并将其保存为 shower.py，放在 ifStatements 文件夹中。

要完成程序，请在 shwX、shwY 和 shwZ 变量中添加淋浴间的坐标 1。接下来，在 width、height 和 length 变量中添加淋浴间的大小 2。我已包含默认值 5，但你应该更改它以使淋浴间具有你想要的大小。

完成 if 语句，以便它检查 y 和 z 变量是否在淋浴区域内 3。我已包含对 x 位置的检查来帮助你（shwX < x < shwX + width）。y 和 z 位置的表达式与此类似。提示：你将想要使用 and 将所有这些检查组合起来。

淋浴间通过 setBlocks() 函数打开和关闭 4。方块被设置为水（方块 ID 8）以打开淋浴间，以及空气（方块 ID 0）以关闭淋浴间。

最后 if/else 语句中的 setBlocks() 函数被分成两行，因为它们的参数非常长。Python 允许你这样做。它们可以写在一行上；我把它们写成两行只是为了让它们更易于阅读。

图 6-7 显示了我的淋浴间正在工作。

![](img/2b5b059d88b6dd261650731fcdce517a_144_0.png)

图 6-7：我正在洗澡。

当你运行程序时，如果你站在淋浴间里，它会在你上方创建水。水不会停止，直到你离开淋浴间并再次运行程序。玩得开心！

## 奖励目标：节约用水

添加一个时间限制，在设定的时间后关闭淋浴间。

## 你学到了什么

你的程序现在可以做出决定了。在本章中，你学习了如何在 if 语句、else 语句和 elif 语句中使用条件。在第 7 章中，你将学习 while 循环。与 if 语句一样，while 循环帮助你的程序决定做什么以及何时做。但与 if 和 else 语句不同——你使用它们在条件为真时运行一些代码，在条件不为真时运行不同的代码——while 循环在条件为真时运行代码，并不断重复运行，直到条件变为假。

