

def readWords(filename) :
    wordSet = set()
    inputFile = open(filename, "r")
    for line in inputFile :
        line = line.strip()
        # Use any character other than a-z or A-Z as word delimiters.
        parts = split("[^a-zA-Z]+", line)
        for word in parts :
            if len(word) > 0 :
                wordSet.add(word.lower())
    inputFile.close()
    return wordSet

# Start the program.
main()

### 程序运行

...
champaign
chatte
clamour
conforts
conger
croqueted
cruceting
cso
daresay
dinn
dir
draggled
dutchess
...

![](img/750b92790cdabe8df976962ba8bc905d_433_0.png)

- 1. 编写代码，判断集合 s 是否是集合 t 的真子集。如果一个集合是另一个集合的子集，但两个集合不相等，则它是真子集。
- 2. 编写代码，打印同时出现在集合 s 和集合 t 中的所有字符串。
- 3. 编写代码，打印出现在集合 s 但不在集合 t 中的所有字符串。
- 4. 下面代码片段的输出是什么？
    ```
    s = set()
    for i in range(1, 5) :
        s.add(i * i)
        s.add(-i)
    print(s)
    ```
- 5. 下面代码片段的输出是什么？
    ```
    s = set()
    for i in range(0, 20, 2) :
        s.add(i)
    for i in range(0, 20, 3) :
        s.discard(i)
    print(s)
    ```

![](img/750b92790cdabe8df976962ba8bc905d_434_0.png)

### 问题描述

确定文本文档中包含的唯一单词数量。例如， nursery rhyme “Mary had a little lamb” 包含 57 个唯一单词。你的任务是编写一个程序，读取文本文档并确定其中包含的唯一单词数量。

## 步骤 1 理解处理任务。

要统计文本文档中唯一单词的数量，我们必须处理每个单词，并能够判断某个单词是否在文档中之前出现过。只有单词的第一次出现才应被计为唯一。

解决此任务的最简单方法是从文件中读取每个单词并将其添加到集合中。因为集合不能包含重复项，add 方法会阻止之前遇到过的单词被添加到集合。处理完文档中的每个单词后，集合的大小即为文档中包含的唯一单词数量。

## 步骤 2 将任务分解为步骤。

此问题可以分解为几个简单的步骤：

- 创建一个空集。
- 对于文本文档中的每个单词
- 将单词添加到集合中。
- 唯一单词数量 = 集合的大小

创建空集、向集合添加元素以及在每个单词添加后确定集合的大小都是标准的集合操作。读取文件中的单词可以作为单独的任务来处理。

## 步骤 3 构建唯一单词集合。

要构建唯一单词集合，我们必须从文件中读取单个单词。为简单起见，我们使用具体的文件名。不过，对于更实用的程序，文件名应从用户处获取。

```
inputFile = open("nurseryrhyme.txt", "r")
for line in inputFile:
    theWords = line.split()
    for word in theWords:
        Process word
```

处理单词涉及将其添加到单词集合中。但在统计唯一单词时，单词不能包含任何非字母字符。此外，单词的大写形式必须被视为与非大写形式相同。为了帮助处理这些特殊情况，让我们设计一个单独的函数，可在将单词添加到集合之前对其进行“清理”。

## 步骤 4 清理单词。

要剔除所有非字母字符，我们可以遍历字符串，一次一个字符，构建一个新的干净单词。

```
def clean(string):
    result = ""
    for char in string:
        if char.isalpha():
            result = result + char
    return result.lower()
```

## 步骤 5 将函数合并为单个程序。

实现 main 函数并将其与其他函数定义合并到单个文件中。以下是完整程序：

```
ch08/countwords.py
##
#
# This program counts the number of unique words contained in a text document.
#
def main() :
    uniquewords = set()

    filename = input("Enter filename (default: nurseryrhyme.txt): ")
    if len(filename) == 0 :
       filename = "nurseryrhyme.txt"
    inputFile = open(filename, "r")

    for line in inputFile :
        thewords = line.split()
        for word in thewords :
            cleaned = clean(word)
            if cleaned != "" :
                uniquewords.add(cleaned)

    print("The document contains", len(uniquewords), "words.")

## Cleans a string by making letters lowercase and removing characters
# that are not letters.
# @param string the string to be cleaned
# @return the cleaned string

def clean(string) :
    result = ""
    for char in string :
       if char.isalpha() :
            result = result + char

    return result.lower()

# Start the program.
main()
```

### 程序运行

该文档包含 57 个单词。

## 使用 Python 集合而非列表进行高效集合操作

当你编写管理唯一项目集合的程序时，集合比列表高效得多。一些程序员更喜欢使用熟悉的列表，用 if (item not in itemList) itemList.append(item) 替换 itemSet.add(item)

![](img/750b92790cdabe8df976962ba8bc905d_435_0.png)

但是，生成的程序要慢得多。尝试 ch08/countwords2.py，即工作示例 8.1 中程序的列表版本，使用文件 war-and-peace.txt。在我们的测试机上，它需要 45 秒，而集合版本只需 4 秒。

## 哈希

要检查列表是否包含特定值，你需要遍历列表，直到找到匹配项或到达末尾。如果列表很长，这是一项耗时的操作。集合可以更快地查找元素，因为它们不需要维护元素的顺序。在内部，Python 集合使用一种称为哈希表的数据结构。

哈希表的基本思想很简单。集合元素被分组为共享相同特征的较小元素集合。你可以想象一组书籍的哈希集，为每种颜色设置一个组，这样相同颜色的书籍就在同一组中。要查找一本书是否已存在，你不需要将其与所有书籍比较，而只需与同一颜色组中的书籍比较。

> 集合实现会安排元素，以便可以快速定位它们。

![](img/750b92790cdabe8df976962ba8bc905d_436_0.png)

在这个书架上，相同颜色的书被放在一起。同样，在哈希表中，具有相同哈希码的对象被放在同一组中。

实际上，哈希表不使用颜色，而是使用可从元素计算得出的整数值（称为哈希码）。在 Python 中，hash 函数计算哈希码。以下是一个交互式会话，显示了几个哈希码：

```
>>> hash(42)
42
>>> hash(4.2)
461168601842739204
>>> hash("Gumby")
181778348220604920
```

要检查一个值是否在集合中，可以计算 hash(value)，然后将该值与具有相同哈希码的元素进行比较。可能存在多个具有相同哈希码的元素，但不会太多。

在 Python 中，只能从可哈希的值构建集合。数字和字符串可以包含在集合中。但无法对可变值（如列表或集合）进行哈希。因此，在 Python 中不能构建集合的集合。如果需要收集序列，请使用元组集合（参见专题 6.4）。

![](img/750b92790cdabe8df976962ba8bc905d_436_1.png)

哈希函数为大多数值生成不同的哈希码，使它们在哈希表中分散开来。

## 计算机与社会 8.1 标准化

![](img/750b92790cdabe8df976962ba8bc905d_437_0.png)

你每天都能体验到标准化带来的好处。当你购买灯泡时，可以确信它适合灯座，而无需在家测量灯座和商店里的灯泡。你可以购买手电筒灯泡，期望它们适合你的手电筒。如果你购买了使用非标准灯泡的手电筒，标准化可能会带来麻烦。此类手电筒的替换灯泡可能难以获取且价格昂贵。

程序员也有类似的标准化愿望。当你编写 Python 程序时，你希望它在每台运行 Python 代码的计算机上都以相同的方式工作。而且不应该关心是谁编写了 Python 实现。例如，有一个在 Java 虚拟机（JVM）上运行的 Python 版本，因此它可以正确工作。在大多数情况下，它可以正确工作。为了严格定义 Python 语言，所有利益相关方都需要就该定义达成一致。对技术工件行为的正式定义，足够详细以确保互操作性，称为标准。谁来制定标准？一些最成功的标准是由志愿者团体创建的，例如互联网工程任务组（IETF）和万维网联盟（W3C）。IETF 标准化互联网中使用的协议，例如交换电子邮件消息的协议。W3C 标准化超文本标记语言（HTML），即网页格式。这些标准在创建万维网作为不受任何单一公司控制的开放平台方面发挥了关键作用。

许多编程语言，例如 C++ 和 Scheme，已由独立的标准组织标准化，例如美国国家标准学会（ANSI）和国际标准化组织（简称 ISO，不是首字母缩写；参见 http://www.iso.org/iso/about/discover-iso/. iso-name.html）。ANSI 和 ISO 是行业专业人士的协会，他们志愿投入时间，从汽车轮胎到信用卡形状再到编程语言，无所不包。

新技术的发明者通常希望其发明成为标准，以便其他供应商生产与该发明配合使用的工具，从而提高其成功的可能性。另一方面，通过控制标准的实现，发明者可能会失去对标准的控制。

Python 语言从未由独立的标准组织标准化，而是依赖于其创始人领导下的非正式社区，该创始人被称为“终身仁慈独裁者” Guido van Rossum。缺乏标准限制了该语言的吸引力。例如，政府可能不希望在持续二十年的项目中使用 Python。毕竟，仁慈独裁者可能并不总是存在，或者可能不再仁慈。政府和大型组织通常坚持使用标准化产品。

不幸的是，并非所有标准都平等创建。大多数标准委员会试图编纂最佳实践并创建长期有用的标准。有时，流程会崩溃，一个自私的供应商试图通过强硬或劫持的方式控制一切。这种情况发生在办公文档的 OOXML 标准中，该标准在 5000 多页中列出了 Microsoft 办公格式的任意且不一致的细节。理论上，非常勤勉的供应商应该能够开发互操作产品，但在其发布几年后，甚至连 Microsoft 都未能做到。

作为计算机专业人士，在你的职业生涯中，会有多次需要决定是否支持某个特定标准。例如，当你需要生成文档时，可能需要在 HTML 或 OOXML 之间做出选择。或者考虑一个更简单的例子。在本章中，你将学习字典和 Python 库。可以更高效地实现这些集合。你应该在自己的代码中使用库集合，还是应该自己实现更好的集合？大多数软件工程师只有在有非常重要的理由偏离标准实现时，才会“另起炉灶”。

## 8.2 字典

> 字典保持键与值之间的关联。

字典是一个保持键与值之间关联的容器。字典中的每个键都有一个关联的值。键是唯一的，但一个值可能与多个键关联。图 7 给出了一个典型示例：一个将名称与颜色关联的字典可能描述各人的最爱颜色。字典结构也称为映射，因为它将唯一键映射到一个值。它存储键、值以及它们之间的关联。

