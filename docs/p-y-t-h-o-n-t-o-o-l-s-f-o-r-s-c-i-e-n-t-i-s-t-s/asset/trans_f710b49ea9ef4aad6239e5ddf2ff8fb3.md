
In [63]: print([f + ' ' + l for f in first for l in last])
['Python is fun', 'Python is easy', 'Python is neat']

你可以在 https://docs.python.org/3/tutorial/datastructures.html 上查看更多列表推导式示例。

## 字典推导式

字典推导式类似于列表推导式，但它们使用键值对 (k, v) 代替项目，用花括号括起来，并返回字典而不是列表。

你可以在现有字典上使用字典推导式，在这种情况下，你可以根据某个条件从现有字典中选择键值对 (k, v)，或者基于条件对键和/或值使用表达式。一般语法如下：

```
new_dict = {k:v for (k, v) in dictionary if k, v satisfy condition}
```

或者：

```
new_dict = {k-expr:v-expr for (k, v) in dictionary if condition}
```

当在另一种可迭代对象（如列表）上使用字典推导式时，你可以选择和/或更改可迭代对象中的现有项目，以充当新字典中的键值对。语法各不相同，但大致如下：

```
new_dict = {item:item-expr for item in iterable if condition}
```

请注意，表达式可以更改用于键、值或两者的项目。

以下示例从列表中提取偶数，并将其映射为平方：

```
In [64]: inputs = [1, 2, 3, 4, 5, 6]
```

```
In [65]: new_dict = {item:item**2 for item in inputs if item % 2 == 0}
```

```
In [66]: new_dict
Out[66]: {2: 4, 4: 16, 6: 36}
```

这里我们将两个元组（mineral 和 hardness 变量）压缩在一起，创建莫氏著名矿物硬度表的一部分：

```
In [67]: mineral = 'talc', 'gypsum', 'calcite'
```

```
In [68]: hardness = 1, 2, 3
```

```
In [69]: mohs = {m: h for (m, h) in zip(mineral, hardness)}
```

```
In [70]: mohs
Out[70]: {'talc': 1, 'gypsum': 2, 'calcite': 3}
```

请注意，你也可以通过调用内置的 `dict()` 函数来生成 `mohs` 字典，如下所示：

```
In [71]: mohs = dict(zip(mineral, hardness))
```

## 集合推导式

集合推导式用花括号括起来，并返回无序集合。你可以使用以下语法从可迭代对象中选择现有项目：

```
new_set = {item for item in iterable if item satisfies condition}
```

或者，你可以在将项目添加到新集合之前，通过应用基于条件的表达式来更改项目或派生新项目：

```
new_set = {expression for item in iterable if condition}
```

以下示例返回字符串中所有唯一的字符，因为集合不允许重复值（这与 set() 函数相同）：

```
In [72]: pond_animals = ['turtle', 'duck', 'frog', 'turtle', 'snail', 'duck']

In [73]: unique_animals = {animal for animal in pond_animals}

In [74]: unique_animals
Out[74]: {'duck', 'frog', 'snail', 'turtle'}
```

这里我们使用表达式来计算单词长度：

```
In [75]: unique_word_lengths = {len(word) for word in pond_animals}

In [76]: unique_word_lengths
Out[76]: {4, 5, 6}
```

## 处理异常

当 Python 在执行过程中遇到错误时，会发生异常。这会导致它“引发异常”并生成一个表示错误的 Python 对象。如果不立即处理，异常会导致程序终止并显示错误消息。

幸运的是，可以通过流程控制来“捕获”并处理异常。这为你提供了修复问题、重试、提供更有用的错误消息或抑制错误的机会。

## 使用 try 和 except

Python 提供了带有 except 子句的 try 语句，以帮助你处理异常。try 语句允许你隔离可能包含错误并导致程序崩溃的代码。如果代码包含错误，except 子句将通过提供仅在引发异常时执行的代码来处理它。

最简单的异常处理仅仅防止程序不体面地崩溃。它会发出警报并（希望如此）显示一条有用的消息。以下示例旨在处理用户的错误输入：

```
In [77]: try:
    ...:     age = int(input("Enter your age in years: "))
    ...: except:
    ...:     print("Please start again and enter a whole number.")
    ...:
```

请输入你的年龄（岁）：Harry
请重新开始并输入一个整数。

在这个示例中，age 值被转换为整数，因为我们希望年龄是以年为单位的整数。但用户改为输入了字母（Harry），这引发了 ValueError 异常，因为字母无法转换为整数。不过，你看不到这条错误消息，因为我们使用 try 语句捕获了异常，它的作用正是字面意思。它在隔离环境中尝试代码，让我们在程序崩溃之前有机会做些什么。在这里，我们向用户打印了一条消息，因此程序可以比较体面地结束。

在大多数情况下，你希望指定要处理的异常类型，而不是像之前代码片段中那样捕获所有内置异常。你可以在第 183 页的表 7-4 中找到异常类型列表。你也可以在控制台中创建你要查找的错误，并从生成的 Traceback 消息中读取异常名称。

让我们重写之前的代码片段以捕获 ValueError。只需在 except 后面放置适当的异常名称，如下所示：

```
In [78]: try:
    ...:     age = int(input("Enter your age in years: "))
    ...: except ValueError:
    ...:     print("Please start again and enter a whole number.")
    ...:
```

你还可以通过将多个异常类型作为带括号的元组放在 except 后面来捕获它们：

```
In [79]: except (ValueError, TypeError):
```

如果你想为每种错误类型使用不同的消息或采取不同的操作，只需在 try 语句中使用多个堆叠的 except 子句，格式如下：

```
try:
    something...
except ValueError:
    do something...
except TypeError:
    do something else...
```

你还可以将 Python 的错误消息融入到你自己的自定义版本中。异常带有参数，即 Python 描述发生了什么的官方消息。你可以通过在异常类型后指定一个变量（使用关键字 as）来使用参数。以下是一个示例：

```
In [80]: try:
 ...: age = int(input("Enter your age in years: "))
 ...: except ValueError as e:
 ...: print(e)
 ...: print("Please start again and enter a whole number.")
```

```
Enter your age in years: Steve
 invalid literal for int() with base 10: "Steve"
 Please start again and enter a whole number.
```

现在你既拥有了 Python 精确但技术性的解释，又拥有了面向非程序员的更友好说明。最后，你可以在所有 except 子句之后添加一个 else 子句。这样，如果在 try 块的其他地方没有引发异常，你就可以执行某些操作，例如确认操作成功：

```
In [81]: try:
 ...: age = int(input("Enter your age in years: "))
 ...: except ValueError as e:
 ...: print(f"\n{e}")
 ...: print("Please start again and enter a whole number.")
 ...: else:
 ...: print(f"You entered an age of {age} years")
```

```
Enter your age in years: 42
 You entered an age of 42 years
```

## 使用 raise 关键字强制引发异常

Python 的 raise 关键字允许你在发生条件时强制引发指定的异常。你可以使用它来引发内置错误类型或自定义错误。它在验证输入时特别有用，例如强制使用最大值，或者在使用正数时处理负数输入。

要了解如何创建自定义错误，请在 Spyder 的文本编辑器中输入以下内容，并使用任意名称保存：

```
word = input("Enter Harry's last name: ")
if word.lower() != "potter":
    raise Exception("I was looking for Potter!")
```
