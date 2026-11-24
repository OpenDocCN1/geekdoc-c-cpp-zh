

```python
# def rollAgain() :
    userInput = input("Press the Enter key to roll again or enter Q to quit: ")
    if userInput.upper() == "Q" :
        return False
    else : return True
```
```

### 步骤 4 掷骰子并绘制骰子。

我们如何掷五个骰子？在第 4.9.2 节中，你学习了如何使用随机数生成器来模拟这一过程。要掷五个骰子，请调用五次 `randint(1, 6)`。绘制模拟掷骰的结果需要多花点心思。我们需要确定如何在画布上定位每个骰子。一种快速的方法是根据骰子的大小来布置每个骰子，类似于在地板上铺瓷砖。

![](img/750b92790cdabe8df976962ba8bc905d_278_0.png)

`rollDice` 函数如下所示。我们需要在每次掷骰前清除画布，以移除上次掷骰的五个骰子，因此函数会调用清除画布方法。单个骰子的绘制由 `drawDie` 函数处理，我们将在下一步中设计该函数。

```python
# Simulates the rolling of 5 dice and draws the face of each die on a graphical
# canvas in two rows with 3 dice in the first row and 2 in the second row.
# @param canvas the graphical canvas on which to draw the dice
# @param size an integer indicating the dimensions of a single die
def rollDice(canvas, size) :
    # Clear the canvas of all objects.
    # Clear.clear()
    # Set the initial die offset from the upper-left corner of the canvas.
    xOffset = size
    yOffset = size
    # Roll and draw each of five dice.
    for die in range(5) :
        dieValue = randint(1, 6)
        drawDie(canvas, xOffset, yOffset, size, dieValue)
        if die == 2 :
            xOffset = size * 2
            yOffset = size * 3
        else :
            xOffset = xOffset + size * 2
```

### 步骤 5 绘制单个骰子。

我们如何在骰子面上布置点？可以将骰子面视为一个由五行五列组成的网格，并在网格上定位七个可能的点位置，如下所示：

![](img/750b92790cdabe8df976962ba8bc905d_278_1.png)

要绘制特定骰子值的面，我们需要在正确的位置绘制表示给定值的点。这项任务可以分为几个步骤：

- 如果 `dieValue` 是 1、3 或 5
  - 绘制中心点。
- 否则如果 `dieValue` 是 6
  - 绘制左列和右列中的中间点。
- 如果 `dieValue` 大于 2
  - 绘制左上角和右下角的点。
- 如果 `dieValue` 大于 4
  - 绘制左下角和右上角的点。

`drawDie` 函数实现了该算法：

```python
## Draws a single die on the canvas.
# @param canvas the canvas on which to draw the die
# @param x the x-coordinate for the upper-left corner of the die
# @param y the y-coordinate for the upper-left corner of the die
# @param size an integer indicating the dimensions of the die
# @param dieValue an integer indicating the number of dots on the die
#
def drawDie(canvas, x, y, size, dieValue) :
    # The size of the dot and positioning will be based on the size of the die.
    dotSize = size / 5
    rectSize = size / 2
    offset1 = dotSize // 2 * 4
    offset2 = dotSize // 2 * 7
    offset3 = dotSize // 2 * 9
```

![](img/750b92790cdabe8df976962ba8bc905d_279_0.png)

```python
# Draw the rectangle for the die.
canvas.setFill("white")
canvas.setOutline("black")
canvas.setLineWidth(2)
canvas.drawRect(x, y, size, size)
```

```python
# Set the color for the dots.
canvas.setColor("black")
canvas.setLineWidth(1)
```

```python
# Draw the center dot or middle row of dots, if needed.
if dieValue == 1 or dieValue == 3 or dieValue == 5 :
    canvas.drawOval(x + offset2, y + offset2, dotSize, dotSize)
elif dieValue == 6 :
    canvas.drawOval(x + offset1, y + offset2, dotSize, dotSize)
    canvas.drawOval(x + offset3, y + offset2, dotSize, dotSize)
```

```python
# Draw the upper-left and lower-right dots, if needed.
if dieValue > 2 :
    canvas.drawOval(x + offset1, y + offset1, dotSize, dotSize)
    canvas.drawOval(x + offset3, y + offset3, dotSize, dotSize)
```

```python
# Draw the lower-left and upper-right dots, if needed.
if dieValue > 4 :
    canvas.drawOval(x + offset1, y + offset3, dotSize, dotSize)
    canvas.drawOval(x + offset3, y + offset1, dotSize, dotSize)
```

将所有函数放在一个 Python 源文件中。有关完整程序，请参阅源代码中的 `ch05/roll1dice.py`。

## 5.1 个人计算机

![](img/750b92790cdabe8df976962ba8bc905d_280_0.png)

1971 年，英特尔公司工程师 Marcian E. "Ted" Hoff 正在为一家电子计算器制造商开发一款芯片。他意识到，开发一款通用芯片会更好，这款芯片可以根据输入的程序被编程来完成不同的工作。于是，微处理器诞生了。当时，其主要应用是在计算器、洗衣机等设备的控制器中。计算机行业花了数年时间才注意到一种新的中央处理器现已可用。爱好者是最早意识到这一点的人。1974 年，第一台电脑组装套件 Altair 8800 由 MITS Electronics 推出，售价约 350 美元。该套件包括微处理器、一块电路板、非常少量的内存、拨动开关和一排显示灯。购买者需要自行焊接和组装，然后通过拨动开关使用机器语言进行编程。它并不大受欢迎。第一个大热产品是 Apple II。它是一台真正的计算机，配有键盘、显示器和软盘驱动器存储。刚发布时，用户拥有一台价值 35,000 美元的机器，可以玩《太空入侵者》，运行原始的记账程序，或让用户使用 BASIC 进行编程。最初的 Apple II 甚至不支持小写字母，使其在文字处理方面毫无价值。突破出现在 1979 年，随之而来的是新的电子表格程序 VisiCalc，这是个人计算机及其亲属的新“杀手级应用”。VisiCalc 以行和列显示数据（参见图）。然后你可以修改一些数据，并实时观察其他数据如何变化。例如，你可以看到改变制造工厂中小部件的组合如何影响预计成本和利润。企业经理们争相购买 VisiCalc 以及运行它所需的计算机。对他们来说，计算机是一台电子表格机。更重要的是，它是一台个人计算机。经理们可以自由地进行他们想要的计算，而无需向数据中心提供的“高僧”们请求。自那时起，个人计算机就一直与我们同在，无数用户一直在摆弄他们的硬件和软件，有时创立了非常成功的公司，或为数百万用户创建了免费软件。这种随意摆弄的自由是个人计算机的重要组成部分。在个人设备上，你应该能够安装你想要安装的软件，以使你更高效或更有创造力，即使这不是大多数人使用的软件。你应该能够添加你选择的外围设备。在个人计算机的头三十年里，这种自由基本上未受挑战。我们现在正进入一个时代，智能手机、平板电脑和智能电视正在取代传统上由个人计算机承担的功能。虽然在手机里携带比 1990 年代最好的个人计算机更多的计算能力令人惊叹，但令人担忧的是，我们对其的控制程度有所下降。对于某些手机或平板电脑品牌，你只能安装制造商在“应用商店”上发布的应用程序。例如，Apple 不允许儿童在 iPad 上学习 Scratch 语言。你可能会认为，Apple 应该有兴趣鼓励下一代对编程充满热情，但他们有一项一般政策，即拒绝在“他们的设备”上提供可编程性，以挫败 Flash 或 Java 等竞争环境。当你选择用于打电话或看电影的设备时，值得问一下谁在控制。你是购买了一个可以随心所欲使用的个人设备，还是在将一流数据交由他人控制？

![](img/750b92790cdabe8df976962ba8bc905d_280_1.png)

在 Apple II 上运行的 VisiCalc 电子表格

