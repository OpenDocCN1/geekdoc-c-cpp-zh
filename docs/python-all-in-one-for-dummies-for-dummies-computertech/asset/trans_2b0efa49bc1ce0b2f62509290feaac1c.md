

## IN THIS CHAPTER

- 定义和使用列表
- 处理信息集合
- 什么是元组，谁在乎？
- 元组何时理想
- 如何创建元组
- 访问元组数据

## Chapter 3

### 使用列表和元组加速

有时在代码中，你一次只处理一个数据项，例如某人的姓名、单价或用户名。也有很多时候你需要处理较大的数据集，例如人名列表或产品及其价格列表。在大多数编程语言中，这些数据集通常被称为列表或数组。

Python 提供了很多非常出色的方法，以简单、快速、高效的方式处理各种数据集合。你将在本章中了解这些方法。一如既往，我鼓励你在阅读本章时，在 Jupyter 笔记本或 .py 文件中动手跟练。“实践”真的有助于“理解”，并能帮助你更好地掌握知识。

### 定义和使用列表

Python 中最简单的数据集合是列表。我们在上一章中提供了这些示例。列表是方括号内用逗号分隔的任意数据项列表。通常，你使用等号为列表赋名，就像处理变量一样。如果列表包含数字，则不要在数字周围使用引号。例如，下面是一组测试分数：

```
scores = [ 88, 92, 79, 93, 85, 94 ]
```

如果列表包含字符串，则一如既往，这些字符串应用单引号或双引号括起来，如本示例所示：

```
students = [ "Mark", "Amber", "Todd", "Anita", "Sandy" ]
```

要在屏幕上显示列表内容，可以像打印普通变量一样打印它。例如，在定义该列表后在代码中执行 `print(students)`，屏幕上将显示以下内容。

```
[ 'Mark', 'Amber', 'Todd', 'Anita', 'Sandy' ]
```

这可能不完全是你想要的。但别担心，Python 提供了很多访问列表中数据并按喜好显示的好方法。

### 按位置引用列表项

列表中的每个项都有一个位置编号，从零开始，尽管你不可见任何数字。你可以使用列表名后跟方括号内的数字来引用列表中的任何项。换句话说，使用以下语法：

```
listname[x]
```

### 非常、非常长的列表

本章中的所有列表都很短，以便示例易于理解和管理。但在现实生活中，你可能会有包含数百甚至数千个经常变化的项的列表。你不会直接将此类列表输入代码，因为这样会使代码难以处理。你更可能将此类列表存储在外部文件或外部数据库中，这样一切都更容易管理。

本章学到的所有技术都适用于存储在外部文件中的列表。唯一的区别是，你需要先编写代码将数据加载到列表中。这比尝试将每个列表直接输入代码要容易得多。但在着手处理那些非常大的列表之前，你需要知道所有处理它们的技术。所以在尝试转向管理外部数据之前，请先坚持学完本章。你会庆幸自己这样做了。

将 listname 替换为你要访问的列表的名称，将 x 替换为你想要的项的位置编号。记住，第一项始终是编号零，而不是一。在下面的第一行中，我定义了一个名为 students 的列表，然后打印该列表中的第零项。执行代码的结果是显示名字 Mark。

```
students = ["Mark", "Amber", "Todd", "Anita", "Sandy"]
print(students[0])
Mark
```

在读取列表项时，专业人士会在数字前使用单词 sub。例如，students[0] 会被读作 students sub zero。

下一个示例显示了一个名为 scores 的列表。print() 函数打印列表中最后一个分数的位置编号，即 4（因为第一个始终是零）。

```
scores = [88, 92, 78, 90, 84]
print(scores[4])
84
```

如果你尝试访问不存在的列表项，会得到“索引超出范围”错误。索引部分是对方括号内数字的引用。例如，图 3-1 显示了一个 Jupyter 笔记本中的小实验，我们创建了一个分数列表，然后尝试打印 scores[5]。它失败并生成错误，因为没有 scores[5]。只有 scores[0]、scores[1]、scores[2]、scores[3] 和 scores[4]，因为计数始终从列表中的第一个零开始。

![](img/dcee1ad8be3cf272156328b546ca6285_166_0.png)

### 遍历列表

要访问列表中的每个项，只需使用带有以下语法的 for 循环：

```
for x in list:
```

将 x 替换为你选择的变量名。将 list 替换为列表的名称。使代码易读的简单方法是始终为列表名使用复数（如 students、scores）。然后你可以为变量名使用单数形式（student、score）。这种方法也不需要使用下标数字（方括号内的数字）。例如，以下代码打印 scores 列表中的每个分数：

```
for score in scores:
    print(score)
```

记住始终缩进循环内要执行的代码。图 3-2 显示了一个更完整的示例，你可以在其中看到在 Jupyter 笔记本中运行代码的结果。

![](img/dcee1ad8be3cf272156328b546ca6285_167_0.png)

### 检查列表是否包含某项

如果你希望代码检查列表内容以查看是否已包含某项，请在 if 语句或变量赋值中使用 in listname。例如，图 3-3 中的代码创建了一个姓名列表。然后，两个变量存储了在列表中搜索 Anita 和 Bob 的结果。打印每个变量的内容显示，对于列表中包含的姓名（Anita），结果为 True；测试 Bob 是否在列表中则结果为 False。

![](img/dcee1ad8be3cf272156328b546ca6285_168_0.png)

### 获取列表长度

要确定列表中有多少项，请使用 len() 函数（length 的缩写）。将列表名放在括号内。例如，将以下代码输入 Jupyter 笔记本或 Python 提示符或其他环境中：

```
students = ["Mark", "Amber", "Todd", "Anita", "Sandy"]
print(len(students))
```

运行该代码会产生以下输出：

```
5
```

列表中确实有五项，但最后一项的编号始终比总数少一，因为 Python 从零开始计数。因此，最后一项 Sandy 实际上指的是 students[4]，而不是 students[5]。

### 向列表末尾添加项

当你希望代码向列表末尾添加新项时，请使用 .append() 方法，并在括号内放入要添加的值。你可以在引号内使用变量名或字面量值。例如，在图 3-4 中，students.append("Goober") 这一行将名字 Goober 添加到列表。students.append(new_student) 这一行将变量 new_student 中存储的任何新名字添加到列表。.append() 方法始终在列表末尾添加。因此，当你打印列表时，会在末尾看到这两个新名字。

```
# Create a list of strings (names).
students = ["Mark", "Amber", "Todd", "Anita", "Sandy"]
# Add the name Goober to the list
students.append("Goober")
new_student = "Amanda"
# Add whatever name is in new_student to the list.
students.append(new_student)
# Print the entire list
print(students)
['Mark', 'Amber', 'Todd', 'Anita', 'Sandy', 'Goober', 'Amanda']
```

图 3-4：向列表末尾追加两个新名字。

你可以使用测试来查看某项是否在列表中，并且仅在该项不存在时才将其追加。例如，以下代码不会将名字 Amber 添加到列表，因为该名字已在列表中：

```
student_name = "Amanda"
# Add student_name but only if not already in the list.
if student_name in students:
    print (student_name + " already in the list")
else:
    students.append(student_name)
    print (student_name + " added to the list")
```

### 向列表中插入项

虽然 append() 方法允许你向列表末尾添加项，但 insert() 方法允许你将项添加到列表的任何位置。insert() 的语法是

```
listname.insert(position, item)
```

将 listname 替换为列表的名称，将 position 替换为你想要插入项的位置（例如，0 表示使其成为第一项，1 表示使其成为第二项，依此类推）。将 item 替换为你想要放入列表的值，或包含该值的变量名。

例如，以下代码将 Lupe 设为列表的第一项：

```
# Create a list of strings (names).
students = ["Mark", "Amber", "Todd", "Anita", "Sandy"]
```

