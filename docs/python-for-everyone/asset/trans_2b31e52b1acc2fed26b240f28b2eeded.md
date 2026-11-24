
这些房屋不是由不同的建造者建造的。同样，程序员使用函数，而不是复制的代码，来多次执行相同的任务。

![](img/750b92790cdabe8df976962ba8bc905d_263_0.png)

设计你的函数以使其可重用。为函数重用时可能变化的值提供参数变量。

## 更好的替代方案是：

```
## Prompts a user to enter a value within a given range until the user provides
# a valid input.
# @param low an integer indicating the smallest allowable input
# @param high an integer indicating the largest allowable input
# @return the integer value provided by the user (between low and high, inclusive)
#
def readIntBetween(low, high) :
    value = int(input("Enter a value between " + str(low) + " and " +
                      str(high) + " : "))
    while value < low or value > high :
        print("Error: value out of range.")
        value = int(input("Enter a value between " + str(low) + " and " +
                          str(high) + " : "))
    return value
```

在我们的程序中，我们调用 hours = readIntBetween(0, 23)

另一个程序可以调用 month = readIntBetween(1, 12)

通常，当函数被重用时，你希望为变化的值提供参数变量。下面提供了演示 readIntBetween 函数的完整程序。

## ch05/readtime.py

```
## This program demonstrates a reusable function.
#
#
#
def main() :
    print("Please enter a time: hours, then minutes.")
    hours = readIntBetween(0, 23)
    minutes = readIntBetween(0, 59)
    print("You entered %d hours and %d minutes." % (hours, minutes))

## Prompts a user to enter a value within a given range until the user provides
# a valid input.
# @param low an integer indicating the smallest allowable input
# @param high an integer indicating the largest allowable input
# @return the integer value provided by the user (between low and high, inclusive)
#
def readIntBetween(low, high) :
    value = int(input("Enter a value between " + str(low) + " and " +
        str(high) + ": "))
    while value < low or value > high :
        print("Error: value out of range.")
        value = int(input("Enter a value between " + str(low) + " and " +
            str(high) + ": "))
    return value

# Start the program.
main()
```

## 程序运行

请输入 0 到 23 之间的值：25
错误：值超出范围。
请输入 0 到 23 之间的值：20
请输入 0 到 59 之间的值：-1
错误：值超出范围。
请输入 0 到 59 之间的值：30
您输入了 20 小时和 30 分钟。

![](img/750b92790cdabe8df976962ba8bc905d_264_0.png)

- 20. 考虑以下语句：
  totalPennies = round(100 * (total) % 100
  taxPennies = round(100 * (total * taxRate)) % 100
  引入一个函数以减少代码重复。

- 21. 考虑这个在页面左侧或右侧打印页码的函数：
  if page % 2 == 0
      print(page)
  else :
      print("%60s%d" % (" ", page))
  引入一个返回布尔值的函数，以使 if 语句中的条件更易于理解。

- 22. 考虑以下计算复利的函数，该账户初始余额为 10,000 美元，利率为 5%：
  def balance(years) :
      return 10000 * (1.05 ** years)
  你如何使此函数更具可重用性？

- 23. 注释解释了以下循环的作用。改用函数。
  # Counts the number of spaces
  spaces = 0
  for char in userInput :
      if char == " " :
          spaces = spaces + 1

- 24. 在自查 23 中，你被要求实现一个计算空格数量的函数。你如何将其泛化，以便它可以计算任何字符？你为什么想要这样做？

## 尝试练习

现在你可以尝试本章末尾的这些练习：R5.7、P5.21。

## 5.7 问题求解：逐步求精

使用逐步求精的过程将复杂任务分解为更简单的任务。

问题求解中最强大的策略之一是逐步求精的过程。要解决一项困难任务，将其分解为更简单的任务。然后不断将更简单的任务分解为更简单的任务，直到剩下的都是你知道如何解决的任务。

现在将此过程应用于日常生活中的一个问题。你早上起床，非喝咖啡不可。你如何得到咖啡？你看看能否让其他人（比如你的母亲或伴侣）给你带一些。如果这行不通，你就必须自己煮咖啡。

![](img/750b92790cdabe8df976962ba8bc905d_265_0.png)

生产过程被分解为一系列装配步骤。

![](img/750b92790cdabe8df976962ba8bc905d_265_1.png)

### 图 5 咖啡制作解决方案的流程图

你如何制作咖啡？如果有速溶咖啡，你可以制作速溶咖啡。如何制作速溶咖啡？只需烧开水，然后将开水与速溶咖啡混合。如何烧开水？如果有微波炉，则给杯子装满水，把它放入微波炉加热三分钟。否则，给水壶装满水，在炉子上加热直到水沸腾。

另一方面，如果你没有速溶咖啡，就必须冲泡咖啡。如何冲泡咖啡？你向咖啡机中加水，放入滤纸，磨咖啡，将咖啡放入滤纸，然后打开咖啡机。如何磨咖啡？你将咖啡豆放入咖啡研磨机，按下按钮 60 秒。

图 5 以流程图的形式展示了咖啡制作解决方案。求精以展开框的形式显示。在 Python 中，你将求精实现为一个函数。例如，函数 makeCoffee 会调用 grindCoffee，而 brewCoffee 会从函数 makeCoffee 中被调用。

让我们将逐步求精过程应用于一个编程问题。打印支票时，习惯上将支票金额既写成数字（“$274.15”），也写成文本字符串（“two hundred seventy four dollars and 15 cents”）。这样做可以减少收款人在金额前添加几个数字的诱惑。

对人类来说，这并不特别困难，但计算机如何做到这一点呢？没有内置函数能将 274 转换为“two hundred seventy four”。我们需要编写这个函数。以下是我们想要编写的函数的描述：

```
## Turns a number into its English name.
## @param number a positive integer < 1,000
## @return the name of the number (e.g., “two hundred seventy four”)
def intName(number) :
```

当你发现需要一个函数时，编写参数变量和返回值的描述。

这个函数如何完成它的工作？先考虑一个简单的情况。如果数字在 1 到 9 之间，我们需要计算“one” ... “nine”。事实上，对于百位（two hundred）我们也需要同样的计算。任何需要多次使用的东西，最好都将其变成一个函数。与其编写整个函数，不如只写注释：

```
## Turns a digit into its English name.
## @param digit an integer between 1 and 9
## @return the name of digit (“one” ... “nine”)
def digitName(digit) :
```

一个函数可能需要更简单的函数来完成其工作。

10 到 19 之间的数字是特殊情况。让我们有一个单独的函数 teenName，将它们转换为字符串“eleven”、“twelve”、“thirteen”等等：

```
## Turns a number between 10 and 19 into its English name.
## @param number an integer between 10 and 19
## @return the name of the given number (“ten” ... “nineteen”)
def teenName(number) :
```

![](img/750b92790cdabe8df976962ba8bc905d_266_0.png)

接下来，假设数字在 20 到 99 之间。这样的数字的名称有两部分，例如“seventy four”。我们需要一种方法来生成第一部分，“twenty”、“thirty”等等。同样，我们将该计算放入一个单独的函数中：

```
## Gives the name of the tens part of a number between 20 and 99.
# @param number: an integer between 20 and 99
# @return the name of the tens part of the number (“twenty” ... “ninety”)
#
def tensName(number):
```

现在让我们为 intName 函数编写伪代码。如果数字在 100 到 999 之间，我们显示一个数字和单词“hundred”（例如“two hundred”）。然后我们删除百位，例如将 274 减少到 74。接下来，假设剩余部分至少为 20 且最多为 99。如果数字能被 10 整除，我们使用 tensName，然后就完成了。否则，我们使用 tensName 打印十位（例如“seventy”）并删除十位，将 74 减少到 4。在单独的分支中，我们处理 10 到 19 之间的数字。最后，我们打印任何剩余的个位数字（例如“four”）。

```
part + number (The part that still needs to be converted)
name += “(The name of the number)
If part -> 100
    name += name of hundreds in part + “ hundred”
    Remove hundreds from part.
If part -> 20
    Append tensName(part) to name.
    Remove tens from part.
Else if part -> 10
    Append teenName(part) to name.
    part -> 0
If part > 0
    Append digitName(part) to name.
```

将伪代码转换为 Python 很简单。结果显示在本节末尾的源代码清单中。

注意我们如何依赖辅助函数来完成大部分细节工作。使用逐步求精的过程，我们现在需要考虑这些辅助函数。

让我们从 digitName 函数开始。这个函数实现起来非常简单，实际上不需要伪代码。只需使用一个带有九个分支的 if 语句：

```
def digitName(digit):
    if (digit == 1): return "one"
    if (digit == 2): return "two"
    ...
```

teenName 和 tensName 函数类似。

至此，逐步求精过程结束。以下是完整的程序：

## ch05/intname.py

```
1 ##
2 #
3 # This program turns an integer into its English name.
4 #
```
