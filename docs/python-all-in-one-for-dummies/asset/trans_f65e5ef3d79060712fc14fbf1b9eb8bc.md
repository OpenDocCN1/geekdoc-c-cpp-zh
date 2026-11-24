

调用函数时，可以将列表传入函数括号中，如下所示：

```
alphabetize(['Schreper', 'Maier', 'Santiago', 'Adams'])
```

一如既往，你也可以传入包含列表的变量名，如下例所示：

```
names = ['Schreper', 'Maier', 'Santiago', 'Adams']
alphabetize(names)
```

无论哪种方式，函数都会按字母顺序显示这些名称：

```
Adams, Maier, Santiago, Schreper
```

请注意，如果你只想让函数对原始列表进行排序，无需费心制作副本等操作。你可以直接对原始列表进行排序，如下面的代码所示：

```
def alphabetize(original_list=[]):
    """ Pass any list in square brackets. Function returns original list
    sorted. """
    original_list.sort()
```

在该示例中，函数返回排序后的原始列表，不过如果你按原样运行该函数，不会看到任何输出，因为函数内部没有 `print` 语句在屏幕上显示任何内容。但是，如果你创建一个列表，将其传递给函数并打印该列表，你会发现列表已按字母顺序排列，如下例所示：

```
fruits=['kiwi', 'pear', 'strawberry', 'plum', 'banana', 'artichoke']
alphabetize(fruits)
print(fruits)
```

最后的 `print()` 语句按字母顺序显示列表，如下所示：

```
['artichoke', 'banana', 'kiwi', 'pear', 'plum', 'strawberry']
```

## 传入任意数量的参数

列表是向函数传递大量值的一种方式。你也可以设计函数，使其接受任意数量的参数。请注意，这种方法并不特别快或更好，因此请使用最简单或最合理的方法。要传入任意数量的参数，请使用 *args 作为参数名，如下所示：

```
def sorter(*args):
```

无论你传入什么，都会在函数内部变成一个名为 args 的元组。请记住，元组是不可变列表（即无法更改的列表）。因此，如果你想更改内容，需要将元组复制到列表中，然后对该副本进行操作。下面是一个示例，代码使用简单语句 newlist = list(args)。你可以将其理解为：名为 newlist 的变量是 args 元组中所有内容的列表。下一行 newlist.sort() 对列表进行排序，print 显示列表内容：

```
def sorter(*args):
    """ Pass in any number of arguments separated by commas
    Inside the function, they treated as a tuple named args. """
    # Create a list from the passed-in tuple.
    newlist = list(args)
    # Sort and show the list.
    newlist.sort()
    print(newlist)
```

图 5-9 展示了在 Jupyter 单元格中使用一系列数字作为参数运行此代码的示例。如你所见，结果列表按预期处于排序顺序。

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_213_0.png)

图 5-9：接受任意数量参数的函数，使用 *args。

## 从函数返回值

到目前为止，我们的大多数函数都在屏幕上显示输出，以便你确保函数正常工作。在实际生活中，函数更常见的做法是返回某个值，并将其放入调用代码中指定的变量。执行返回操作的行通常是函数的最后一行。该行以单词 return 开头，后跟一个空格和包含要返回值的变量名（或某个表达式）。

下面是 alphabetize 函数的一个变体。它不包含 print 语句。相反，在末尾，它只是简单地返回函数创建的按字母顺序排列的列表（final_list）：

```
def alphabetize(original_list=[]):
    """ Pass any list in square brackets, displays a string with items
    sorted
    Inside the function make a working copy of the list passed in.
    sorted_list = original_list.copy()
    # Sort the working list copy.
    sorted_list.sort()
    # Make a empty string for output
    final_list = ''
    # Loop through sorted list and append name and comma and space.
    for name in sorted_list:
        final_list += name + ', '
    # Knock off last comma space
    final_list = final_list[:-2]
    # Return the alphabetized list.
    return final_list
```

使用返回函数的最常见方式是将其返回的内容存储在某个变量中。例如，在下面的代码中，第一行定义一个名为 random_list 的变量，它只是一个包含无特定顺序名称的列表，用方括号括起来（这告诉 Python 这是一个列表）。第二行通过将 random_list 传递给 alphabetize() 函数并存储该函数返回的内容，创建一个名为 alpha_list 的新变量。最后的 print 语句显示 alpha_list 变量中的内容：

```
random_list = ['McMullen', 'Keaser', 'Maier', 'Wilson', 'Yudt',
    'Gallagher', 'Jacobs']
alpha_list = alphabetize(random_list)
print(alpha_list)
```

图 5-10 显示了在 Jupyter 单元格中运行整套代码的结果。

```
def alphabetize(original_list):
    """ Pass any list in square brackets. Function returns a sorted list. """
    # Inside the function make a working copy of the list that was passed in,
    # sort_list = original_list[:]
    # Sort the working copy.
    sorted_list.sort()
    # Return the sorted string for output
    return ", ".join(sorted_list)
    # Loop through the sorted list and append name and comma and space
    for name in sorted_list:
        final_list = final_list + name + ", "
    # Knock off the last comma and space
    final_list = final_list[:-2]
    # Return the final list
    return final_list
    return(final_list)

# Test the function
random_list = ['McMullen','Keaser','Maier','Wilson','Yudt','Gallagher','Jacobs']
alpha_list = alphabetize(random_list)
print(alpha_list)
Gallagher, Jacobs, Keaser, Maier, McMullen, Wilson, Yudt
```

图 5-10：打印由 alphabetize() 函数返回的字符串。

## 揭秘匿名函数

Python 支持*匿名函数*的概念，也称为*lambda 函数*。名称中的*匿名*部分基于这样一个事实：函数不需要有名称（但如果你愿意，可以有一个名称）。*lambda*部分基于在 Python 中使用关键字 *lambda* 来定义匿名函数。换句话说，当你在 Python 代码中看到单词 *lambda* 时，该行代码正在定义一个匿名函数。

定义 lambda 表达式（无名称）的最小语法如下：

```
lambda arguments : expression
```

将 *参数* 替换为传入表达式的数据。并将 *表达式* 替换为定义你希望匿名函数返回内容的表达式。

使用此语法的常见示例是当你尝试对文本字符串进行排序时，有些名称以大写字母开头，有些以小写字母开头，如下所示：

```
Adams, Ma, diMeola, Zandusky
```

假设你编写以下代码将名称放入列表，对列表进行排序，然后打印它：

```
names = ["Adams", "Ma", "diMeola", "Zandusky"]
names.sort()
print(names)
```

输出如下：

```
["Adams", "Ma", "Zandusky", "diMeola"]
```

diMeola 排在 Zandusky 之后，这对我们来说似乎不对，你可能也这么认为。但计算机并不总是像我们那样看待问题。（实际上，它们什么都看不见，因为它们没有眼睛或大脑，但这无关紧要。）diMeola 排在 Zandusky 之后的原因是排序基于 Unicode，这是一个每个字符都由数字表示的系统。所有小写字母的数字都高于大写字母的数字。因此，在排序时，所有以小写字母开头的单词都排在以大写字母开头的单词之后。无论如何，这至少值得我们若有所思。

为了解决这些问题，Python 的 sort() 方法允许你在括号中包含 key= 表达式，以便告诉它如何排序。语法如下：

```
.sort(key = transform)
```

transform 部分允许你指定排序时使用的函数。如果你运气好，内置函数（如 len，用于长度）可以工作，你可以用它替换 transform，如下所示：

```
names.sort(key=len)
```

不幸的是，字符串长度对字母排序没有帮助。因此，当你运行这行代码时，顺序为：

```
["Ma", "Adams", "diMeola", "Zandusky"]
```

排序是从最短字符串（字符最少的字符串）到最长字符串。目前这没有帮助。

你也不能写 key=lower 或 key=upper 来基于全小写或全大写字母进行排序，因为 lower 和 upper 不是内置函数（你可以通过搜索 python 3 内置函数快速验证这一点）。

