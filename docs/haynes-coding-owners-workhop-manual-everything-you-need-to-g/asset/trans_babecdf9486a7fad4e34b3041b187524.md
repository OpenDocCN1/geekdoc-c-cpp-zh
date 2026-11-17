

再次提醒，不要忘记我们对列表和元组中的元素从零开始计数。所以在第 3 行，我们告诉 Python 在元素 1（即列表中的第二个元素 60）之前插入值 10。这里的结果是，列表随后包含 20、10、60、500 等等。

要删除项目，我们有几个可用的功能。我们可以告诉 Python 在列表中搜索特定值，并删除它看到的第一个实例。考虑这段代码：

```
LISTING 64:
1 mylist = [10, 20, 60, 500, 1200, 9000]
2
3 mylist.remove(500)
4 print(mylist)
```

遍历列表并删除带有此值的第一个元素

之后，列表包含 20、60、1200 和 9000。但是，如果列表中包含多个 500，而你想全部删除它们怎么办？你可以直接复制粘贴 'remove' 代码，但如果你正在处理一个非常长的列表，并且不确定里面有多少个包含 500 的元素，你可能会有点不知所措。

幸运的是，有一个解决方案。（确实，有多种解决方案，这在 Python 中很常见，但这里我们将专注于一个简单直接的方法。）使用 'mylist.count(x)'，其中 'x' 是我们要搜索的值，我们可以找出列表中有多少个 'x' 的实例。然后，我们可以将该数字用于 'for' 循环，结合 range 来遍历列表，直到删除所有实例。让我们取 Listing 64 中的列表，向其中添加几个 500，看看这是如何工作的：

```
LISTING 65:
1 mylist = [500, 20, 60, 500, 1200, 500, 9000, 500]
2
3 for x in range(0, mylist.count(500)):
4     mylist.remove(500)
5
6 print(mylist)
```

从零开始
循环次数等于列表中 500 出现的次数
删除包含 500 的元素

你会记得本书前面介绍过的 range 功能，它为 'for' 循环提供一组数字进行迭代。在这种情况下，我们告诉 'for' 运行循环的次数等于 'mylist.count(500)' 返回的次数——换句话说，就是 500 在列表中出现的次数。然后，在第 4 行，我们在循环的每次迭代中删除元素。因此，最终结果是所有 500 都被删除。

要根据元素在列表中的位置而不是其内容来删除元素，我们可以使用 'pop()'。这也会告诉我们元素在被删除前包含什么，如果我们想用它做其他事情，这很有用。让我们看看它的实际操作——并使其交互式：

```
LISTING 66:
1 mylist = [10, 20, 60, 500, 1200, 9000]
2 print(mylist)
3
4 x = int(input("Enter an element to remove: "))
5     # Store results from pop() here
6 y = mylist.pop(x)
7
8 print("I'll continue!", y)
```

从列表中删除此位置的元素

在这里，我们像往常一样以一个列表开始。然后让用户输入一个对应列表中位置的数字，并删除该位置的元素——将其从列表中“弹出”。但是！我们还将其旧值存储在 'y' 变量中，以后可以使用。因此，当你运行此程序时，如果输入 0（零），它将显示 10，即列表中的第零个元素。如果输入 1，你将看到 20，以此类推。

![](img/1ce1cfa4b66d7134704755403865ddaf_64_0.png)

## 字典

我们已经看到，元组和列表是在单个名称下将数据片段分组在一起的非常有用的方式。但是，这两种数据类型都有一个局限性：你需要使用数字来引用其中的单个元素。在许多情况下这没问题，但如果每个项目都有自己的名称，难道不是更有用吗？

这时 Python 的字典就派上用场了。它们与元组和列表很相似，但我们可以为元素提供自定义名称，然后使用这些名称来引用特定元素——而不是仅仅使用数字。让我们以公司员工为例，首先列出他们的电话分机号。在这段代码的第一行，我们创建一个字典，其中每个名称都有一个数字：

```
LISTING 67:
employees = {"Bob": 1234, "Steve": 5678, "Mike": 9012}
print(employees["Steve"])
```

要创建字典，我们使用花括号。在其中，我们放置由冒号 (:) 连接的 '键' 和 '值' 对。键是我们用来引用字典中元素的东西，值是它们的数据。因此，Listing 67 的第 1 行创建了一个包含名为 'Bob'、'Steve' 和 'Mike' 的三个元素的字典。它们分别包含值 1234、5678 和 9012。（请注意，字典可以包含数字和字符串的混合数据——后者通常需要用双引号括起来。）在第 3 行，我们告诉 Python 打印字典中的一个元素。但是！与元组或列表不同，我们不需要在此处为元素指定数字。相反，我们可以提供一个名称，这对于许多类型的数据来说更有用且更易于处理。因此，当我们告诉 Python 显示名为 'Steve' 的 'employee' 字典元素时，它会打印与之匹配的数字——在此例中为 5678。让我们看看可以对字典执行的更多操作。与列表一样，我们可以更改数据

> 提示
> 在这里，我们使用字符串作为字典中的键名，但你也可以使用数字（省略双引号）作为键。请注意，键名必须是唯一的——如果你最终得到一个包含多个共享相同键名的项目的列表，你的程序几乎肯定会包含难以调试的错误。

```
LISTING 68:
employees = {"Bob": 1234, "Steve": 5678, "Mike": 9012}
employees["Bob"] = 7654
print(employees["Bob"])
del employees["Steve"]
employees["John"] = 5432
print(employees)
```

在这里，我们创建与 Listing 67 中相同的字典，但在第 3 行，我们更改键为 'Bob' 的元素中存储的数字。在第 6 行，我们从字典中删除 'Steve' 元素，在第 7 行，我们告诉 Python 添加一个新元素，其键为 'John'，值为 5432。这里的最后一行代码显示字典——显示其键和值——因此你可以看到最终结果，包含项目 'Bob'、'John' 和 'Mike'。

要查明字典是否包含特定元素，我们可以将 'in' 关键字与字典名称和键结合使用。这使我们能够开始构建更高级的程序，例如在 Listing 69 中，我们从用户那里获取员工姓名，然后显示相应的电话号码：

### 清单 69

```
LISTING 69:
1 employees = {'Bob': 1234, 'Steve': 5678, 'Mike': 9012}
2
3 text = ''
4
5 while text != 'q':
6     text = input("Enter a name, or 'q' to quit: ")
7
8     if text in employees:
9         print(employees[text])
10    else:
11        print('Not found')
```

在这里，我们在第 5 行开始一个循环，它获取用户输入，并在仅输入 'q' 时结束循环（和程序）。如果用户输入一个名称（区分大小写），我们在第 8 行检查它是否匹配 employees 字典中的键，使用前述的 'in' 关键字。如果找到键——也就是说，如果用户输入 'Bob'、'Steve' 或 'Mike'，则显示相应的值。否则，程序打印一条 'Not found' 消息。

## 一个实际示例

根据我们迄今所学的一切，我们现在可以构建一个有用的小型员工目录程序，如 Listing 70 所示。我们目前还不知道的一件事是如何从磁盘加载和保存数据——但我们将在本书后面介绍这一点。目前，我们创建几个 'stub' 加载和保存函数，它们不执行任何操作，但提醒我们以后需要用可用代码填充它们。（在编码中，使用 'XXX' 表示需要关注的事物很常见——这使得在编辑器中搜索这些事物变得容易。）所以，这是我们完全功能（除了加载/保存）的程序。我们打印一条欢迎消息，要求用户输入一个单字母命令，然后执行相应的操作：

### 清单 70

```
LISTING 70:
1 def load_data(filename):
2     print("XXX NOT IMPLEMENTED")
3
4 def save_data(filename):
5     print("XXX NOT IMPLEMENTED")
6
7 employees = {'Bob': 1234, 'Steve': 5678, 'Mike': 9012}
8 text = ''
9
10 while text != 'q':
11     print("\n--- Employee Directory Tool 1.0 ---")
12     print("Enter 'f' to find, 'a' to add, 'd' to delete,")
13     print("'l' to load, 's' to save, 'q' to quit")
14     text = input("Your option: ")
15
16     if(text == 'f'):
17         text = input("Enter name: ")
18         if(text in employees):
19             print("Number:", employees[text])
20         else:
21             print('Not found')
22
23     elif(text == 'a'):
24         text = input("Enter new name: ")
25         num = int(input("Enter number: "))
26         employees[text] = num
27
28     elif(text == 'd'):
29         text = input("Enter name: ")
30         if(text in employees):
31             del employees[text]
32         else:
33             print('Not found')
34
35     elif(text == 'l'):
36         text = input("Enter filename to load: ")
37         load_data(text)
38
39     elif(text == 's'):
40         text = input("Enter filename to save: ")
41         save_data(text)
```

呼——这是我们迄今为止最长的程序！但它也是最实用的，在现实场景中演示了我们所涵盖的许多内容。你应该能够理解它，但我们会注意几件事。

