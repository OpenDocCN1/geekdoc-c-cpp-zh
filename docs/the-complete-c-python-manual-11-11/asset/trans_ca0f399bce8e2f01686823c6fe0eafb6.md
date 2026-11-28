

### STEP 5
值得注意的是，在列表中引用多个元组时，索引与常规略有不同。你可能会期望角色 Valeria 的 95 战斗评级为 NPC[4][5]，但事实并非如此。它实际上是：
`NPC[2][1]`

![](img/140ffc487d82ceeb0aea36a604da7885_48_0.png)

### STEP 8
现在将元组解包为两个对应的变量：
`(name, combat_rating)=NPC`
你现在可以通过输入 name 和 combat_rating 来检查值。

![](img/140ffc487d82ceeb0aea36a604da7885_48_1.png)

### STEP 6
这当然意味着索引遵循以下规则：

| 0 | 1, 1 |
| 0, 0 | 2 |
| 0, 1 | 2, 0 |
| 1, 0 | 2, 1 |
| 1, 0 | |

![](img/140ffc487d82ceeb0aea36a604da7885_48_2.png)

### STEP 9
请记住，与列表一样，你也可以从数据列表末尾对元组进行索引。在我们的示例中，使用包含多个数据项的元组，你可以这样引用 Valeria 角色：
`NPC[2][-9]`

![](img/140ffc487d82ceeb0aea36a604da7885_48_3.png)

### STEP 7
不过，元组使用了一种称为解包的功能，其中元组内存储的数据项被分配给变量。首先创建包含两个项目（名称和战斗评级）的元组。
`NPC=("Conan", 100)`

![](img/140ffc487d82ceeb0aea36a604da7885_48_4.png)

### STEP 10
你可以使用 max 和 min 函数来查找数字。例如：
`numbers=(10,3, 23, 45.2, 109.3, 6.1, 56.7, 99)`
数字可以是整数和浮点数。要输出最高和最低值，请使用：
`print(max(numbers))`
`print(min(numbers))`

![](img/140ffc487d82ceeb0aea36a604da7885_48_5.png)

## 字典

列表非常有用，但 Python 中的字典是处理数据项更技术性的方式。起初它们可能有点难以掌握，但你很快就能将它们应用到自己的代码中。

### 键值对

字典类似于列表，但每个数据项都以一对形式出现，这些被称为键和值。键部分必须是唯一的，可以是数字或字符串，而值可以是你喜欢的任何数据项。

### STEP 1

假设你想在 Python 中创建一个电话簿。数据在花括号中，用冒号分隔键和值 Key: Value。例如：

```
phonebook={"Emma": 1234, "Daniel": 3456, "Hannah": 6789}
```

![](img/140ffc487d82ceeb0aea36a604da7885_49_0.png)

### STEP 3

与列表和元组一样，你可以通过给字典命名来检查字典的内容；你已在本示例中输入了内容。这将以类似于列表的方式显示你输入的数据项，你现在无疑已经很熟悉了。

![](img/140ffc487d82ceeb0aea36a604da7885_49_1.png)

### STEP 2

与大多数列表、元组等一样，字符串需要用引号（单引号或双引号）括起来，而整数可以不加引号。请记住，值可以是字符串或整数，你只需要将相关的那个用引号括起来：

```
phonebook2={"David": "9987 654 321"}
```

![](img/140ffc487d82ceeb0aea36a604da7885_49_2.png)

### STEP 4

使用字典的好处是，你可以输入键来索引值。使用前面步骤中的电话簿示例，你可以输入：

```
phonebook["Hannah"]
```

![](img/140ffc487d82ceeb0aea36a604da7885_49_3.png)

### STEP 5

向字典添加内容也很简单。你可以包含如下值项：

```python
phonebook["David"] = "9987 654 321"
```

![](img/140ffc487d82ceeb0aea36a604da7885_50_0.png)

### STEP 8

接下来，你需要定义用户输入及其电话变量：一个用于人的姓名，另一个用于电话号码（让我们保持简单，以避免冗长的 Python 代码）：

```python
name=input("Enter name: ")
number=int(input("Enter phone number: "))
```

![](img/140ffc487d82ceeb0aea36a604da7885_50_1.png)

### STEP 6

你也可以通过发出 del 命令后跟项的键来从字典中删除项；值也会被删除，因为两者都作为一对数据项工作：

```python
del phonebook["David"]
```

![](img/140ffc487d82ceeb0aea36a604da7885_50_2.png)

### STEP 9

请注意，我们将数字保留为整数而不是字符串，尽管值可以是两者之一。现在你需要将用户输入的变量添加到新创建的空字典中。使用与步骤 5 相同的过程，你可以输入：

```python
phonebook[name] = number
```

![](img/140ffc487d82ceeb0aea36a604da7885_50_3.png)

### STEP 7

更进一步，如何创建键和值项？创建一个新的编辑器实例，从在新的空字典中编码开始：

```python
phonebook={}
```

![](img/140ffc487d82ceeb0aea36a604da7885_50_4.png)

### STEP 10

现在，当你保存并执行代码时，Python 会将这些条目添加到 phonebook 字典中，你可以通过在 Shell 中输入以下内容来测试：

```
phonebook
phonebook["David"]
```

如果数字需要包含空格，则需要将其设为字符串，因此请删除输入中的 int 部分。

![](img/140ffc487d82ceeb0aea36a604da7885_50_5.png)

## 分割和连接字符串

在处理 Python 中的数据时，尤其是来自用户输入的数据，你无疑会遇到长字符串集合。Python 编程中一项有用的技能是能够分割这些长字符串以提高可读性。

### 字符串理论

你已经研究过一些列表函数，使用了 .insert()、.remove() 和 .pop，但也有可以应用于字符串的函数。

### STEP 1

字符串函数库中的主要工具是 .split()。使用它，你可以根据括号内的参数将数据字符串分开。例如，这是一个包含三个项目的字符串，每个项目都由空格分隔：

```
text="Daniel Hannah Emma"
```

![](img/140ffc487d82ceeb0aea36a604da7885_51_0.png)

### STEP 3

请注意，text.split 部分有括号，括号内有引号，然后是一个空格，后跟闭合引号。空格是分隔符，表示每个列表项条目都由空格分隔。同样，CSV（逗号分隔值）内容包含逗号，因此你会使用：

```
text="January,February,March,April,May,June"
months=text.split(",")
```

![](img/140ffc487d82ceeb0aea36a604da7885_51_1.png)

### STEP 2

现在让我们将字符串转换为列表并分割姓名：
`names = text.split(" ")`

然后输入新列表的名称 names，以查看三个项目。

![](img/140ffc487d82ceeb0aea36a604da7885_51_2.png)

### STEP 4

你之前已经看到如何使用名称将字符串分割为单个字母列表：`name=list("David")`

返回的值是 'D'、'a'、'v'、'i'、'd'。虽然在一般情况下这似乎有点无用，但例如创建拼写游戏时可能会很有用。

![](img/140ffc487d82ceeb0aea36a604da7885_51_3.png)

### STEP 5

.split 函数的对立面是 join，你可以将它们全部连接起来，根据你编写的程序形成单词或字符串中的项目。例如：

```
alphabet="".join(["a","b","c","d","e"])
```

这将在 Shell 中显示 'abcde'。

![](img/140ffc487d82ceeb0aea36a604da7885_52_0.png)

### STEP 8

与 .split 函数一样，分隔符不限于某一种；它也可以是逗号、句点、连字符或任何你喜欢的内容：

```
colours=["Red", "Green", "Blue"]
col="".join(colours)
```

![](img/140ffc487d82ceeb0aea36a604da7885_52_1.png)

### STEP 6

因此，你可以将 join 应用于步骤 4 中创建的名称的分隔形式，再次组合字母以形成名称：

```
name="".join(name)
```

我们已将字符串重新连接起来，并保留了调用的名称，将其传递给 join 函数。

![](img/140ffc487d82ceeb0aea36a604da7885_52_2.png)

### STEP 9

有一些有趣的函数可以应用于字符串，例如 capitalize 和 title。例如：

```
title="conan the cimmerian"
title.capitalize()
title.title()
```

![](img/140ffc487d82ceeb0aea36a604da7885_52_3.png)

### STEP 7

使用 join 函数的一个好例子是，当你有一个想要组合成句子的单词列表时：

```
list=["Conan", "raised", "his", "mighty", "sword",
"and", "struck", "the", "demon"]
text="".join(list)
```

请注意 join 函数前引号之间的空格（步骤 6 的 join 中没有空格）

![](img/140ffc487d82ceeb0aea36a604da7885_52_4.png)

### STEP 10

你也可以在字符串上使用逻辑运算符，即 'in' 和 'not in' 函数。这些函数使你能够检查字符串是否包含（或不包含）一系列字符：

```
message="Have a nice day"
"nice" in message
"bad" not in message
"day" not in message
"night" in message
```

![](img/140ffc487d82ceeb0aea36a604da7885_52_5.png)

