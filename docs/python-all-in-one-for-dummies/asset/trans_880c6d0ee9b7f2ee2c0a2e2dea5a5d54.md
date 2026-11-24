

```python
# Create a list of strings (names).
students = ["Mark", "Amber", "Todd", "Anita", "Sandy"]

# Add the name Goober to the list
students.append("Goober")

new_student = "Amanda"
# Add new_student to new_student to the list.
students.append(new_student)

# Print the entire list
print(students)
```
['Mark', 'Amber', 'Todd', 'Anita', 'Sandy', 'Goober', 'Amanda']

图 3-4：将两个新名字追加到列表末尾。

你可以使用测试来查看某个项是否在列表中，并且仅在该项不在列表中时才将其追加。例如，以下代码不会将名字 Amanda 添加到列表中，因为该名字已经在列表中：

```python
student_name = "Amanda"
# Add student_name but only if not already in the list.
if student_name in students:
    print(student_name + " already in the list")
else:
    students.append(student_name)
    print(student_name + " added to the list")
```

## 将项插入列表

append() 方法将项添加到列表末尾，而 insert() 方法将项添加到列表的任何位置。insert() 的语法是

```python
listname.insert(position, item)
```

将 listname 替换为列表的名称，将 position 替换为要插入项的位置（例如，0 表示使其成为第一个项，1 表示使其成为第二个项，以此类推）。将 item 替换为要放入列表中的值，或包含该值的变量名。

例如，以下代码将 Lupe 设为列表中的第一个项：

```python
# Create a list of strings (names).
students = ["Mark", "Amber", "Todd", "Anita", "Sandy"]
student_name = "Lupe"
# Add student_name to front of the list.
students.insert(0, student_name)
# Show me the new list.
print(students)
```

如果运行该代码，print(students) 将在插入新名字后显示列表，如下所示：

```
['Lupe', 'Mark', 'Amber', 'Todd', 'Anita', 'Sandy']
```

## 更改列表中的项

你可以使用 = 赋值运算符更改列表中的项，就像更改变量一样。确保在方括号中包含索引号以指示要更改哪个项。语法是

```python
listname[index] = newvalue
```

将 listname 替换为列表的名称，将 index 替换为要更改的项的下标（索引号）；并将 newvalue 替换为要放入列表项中的任何内容。例如，请看这段代码：

```python
# Create a list of strings (names).
students = ["Mark", "Amber", "Todd", "Anita", "Sandy"]
students[3] = "Hobart"
print(students)
```

运行此代码时，输出如下，因为 Anita 已更改为 Hobart：

```
['Mark', 'Amber', 'Todd', 'Hobart', 'Sandy']
```

## 合并列表

如果你有两个列表想要合并为一个列表，请使用带有以下语法的 extend() 函数：

```python
original_list.extend(additional_items_list)
```

在代码中，将 original_list 替换为要向其中添加新列表项的列表的名称。将 additional_items_list 替换为包含要添加到第一个列表中的项的列表的名称。以下是使用名为 list1 和 list2 的列表的简单示例。执行 list1.extend(list2) 后，第一个列表包含两个列表的项，如末尾 print() 语句的输出所示。

```python
# Create two lists of Names.
list1 = ["Zara", "Lupe", "Hong", "Alberto", "Jake"]
list2 = ["Huey", "Dewey", "Louie", "Nader", "Bubba"]
# Add list2 names to list1.
list1.extend(list2)
# Print list 1.
print(list1)
```
['Zara', 'Lupe', 'Hong', 'Alberto', 'Jake', 'Huey', 'Dewey', 'Louie', 'Nader', 'Bubba']

轻而易举，对吧？

你也可以通过用加号（+）连接列表来合并列表。例如，你可以使用 newlist = list1 + list2 这一行来创建一个名为 newlist 的新列表，该列表包含两个列表的所有项。

## 删除列表项

Python 提供了 remove() 方法，以便你可以从列表中删除任何值。如果某个项在列表中出现多次，则仅删除第一次出现的项。例如，以下代码显示一个字母列表，其中字母 C 重复了几次。然后代码使用 letters.remove("C") 从列表中删除字母 C：

```python
# Create a list of strings.
letters = ["A", "B", "C", "D", "C", "E", "C"]
# Remove "C" from the list.
letters.remove("C")
# Show me the new list.
print(letters)
```

执行此代码时，你会发现仅删除了第一个字母 C：

```
['A', 'B', 'D', 'C', 'E', 'C']
```

如果需要删除某个项的所有实例，可以使用 while 循环，只要该项仍在列表中就重复执行 .remove()。例如，如下所示，将 letter.remove("C") 放入一个 while 循环中，该循环对 letters 字符串中的每个字母 C 执行一次，将从列表中删除所有大写字母 C。

```python
while "C" in letters:
    letters.remove("C")
```

如果要根据项在列表中的位置删除项，请使用带有索引号的 pop() 而不是带有值的 remove()。如果要从列表中删除最后一项，请使用不带索引号的 pop()。例如，以下代码创建一个列表，删除第一项（0），然后删除最后一项（pop() 括号中为空）。打印列表证明这两项已被删除：

```python
# Create a list of strings.
letters = ["A", "B", "C", "D", "E", "F", "G"]
# Remove the first item.
letters.pop(0)
# Removes the last item.
letters.pop()
# Show the new list.
print(letters)
```

运行代码表明，弹出第一项和最后一项确实有效：

```
['B', 'C', 'D', 'E', 'F']
```

当你使用 pop() 从列表中弹出一项时，可以将该值的副本存储在某个变量中。例如，图 3-5 显示与前面相同的代码，但它将已删除内容的副本存储在名为 first_removed 和 last_removed 的变量中。最后它打印了列表并显示删除了哪些字母。

```python
# Create a list of strings.
letters = ["A", "B", "C", "D", "E", "F", "G"]
# Make a copy of first list item then remove it from the list.
first_removed = letters.pop(0)
# Make a copy of last list item then remove it from the list.
last_removed = letters.pop()
# Show the new list.
print(letters)
# Show what's been removed.
print("first_removed = " + first_removed + " last_removed = " + last_removed)
```
['B', 'C', 'D', 'E', 'F']
A 和 G 已从列表中删除。

图 3-5：使用 pop() 删除列表项。

Python 还提供了 del（delete 的缩写）命令，可根据索引号（位置）删除列表中的任何项。但同样，你必须记住第一项位于位置 0。因此，假设你运行以下代码以从列表中删除第 2 项：

```python
# Create a list of strings.
letters = ["A", "B", "C", "D", "E", "F", "G"]
# Remove item sub 2.
del letters[2]
print(letters)
```

运行该代码会再次显示列表，如下所示：

```
['A', 'B', 'D', 'E', 'F', 'G']
```

字母 C 已被删除，这是正确的删除项，因为字母的编号为 0、1、2、3，以此类推。

你也可以使用 del 删除整个列表，方法是去掉方括号和索引号。例如，图 3-6 中的代码创建一个列表，然后将其删除。删除后尝试打印列表会导致错误，因为在执行 print() 语句时列表不再存在。请注意，与返回已删除项的 pop 不同，del 只是删除而不返回任何内容。

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_159_0.png)

图 3-6：删除列表后尝试打印它会导致错误。

## 清空列表

如果你想删除列表的内容但不删除列表本身，请使用 .clear()。列表仍然存在，但它不包含任何项。换句话说，它是一个空列表。以下代码展示了如何测试这一点。运行代码会在末尾显示 []，这让你知道列表是空的：

```python
# Create a list of strings.
letters = ["A", "B", "C", "D", "E", "F", "G"]
# Clear the list of all entries.
letters.clear()
# Show me the new list.
print(letters)

[]
```

