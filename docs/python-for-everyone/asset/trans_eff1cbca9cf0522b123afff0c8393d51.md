

```python
if theString.startswith(theSubString) :
    print(" The string starts with the substring.")
else :
    print(" The string does not start with the substring.")

if theString.endswith(theSubString) :
    print(" The string ends with the substring.")
else :
    print(" The string does not end with the substring.")

else :
    print("The string does not contain the substring.")
```

### 程序运行

输入一个字符串：The itsy bitsy spider went up the water spout
输入一个子字符串：itsy
该字符串包含子字符串。
它包含 2 个实例
第一次出现从位置 4 开始
该字符串不以子字符串开头。
该字符串不以子字符串结尾。

![](img/750b92790cdabe8df976962ba8bc905d_150_0.png)

- 36. 如何确定字符串中包含的空格数量？
- 37. 如何测试字符串的第一个字符是否为大写字母？
- 38. 考虑以下语句
- userStr = "A test question."
- index = userStr.find('u')
- index 的值是多少？
- 39. 假设变量 userStr 包含字符串 "Monty Python"，执行以下代码后打印什么？
- print(userStr.isalpha())
- 40. 假设 userStr 包含一个字符串。如何测试该字符串是否只包含小写字母？
- 41. 如何测试文件名（作为字符串给出）是否具有扩展名 ".jpg" 或 ".jpeg"？

**练习它** 现在你可以尝试本章末尾的这些练习：P3.17, P3.19.

## 3.9 应用：输入验证

if 语句的一个重要应用是输入验证。每当你的程序接受用户输入时，你需要在将用户提供的值用于计算之前，确保它们是有效的。

就像质量控制工人一样，你希望在处理用户输入之前确保其正确。

![](img/750b92790cdabe8df976962ba8bc905d_151_0.png)

考虑第 94 页的电梯模拟程序。假设电梯面板上有标记为 1 到 20（但不包括 13）的按钮。以下是非法输入：

- 数字 13
- 零或负数
- 大于 20 的数字
- 不是数字序列的输入，例如 five

在这些情况下，我们都希望给出错误消息并退出程序。防止输入 13 很简单：

```
if floor == 13 :
    print("Error: There is no thirteenth floor.")
```

如果用户提供的输入不在预期范围内，打印错误消息且不处理输入。

以下是如何确保用户不会输入超出有效范围的数字：

```
if floor < 0 or floor > 20 :
    print("Error: The floor must be between 1 and 20.")
```

然而，处理不是有效整数的输入是一个更严重的问题。当语句

```
floor = int(input("Floor: "))
```

执行时，如果用户输入的不是整数（例如 five），则变量 floor 未被设置。相反，会发生运行时异常并终止程序。需要 Python 的异常机制来帮助验证整数和浮点数值。我们将在第 7 章中介绍更高级的输入验证，届时将详细讲解异常。

以下是带有输入验证的修订版电梯模拟程序：

```
ch03/elevatorsim2.py
1 ## This program simulates an elevator panel that skips the 13th floor,
2 # checking for input errors.
3 #
4 #
5 #
6 # Obtain the floor number from the user as an integer.
7 floor = int(input("Floor: "))
8 #
9 # Make sure the user input is valid.
10 if floor == 13 :
11     print("Error: There is no thirteenth floor.")
12 elif floor < 0 or floor > 20 :
13     print("Error: The floor must be between 1 and 20.")
14 else :
15     # Now we know that the input is valid.
16     actualFloor = floor
if floor > 13 :
    actualFloor = floor - 1

print("The elevator will travel to the actual floor", actualFloor)
```

### 程序运行

```
Floor: 13
Error: There is no thirteenth floor.
```

提示用户输入字符以执行某个操作或指定某个条件的程序也非常常见。考虑第 3.3 节中的所得税计算程序。系统提示用户输入婚姻状态，并要求输入一个字母

```
maritalStatus = input("Please enter s for single, m for married: ")
```

请注意对小写字母的规定。但是，用户经常会不小心输入大写字母，或者因为大写锁定键打开而输入大写字母。与其将其标记为错误，不如允许用户输入大写或小写字母。在验证用户输入时，我们必须同时比较两种情况：

```
if maritalStatus == "s" or maritalStatus == "S" :
    Process the data for single status
elif maritalStatus == "m" or maritalStatus == "M" :
    Process the data for married status
else :
    print("Error: the marital status must be either s or m.")
```

单字母输入很容易通过简单地同时比较大写和小写字母来验证。但是，如果要求用户输入多字母代码怎么办？例如，在运费计算程序中，用户被要求输入国家和州或省的代码。在程序的原始版本中，我们只将用户输入与代码的大写版本进行比较：

```
if country == "USA" :
    if state == "AK" or state == "HI" :
```

用户使用小写字母或大小写混合输入多字母代码并不罕见。将输入与所有可能的大小写字母组合进行比较会很乏味。相反，我们可以先将用户输入转换为全大写或全小写字母，然后再与单一版本进行比较。可以使用 lower 或 upper 字符串方法来完成此操作。

```
state = input("Enter the state or province: ")
state = state.upper()
country = input("Enter the country: ")
country = country.upper()
if country == "USA" :
    if state == "AK" or state == "HI" :
        Compute the shipping cost.
```

![](img/750b92790cdabe8df976962ba8bc905d_152_0.png)

- 42. 在 elevatorsim2.py 程序中，当输入为
- a. 100？
- b. -1？
- c. 20？
- d. thirteen？

43. 你的任务是重写 elevatorsim2.py 程序的第 10–13 行，使其只有一个带有复杂条件的 if 语句。条件是什么？
```
if ... :
    print("Error: Invalid floor number")
```

44. 在福尔摩斯故事《苏塞克斯吸血鬼的冒险》中，这位无与伦比的侦探说过这样的话：“Matilda Briggs 不是一个年轻女子的名字，沃森，…… 那是一艘与苏门答腊巨鼠相关的船，一个世界尚未准备好听闻的故事。”一百多年后，研究人员在印度尼西亚西部新几内亚发现了巨鼠。
假设你负责编写一个处理鼠体重量的程序。它包含以下语句
```
weightStr = input("Enter weight in kg: ")
weight = float(weightStr)
```
你应该提供哪些输入检查？

![](img/750b92790cdabe8df976962ba8bc905d_153_0.png)

处理输入时，你希望拒绝过大的值。但是，多大才算太大？在西部新几内亚发现的这些巨鼠大约是城市老鼠的五倍大。

45. 运行以下测试程序并在提示符处提供输入 2 和 three。会发生什么？为什么？
```
intStr = input("Enter an integer: ")
m = int(intStr)
intStr = input("Enter another integer: ")
n = int(intStr)
print(m, n)
```

**练习它**
现在你可以尝试本章末尾的这些练习：R3.3, R3.31, P3.11.

## 专题 3.6

### 终止程序

在基于文本的程序（没有图形用户界面的程序）中，如果用户输入无效输入，通常会中止程序。如我们在正文中所见，我们检查用户输入，只有在提供有效输入时才处理数据。这需要使用 if/elif/else 语句，仅在输入有效时处理数据。这在输入值只检查一次的小程序中工作良好。但在较大的程序中，我们可能需要在多个位置检查输入值。与其每次使用输入值时都要验证并显示错误消息，不如只验证一次输入，并在输入无效数据时立即中止程序。

sys 标准库模块中定义的 exit 函数在执行时会立即中止程序。程序中止前可以在终端显示一条可选消息。

```
from sys import exit

if not (userResponse == "n" or userResponse == "y") :
    exit("Error: you must enter either n or y.")
```

当用作输入验证过程的一部分时，此函数可用于在发生错误时中止程序，并构建更清晰、更易读的代码。

