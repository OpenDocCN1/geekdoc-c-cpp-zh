

你会收到一条错误消息，显示 `TypeError: 'tuple' object does not support item assignment`。这条消息告诉你，不能使用赋值运算符 `=` 来更改元组中某个项的值，因为元组是不可变的，这意味着其内容无法更改。

任何会修改（甚至只是复制）列表中数据的方法，当你尝试在元组上使用时都会导致错误。因此，列表方法 `.append()`、`.clear()`、`.extend()`、`.insert()`、`.pop()`、`.remove()`、`.reverse()` 和 `.sort()` 在处理元组时都会失败。简而言之，如果你想向用户展示数据，但又不想给他们任何修改信息的手段，那么使用元组是合理的。

## 使用集合

Python 还提供集合作为组织数据的一种方式。集合与列表的一个区别在于，集合中的项没有特定顺序。即使你按特定顺序定义集合，其中的项也不会获得用于标识其位置的索引号。

要定义集合，请使用花括号，而列表使用方括号，元组使用圆括号。例如，下面是一个包含一些数字的集合：

```
sample_set = {1.98, 98.9, 74.95, 2.5, 1, 16.3}
```

集合在某些方面与列表和元组相似。你可以使用 `len()` 来确定集合中有多少项。使用 `in` 来确定某项是否在集合中。

但你不能根据索引号获取集合中的某项。你也不能更改集合中已有的项。同样，你不能更改集合中项的顺序。因此，你不能使用 `.sort()` 对集合进行排序，也不能使用 `.reverse()` 来反转其顺序。

你可以使用 `.add()` 向集合中添加单个新项，如下例所示：

```
sample_set.add(11.23)
```

请注意，与列表不同，集合永远不会包含多个相同值的实例。因此，即使你多次将 11.23 添加到集合中，集合中也只会包含一个 11.23 的副本。

你还可以使用 `.update()` 向集合中添加多个项。但你要添加的项也应定义为方括号中的列表，如下例所示：

```
sample_set.update([88, 123.45, 2.98])
```

你可以复制一个集合。但是，由于集合没有定义的顺序，当你显示副本时，其项的顺序可能与原始集合不同，如下面的代码及其输出所示：

```
# Define a set named sample_set.
sample_set = {1.98, 89.9, 74.95, 2.5, 1, 16.3}
# Show the whole set
print(sample_set)
# Make a copy and show the copy.
ss2 = sample_set.copy()
print(ss2)
(1.98, 98.9, 2.5, 1, 74.95, 16.3)
(16.3, 1.98, 98.9, 2.5, 1, 74.95)
```

图 3-12 显示了一些示例代码及其输出。该代码创建一个名为 sample_set 的集合，然后使用各种 print() 语句输出信息。以下行在屏幕上显示整个集合：

```
print(sample_set)
```

```
# Define a set named sample_set.
# sample_set = {1.98, 89.9, 74.95, 2.5, 1, 16.3}
# Show the whole set
print(sample_set)
# Use len() to get the length of a set.
print(len(sample_set))
# Use in to determine if the set contains a value
print(74.95 in sample_set)
# The add() to add one item to a set.
# Use update() to add [a list] to a set.
sample_set.update([88, 123.45, 2.98])
print("sample_set offer add() and update()")
print(sample_set)
# Use remove() to set and print each item (right-aligned and formatted.
for price in sample_set:
    print("{:>10.2f}".format(price))
```

(1.98, 98.9, 2.5, 1, 74.95, 16.3)
6
True
Sample set after add() and update():
(1.98, 89.9, 2.5, 1, 2.98, 74.95, 11.23, 16.3, 88, 123.45)
loop through set and print each item formatted.
98.90
1.98
2.50
1.00
2.98
16.30
74.95
11.23
88.00
123.45

### 图 3-12：玩转 Python 集合。

此行显示 6，因为集合中有六项：

```
print(len(sample_set))
```

以下行显示 True，因为数字 74.95 在 sample_set 中：

```
print(74.95 in sample_set)
```

代码中的注释描述了其余行的作用。请注意代码末尾循环内的此命令：

```
print(f'{price:6.2f}')
```

每个数字都整齐地格式化为两位小数，因为代码使用了 f-string `:.2f`，它将每个数字右对齐并保留小数点后两位。

列表和元组是两种最常用的 Python 数据结构。集合似乎不如另外两种常用，但了解它们也很有好处。第四种（也是广泛使用的）Python 数据结构是字典，你将在下一章中了解它。

## 第 4 章

### 使用字典处理海量数据

- 创建字典
- 了解如何遍历字典
- 复制字典
- 删除字典中的项
- 使用多键字典

字典（在某些语言中也称为关联数组）有点像列表，我们在本小书的第 3 章中讨论过列表。但列表中的每个项不是由其在列表中的位置来标识，而是由一个键来标识。你可以定义键，它通常是字符串或数字。重要的是，它在字典中的每个项都是唯一的。

要理解唯一性为何重要，请考虑电话号码、电子邮件地址和社会安全号码。如果两个或更多人拥有相同的电话号码，那么每当有人拨打该号码时，所有这些人都会接到电话。如果两个或更多人拥有相同的电子邮件地址，所有这些人都会收到相同的电子邮件。如果两个或更多人拥有相同的社会安全号码，而其中一人欠税一百万美元，你最好希望能说服税务人员你不是那个欠税的人，即使你的社会安全号码出现在逾期账单上。

在本章中，你将了解有关 Python 数据字典的所有内容，以及如何在自己的应用程序中使用它们。

### 理解数据字典

如前所述，字典与列表类似，区别在于列表中的每个项都有一个唯一的键。你与键关联的值可以是数字、字符串、列表、元组——实际上几乎可以是任何东西。因此，你可以将字典视为类似于一个表格，其中第一列包含特定于该项的单个信息，第二列（即值）包含与该键相关且可能特定于该键的信息。在图 4-1 的示例中，左列包含每行唯一的键。第二列是分配给每个键的值。

| 键 | 值 |
|---|---|
| "htanaka" | "Haru Tanaka" |
| "ppatel" | "Priya Patel" |
| "bagarcia" | "Benjamin Alberto Garcia" |
| "zmin" | "Zhang Min" |
| "farooq" | "Ayesha Farooq" |
| "hajackson" | "Hanna Jackson" |
| "papatel" | "Pratyush Aarav Patel" |
| "hrjackson" | "Henry Jackson" |

左列显示人名的缩写。一些企业在为员工分配用户帐户和电子邮件地址时会使用这样的名称。

每个键对应的值不必是字符串或整数。它可以是 Python 中的任何数据类型，包括元组或列表。例如，在图 4-2 的字典中，每个键的值是一个列表，包含一个姓名、一个年份（可能是入职年份或出生年份）、一个数字（例如，该人申报的受赡养人数量）以及一个布尔值 True 或 False（例如，可能指示该人是否有公司手机）。目前，每个数据项代表什么并不重要。重要的是，对于每个键，你都有一个列表（用方括号括起来），其中包含关于该键的四条信息。

| 键 | 值 |
|---|---|
| "htanaka" | ["Haru Tanaka", 2000, 0, True] |
| "ppatel" | ["Priya Patel", 2015, 1, False] |
| "bagarcia" | ["Benjamin Alberto Garcia", 1999, 2, True] |
| "zmin" | ["Zhang Min", 2017, 0, False] |
| "farooq" | ["Ayesha Farooq", 2001, 1, True] |
| "hajackson" | ["Hanna Jackson", 1998, 0, False] |
| "papatel" | ["Pratyush Aarav Patel", 2011, 2, True] |
| "hrjackson" | ["Henry Jackson", 2016, 0, False] |

