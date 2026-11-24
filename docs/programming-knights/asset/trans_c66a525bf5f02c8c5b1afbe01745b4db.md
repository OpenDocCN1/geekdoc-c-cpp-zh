

关键在于，我们使用观看时长作为数组的索引。特别是，当我们读到某人每天观看一定小时数的电视时，我们只需将相应的计数器加 1。以下是完整的程序：

```
def main():
    freq = []
    for i in range(24):
        freq.append(0)

    numPeople = int(input("How many people were surveyed?\n"))

    for i in range(numPeople):
        hrs = int(input("How many hours did person "+str(i+1)+" watch?\n"))
        freq[hrs] = freq[hrs] + 1

    print("Hours\tNumber of People")
    for i in range(24):
        print(i, '\t', freq[i])

main()
```

## 使用列表存储字母频率

假设我们想要存储消息中每个字母出现的次数。为了简化任务，让我们假设所有字母都是字母表中的字母。显然，一个大小为 26 的频率列表应该能帮助我们。我们需要 26 个计数器，每个最初都设置为零。然后，对于消息中的每个字母，我们只需更新相应的计数器。最合理的做法是让索引 0 存储 a 的数量，索引 1 存储 b 的数量，依此类推。

在内部，字符以数字形式存储，称为它们的 Ascii 值。'a' 的 Ascii 值碰巧是 97，但无需记住这一点。之所以重要，是因为解决这个问题需要在字母及其对应的整数值（0 到 25，包含两端）之间来回转换。以下两个函数可帮助完成此任务：

给定一个字母，ord 函数将其转换为对应的 Ascii 值。

给定一个数字，chr 函数将 Ascii 值转换为对应的字符。

这段简短的 IDLE 会话记录应能说明这两个函数的工作原理：

```
>>> ord('a')
97
>>> ord('c')
99
>>> ord('j')
106
>>> chr(102)
'f'
>>> chr(97)
'a'
>>> chr(122)
'z'
```

你会注意到，每个小写字母的 Ascii 值按数值顺序排列，从 97 开始。大写字母也是如此，从 65 开始。这意味着，如果变量 ch 中存储了一个小写字母，则可以按如下方式将其转换为 0 到 25 之间的对应数字：

```
ord(ch) - ord('a')
```

同样，给定一个 0 到 25 之间的数字 num，可以按如下方式将其转换为相应的字符：

```
chr(num + ord('a'))
```

本质上，ord 和 chr 是逆函数。

在下面的程序中，我们将要求用户输入仅包含小写字母的句子，并打印出每个字母出现次数的频率图表：

```
def main():
    # Set up frequency list.
    freq = []
    for i in range(26):
        freq.append(0)

    sentence = input("Please enter a sentence.\n")

    # Go through each letter.
    for i in range(len(sentence)):
        # Screen for lower case letters only.
        if sentence[i] >= 'a' and sentence[i] <= 'z':
            num = ord(sentence[i]) - ord('a')
            freq[num] = freq[num] + 1

    # Print out the frequency chart.
    print("Letter\tFrequency")
    for i in range(len(freq)):
        print(chr(i+ord('a')),'\t',freq[i])

main()
```

## 4.3 集合

### 集合与列表的区别

列表可以多次存储相同的项目，而集合只存储每个项目的一份副本。集合是标准的数学对象，具有相关运算（并集、交集、差集和对称差集）。Python 实现了每个标准运算，而从头开始实现这些运算需要编写相当多的代码行。

### 使用集合的动机

考虑这样一个问题：列出托马斯先生英语课或埃尔南德斯女士数学课中的每个学生。有些学生可能同时在两个班级，但没有必要将这些学生列出两次。将两个列表合并为一个，其中任何出现在任一列表中的项目只保留一份副本，这一想法与取两个集合并集的数学概念相同，其中每个班级是一个集合。同样，创建同时在两个班级中的学生列表，与取两个集合的交集相同。列出托马斯先生班级中但不在埃尔南德斯女士班级中的每个学生，就是两个集合之间的差集。请注意，顺序在这里很重要，就像常规减法一样。最后，对称差集是恰好在两个班级中的一个学生的集合。在不同的上下文中，可能希望找到两个集合之间任何这四个集合运算的结果。

### 初始化集合

可以按如下方式创建一个空集合：

```
class1 = set()
```

这将 class1 创建为一个空集合。

可以按如下方式用元素初始化集合：

```
class2 = set(["alex", "bobby", "dave", "emily"])
```

### 向集合添加项目

可以按如下方式添加项目：

```
class1.add('bobby')
class1.add('cheryl')
```

注意：集合可以存储任何东西，而不仅仅是字符串。只是使用字符串集合来说明集合方法最简单。

### 标准集合运算

下表显示了集合的四个关键运算符。假设 s 和 t 是任意集合。

| 运算 | 表达式 |
|---|---|
| 并集 | `s | t` |
| 交集 | `s & t` |
| 差集 | `s - t` |
| 对称差集 | `s ^ t` |

使用上面的两个集合变量，可以按如下方式评估每个运算：

```
>>> class3 = class1 | class2
>>> class4 = class1 & class2
>>> class5 = class1 - class2
>>> class6 = class2 - class1
>>> class7 = class1 ^ class2
>>> print(class3)
{'cheryl', 'dave', 'alex', 'bobby', 'emily'}
>>> print(class4)
{'bobby'}
>>> print(class5)
{'cheryl'}
>>> print(class6)
{'dave', 'alex', 'emily'}
>>> print(class7)
{'cheryl', 'dave', 'alex', 'emily'}
```

这些示例说明，集合不保证以任何特定顺序存储其元素。

## 4.4 字典

### 查找能力

普通字典是用户输入某个值（一个单词），并接收某个答案/翻译（一个定义）的字典。一对列表或列表对可用于维护字典，但 Python 包含一种特殊的字典类型来简化这种查找能力。列表必须由基于 0 的整数索引，而字典则用单词或任何你希望用来索引的东西来索引！要检索项目，只需用其对应的键对其进行索引。

### 初始化字典

可以按如下方式创建一个空字典：

```
phonebook = {}
```

可以按如下方式创建带有条目的初始字典：

```
phonebook = {"Adam":5551234, "Carol":5559999}
```

因此，一般来说，每个项目之间用逗号分隔，在每个项目中，键（输入值）首先出现，后跟冒号，然后是它映射到的值（输出值）。

### 向字典添加条目

可以按如下方式添加条目：

```
phonebook["Dave"] = 5553456
```

### 访问值

要访问存储在字典中的值，只需用相应的键对字典进行索引：

```
name = input("Whose phone number do you want to look up?\n")
print(name,"'s number is ",phonebook[name], sep="")
```

例如，如果输入 Carol 作为姓名，将得到以下输出：

```
Carol's number is 5559999
```

### 无效键错误

如果尝试以下操作：

```
print(phonebook["Bob"])
```

将得到以下错误：

```
Traceback (most recent call last):
  File "<pyshell#42>", line 1, in <module>
    phonebook["Bob"]
KeyError: 'Bob'
```

因此，重要的是不要尝试访问不存在的字典条目。以下是一段代码，用于确保不会发生无效访问：

```
def main():
    phonebook = {"Adam":5551234, "Carol":5559999}
    name = input("Whose phone number do you want to look up?\n")
    if name in phonebook:
        print(name,"'s number is ",phonebook[name], sep="")
    else:
        print("Sorry, I do not have a number for ",name,".",
              sep="")
main()
```

这种错误类似于字符串和列表的索引越界错误。可以通过在使用索引（或在这种情况下，键）来访问字典之前检查它来避免此类错误。

需要注意的是，尽管在这个扩展示例中刚刚使用字典将姓名与电话号码关联起来，但可以使用字典将任何一种类型的对象与另一种类型的对象关联起来。

### 更改字典条目

这可以通过赋值运算符按预期完成：

```
phonebook["Adam"] = 5557654
```

当 Python 发现已经存在 "Adam" 的条目时，它将简单地用新值 5557654 替换旧的对应值 5551234。

