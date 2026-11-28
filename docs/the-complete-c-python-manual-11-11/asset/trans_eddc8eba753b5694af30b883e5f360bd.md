

## 使用变量

我们在Python代码中已经见过一些变量示例，但了解它们的运作方式以及Python如何创建和为变量赋值始终是有价值的。

## 各种变量

在本教程中，您将使用Python 3 IDLE Shell。如果您还没有打开，请打开Python 3或关闭之前的IDLE Shell以清除任何旧代码。

### 步骤 1

在某些编程语言中，您需要使用美元符号来表示字符串（由多个字符组成的变量，例如人名）。在Python中不需要这样做。例如，在shell中输入：name="David Hayward"（如要使用您自己的名字，请使用您的名字，也称为David Hayward）。

![](img/140ffc487d82ceeb0aea36a604da7885_33_0.png)

### 步骤 3

您之前已经看到，可以使用加号在变量名之间连接变量。在我们的示例中，可以使用 print (name + " " + title)。引号中间的部分允许我们添加冒号和空格，因为变量连接时没有空格，所以我们需要手动添加。

![](img/140ffc487d82ceeb0aea36a604da7885_33_1.png)

### 步骤 2

您可以通过括号内的变量来检查正在使用的变量类型。在我们的示例中，这将是：type (name)。添加一个新字符串变量：title="Descended from Vikings"。

![](img/140ffc487d82ceeb0aea36a604da7885_33_2.png)

### 步骤 4

您还可以将变量组合到另一个变量中。例如，要将name和title两个变量组合成一个新字符，我们使用：character_name = name + " " + title 然后输出新变量的内容：print (character) 数字存储为不同的变量：age=44 Type (age) 正如我们所知，它们是整数。

![](img/140ffc487d82ceeb0aea36a604da7885_33_3.png)

### 步骤 5

但是，您不能在同一命令中组合字符串和整数类型变量，就像处理一组相似变量那样。您需要将其中一个转换为另一个，或者反之。当您尝试组合两者时，会收到错误消息：

```
print (name + age)
```

![](img/140ffc487d82ceeb0aea36a604da7885_34_0.png)

### 步骤 8

当您想要使用时，这会带来一点问题，因为age + 10无法工作，因为它是一个字符串变量和一个整数。相反，您需要输入：

```
int(age) + 10
```

这将把age字符串类型转换为可操作的整数。

![](img/140ffc487d82ceeb0aea36a604da7885_34_1.png)

### 步骤 6

这被称为类型转换的过程。Python代码是：

```
print (character + " is " + str(age) + " years old.")
```

或者您可以使用：

```
print (character, "is", age, "years old.")
```

请再次注意，在最后一个示例中，引号中的单词之间不需要空格，因为逗号会将print的每个参数分别处理。

![](img/140ffc487d82ceeb0aea36a604da7885_34_2.png)

### 步骤 9

在处理浮点数运算时，类型转换的使用也很重要，请记住：带有小数点的数字。例如，输入：

```
shirt=19.99
```

现在输入 `type(shirt)`，您将看到Python已将该数字分配为'float'，因为该值包含小数点。

![](img/140ffc487d82ceeb0aea36a604da7885_34_3.png)

### 步骤 7

类型转换的另一个示例是当您向用户请求输入时，例如姓名。例如，输入：

```
age = input ("How old are you? ")
```

来自Input命令的所有数据都存储为字符串变量。

![](img/140ffc487d82ceeb0aea36a604da7885_34_4.png)

### 步骤 10

在组合整数和浮点数时，Python通常将整数转换为浮点数，但值得注意的是Python不会返回精确值。在将浮点数转换为整数时，Python总是向下舍入到最近的整数，称为截断；在我们的例子中，13.99变成了13而不是13.99。

![](img/140ffc487d82ceeb0aea36a604da7885_34_5.png)

## 用户输入

我们之前在几个示例中已经看到一些基本的用户与代码交互，因此现在是一个很好的时机，专注于如何从用户那里获取信息，然后存储和呈现它。

## 用户友好

您希望从用户那里获得的输入类型将很大程度上取决于您正在编写的程序类型。例如，游戏可能会要求输入角色的姓名，而数据库可以要求输入个人详细信息。

### 步骤 1

如果尚未打开，请打开Python 3 IDLE Shell，并在编辑器中新建一个文件。让我们从非常简单的东西开始，输入：

```
print("Hello")
firstname=input("What is your first name? ")
print("Thanks.")
surname=input("And what is your surname? ")
```

![](img/140ffc487d82ceeb0aea36a604da7885_35_0.png)

### 步骤 3

现在我们已将用户的姓名存储在几个变量中，可以随时调用它们：

```
print("Welcome", firstname, surname, ". I hope you're well today.")
```

![](img/140ffc487d82ceeb0aea36a604da7885_35_1.png)

### 步骤 2

保存并执行代码，正如您无疑已经猜到的，在IDLE Shell中，程序会要求输入您的名字，将其存储为变量firstname，然后是您的姓氏，也存储在其自己的变量（surname）中。

![](img/140ffc487d82ceeb0aea36a604da7885_35_2.png)

### 步骤 4

运行代码，您可以看到一个小问题，姓氏后面的句号前有一个空格。为了消除这个问题，我们可以在代码中用加号代替逗号：

```
print("Welcome", firstname, surname+". I hope you're well today.")
```

![](img/140ffc487d82ceeb0aea36a604da7885_35_3.png)

### 步骤 5

您不必始终在input命令中包含引号文本。例如，您可以询问用户的姓名，并在下一行获取输入：

```python
print("Hello. What's your name?")
name=input()
```

![](img/140ffc487d82ceeb0aea36a604da7885_36_0.png)

### 步骤 6

上一步的代码通常被认为比在input命令中包含大量文本要整洁一些，但这不是一条铁律，因此在这些情况下请随心所欲。在此基础上扩展代码，尝试：

```python
print("Halt! Who goes there?")
name=input()
```

![](img/140ffc487d82ceeb0aea36a604da7885_36_1.png)

### 步骤 7

这或许是一个文本冒险游戏的不错开端？现在您可以在此基础上扩展，并使用用户的原始输入来丰富游戏：

```python
if name=="David":
    print("Welcome, good sir. You may pass.")
else:
    print("I know you not. Prepare for battle!")
```

![](img/140ffc487d82ceeb0aea36a604da7885_36_2.png)

### 步骤 8

您在这里创建的是一个条件，我们很快就会介绍。简而言之，我们使用用户的输入并将其与条件进行比较。因此，如果用户输入David作为姓名，卫兵将允许他们无阻碍地通过。否则，如果他们输入的姓名不是David，卫兵将向他们发起战斗挑战。

![](img/140ffc487d82ceeb0aea36a604da7885_36_3.png)

### 步骤 9

正如您之前学到的，任何来自用户的输入都需要进行类型转换，以便将其转换为其他内容。这为input命令创造了一些有趣的扩展。例如：

```python
# Code to calculate rate and distance
print("Input a rate and a distance")
rate = float(input("Rate: "))
```

![](img/140ffc487d82ceeb0aea36a604da7885_36_4.png)

### 步骤 10

为了完成速率和距离代码，我们可以添加：

```python
distance = float(input("Distance: "))
print("Time:", (distance / rate))
```

保存并执行代码，输入一些数字。使用float(input元素，我们告诉Python输入的任何内容都是浮点数而不是字符串。

![](img/140ffc487d82ceeb0aea36a604da7885_36_5.png)

## 创建函数

既然您已经掌握了变量和用户输入的使用，下一步就是学习函数。您已经使用过一些函数，例如print命令，但Python允许您定义自己的函数。

### 酷炫函数

函数是您输入到Python中以执行某项操作的命令。它是一小段自包含的代码，获取数据，对其进行处理，然后返回结果。

### 步骤 1

函数不仅处理数据。它们可以对数据进行排序，更改Python中各种有用的事物，例如将项目从一种格式转换为另一种格式的长度或类型，并检查文件的长度或类型。基本上，如果是一个后跟括号的短词。例如，len() 或 open()。

![](img/140ffc487d82ceeb0aea36a604da7885_37_0.png)

### 步骤 3

您可以以类似的方式将变量传递给函数。假设您想知道某人姓氏中的字母数量。您可以使用以下代码（在此示例中在文本编辑器中输入）：

```
name=input("Enter your surname: ")
count=len(name)
print("Your surname has", count, "letters in it.")
```

按F5并保存代码以执行它。

![](img/140ffc487d82ceeb0aea36a604da7885_37_1.png)

### 步骤 2

函数获取数据（通常是变量），对其进行处理并返回最终值。函数被编程为执行并返回括号内函数被编程的内容，因此如果您想知道单词antidestablishmentarianism中有多少个字母，您将输入：len("antidestablishmentarianism")，数字28将被返回。

![](img/140ffc487d82ceeb0aea36a604da7885_37_2.png)

### 步骤 4

Python内置了几十个函数，远多于在此有限空间内可以介绍的内容。但是，要查看Python 3可用的内置函数列表，请导航至 www.docs.python.org/3/library/functions.html。这些是预定义函数，但由于用户创建了更多函数，它们不是唯一可用的函数。

![](img/140ffc487d82ceeb0aea36a604da7885_37_3.png)

