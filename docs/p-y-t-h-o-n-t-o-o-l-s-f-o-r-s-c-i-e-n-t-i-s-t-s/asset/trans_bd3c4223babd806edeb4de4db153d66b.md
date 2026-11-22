

```
'This is the second line.\n',
'This is the third line.']
```

```
In [72]: f.close()
```

由于输出是一个列表，你可以获取其长度、遍历它，等等，就像处理任何列表一样。

```
In [73]: len(lines)
Out[73]: 3
```

```
In [74]: for line in lines:
    ...:     print(line)
This is the first line.
This is the second line.
This is the third line.
```

在前面的方法中，行尾（EOL）标记被保留。这些是字符编码规范（如 ASCII）使用的控制字符，用于表示文本行的结束。如果你不想要这些，可以使用列表推导式将其去除：

```
In [75]: lines = [line.rstrip() for line in open('lines.txt', 'r')]
```

```
In [76]: lines
Out[76]:
['This is the first line.',
'This is the second line.',
'This is the third line.']
```

将前面的输出与 Out[71] 行中的输出进行比较。换行符（\n）已消失。rstrip() 字符串方法从字符串的右侧删除指定的尾随字符。如果未指定字符，它会删除行末的任何换行符或空白字符。

## 使用 with 语句关闭文件

由于关闭文件非常重要（而且容易被忽略），Python 提供了 with 语句，它会在嵌套代码块之后自动关闭文件。在本示例中，我们使用 with 语句和 open() 函数加载文本文件，然后使用 read() 方法获取文件的完整内容并将其赋值给 lines 变量：

```
In [77]: with open('lines.txt') as f:
    ...:     lines = f.read()
    ...:     print(lines)
This is the first line.
This is the second line.
This is the third line.
```

尽可能在打开文件时使用 with 语句，以确保文件被正确关闭。要检查文件是否已关闭，可以使用其 closed 属性，该属性返回 True 或 False：

```
In [78]: f = open('lines.txt', 'r')

In [79]: f.closed
Out[79]: False

In [80]: f.close()

In [81]: f.closed
Out[81]: True
```

## 写入文本文件

你可以使用文件对象的 write() 和 writelines() 方法将字符串写入文本文件（表 12-5）。让我们使用本人创作的一首俳句来试试。

要写入文件，你首先必须使用写入（'w'）文件访问模式打开它（参见表 12-4）。在控制台中输入以下内容：

```
In [83]: f = open('haiku.txt', 'w')
```

在写入模式下对文件调用 open() 要么创建一个指定名称的新文件（如果不存在），要么完全覆盖同名的现有文件，擦除其内容。在此例中，我们只需输入文件名，因为我们正在向当前工作目录写入。要写入其他位置，需要使用 chdir() 方法更改目录，或在文件名中包含目录路径。

现在我们有了文件对象，可以将字符串写入其中，在需要回车的地方使用换行符：

```
In [84]: f.write('Faraway cloudbanks\n')
Out[84]: 19

In [85]: f.write('That I let myself pretend\n')
Out[85]: 26

In [86]: f.write('Are distant mountains')
Out[86]: 21

In [87]: f.close()
```

输出表示每个字符串中的字符数（包括换行符）。在末尾关闭文件可释放系统资源，并防止你意外向文件写入更多数据。

让我们使用 read() 方法检查是否成功：

```
In [88]: with open('haiku.txt', 'r') as f:
...:     print(f.read())
```

请记住，使用 with 语句打开文件时，它会自动关闭。

逐行输入很麻烦。writelines() 方法允许你将字符串列表写入文件，类似于 readlines() 方法提供将文本文件读入列表的功能。下面的示例将一个新俳句创建为列表，覆盖现有的 haiku.txt 文件，将列表写入文件，然后读取该文件：

```
In [89]: poem = ['In city fields\n',
   ...:     'Contemplating cherry trees\n',
   ...:     'Strangers are like friends\n']
```

```
In [90]: with open('haiku.txt', 'w') as f:
   ...:     f.writelines(poem)
```

```
In [91]: with open('haiku.txt', 'r') as f:
   ...:     print(f.read())
In city fields
Contemplating cherry trees
Strangers are like friends
```

哎呀，我们忘记将俳句归功于大师一茂了。没问题。使用追加（'a'）文件访问模式，你可以向现有文本文件添加字符串，而不会覆盖原始内容：

```
In [92]: with open('haiku.txt', 'a') as f:
   ...:     f.write('\n--Issa')
```

```
In [93]: with open('haiku.txt', 'r') as f:
   ...:     print(f.read())
In city fields
Contemplating cherry trees
Strangers are like friends
--Issa
```

你还可以使用 writelines() 即时生成新文件内容，如下所示：

```
In [94]: with open('a_random_thought.txt', 'w') as f:
   ...:     f.writelines(line for line in poem if line.startswith('C'))
```

```
In [95]: with open('a_random_thought.txt', 'r') as f:
   ...:     print(f.read())
Contemplating cherry trees
```

在本示例中，我们过滤了 poem 列表，以便仅将以 C 开头的行写入新文件。

## 使用 pathlib 读取和写入文本文件

pathlib 模块的 Path 类也提供用于处理文件和文件夹的方法（表 12-6）。这些方法包含 open() 等内置函数，可以使简单的读写练习更加方便（假设你喜欢使用路径对象）。

### 表 12-6：用于处理文件和文件夹的一些有用 Path 方法

| Method | Description |
| :--- | :--- |
| Path.glob() | 为给定模式（如 *.py）生成所有匹配的文件 |
| Path.is_file() | 如果给定路径指向常规文件（或符号链接），则返回 True |
| Path.open() | 基于名称或路径 + 名称打开文件 |
| Path.read_bytes() | 将给定文件的内容作为 bytes 对象返回 |
| Path.read_text() | 将给定文件的内容作为字符串返回并关闭文件 |
| Path.rename() | 重命名文件或目录并返回新路径 |
| Path.replace() | 无条件重命名文件或目录并返回新路径 |
| Path.touch() | 在给定路径创建文件 |
| Path.write_text() | 以文本模式打开指定文件，写入内容，然后关闭文件 |

Path.read_text() 方法在幕后调用 open()，并将文件内容作为字符串返回。它还会自动关闭文件，类似于 with 语句。下面是控制台中的示例，使用前面章节中的 lines.txt 文件：

```
In [96]: from pathlib import Path

In [97]: p = Path('lines.txt')

In [98]: p.read_text()
Out[98]: 'This is the first line.\nThis is the second line.\nThis is the third line.'
```

请注意，你首先必须创建一个路径对象（p）。对于不熟悉 pathlib 的用户来说，与前一节中回顾的更传统的文件打开技术相比，这可能会令人困惑。

现在，让我们在 test1 文件夹中创建一个文件并使用 Path 写入内容。在控制台中输入以下内容：

```
In [99]: path = Path(Path.cwd() / 'test1' / 'another_haiku.txt')

In [100]: lines2 = 'Desolate moors fray\nblack cloudbank, broken, scatters\nin the pines, the graves'
```

```
In [101]: path.write_text(lines2)
Out[101]: 78

In [102]: print(path.read_text())
Desolate moors fray
Black cloudbank, broken, scatters
In the pines, the graves
```

Path.write_text() 方法将字符串作为参数。与 open() 类似，它会覆盖同名的现有文件。与 open() 不同，它不允许使用追加模式。不过，它会自动关闭文件。

你可以在 https://docs.python.org/3/library/pathlib.html 上阅读更多关于 pathlib 的内容。

## 测试你的知识

- 6. 哪些语句或方法会关闭文本文件？
  - a. with 语句
  - b. Path.read_text() 方法
  - c. Path.write_text() 方法
  - d. close() 方法
  - e. 以上全部

- 7. 将前一节中创建的 another_haiku.txt 文件重命名为 haiku_2.txt。使用 os 或 pathlib 模块之一。

- 8. 从第 15 个字符开始打印 haiku.txt 文件。

- 9. 向现有文本文件添加文本时使用哪种文件访问模式？
  - a. w
  - b. r
  - c. a
  - d. b

- 10. 判断正误：os.writelines() 方法将列表写入文件；Path.write_text() 方法将字符串写入文件。

## 处理复杂数据

文本文件方便且流行，但绝非唯一选择。迄今为止我们回顾的各种文件写入方法仅接受

