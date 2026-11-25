

以下是在 Python 中以读取模式打开文件的示例：

```
file_object = open("example.txt", "r")
```

这将以读取模式打开文件 "example.txt" 并返回一个文件对象，可用于读取文件内容。处理完文件后，应使用文件对象的 close() 方法将其关闭。

以下是读取文件内容并关闭文件的示例：

### 代码 9.1：读取文件内容的程序。

```
file_object = open("example.txt", "r")
print(file_object.read())
file_object.close()
```

您也可以使用上下文管理器打开文件，退出代码块时会自动关闭文件。

```
with open("example.txt", "r") as file_object:
    print(file_object.read())
```

需要注意的是，您尝试打开的文件应存在于 Python 脚本运行的目录中，否则会引发 FileNotFoundError。

### 9.1.2 文件模式

Python 中的文件模式用于指定打开文件时应具有的访问类型。模式可以使用以下字符以字符串形式指定：

### 表 9.1：不同的文件模式

| 模式 | 说明 |
| :--- | :--- |
| 'r' | 以读取模式打开文本文件。（默认） |
| 'w' | 以写入模式打开文件。如果文件不存在则创建，如果存在则截断文件。 |
| 'x' | 以独占创建模式打开文件。如果文件已存在，则引发 FileExistsError。 |
| 'a' | 以写入模式打开文件。如果文件不存在则创建。指针放置在文件末尾。如果文件存在，数据将被追加。 |
| 'b' | 二进制模式 |
| 't' | 文本模式（默认） |

您也可以组合使用这些模式，例如 'rb' 用于读取二进制文件，或 'w+' 用于同时读取和写入。

### 9.1.3 文件对象属性

Python 中的文件对象具有多个属性，用于提供文件信息或允许更改文件设置。以下是一些常见属性：

- name: 文件对象关联的文件名。
- mode: 打开文件的模式，以字符串形式表示（例如 'r'、'w'、'a'）。
- closed: 一个布尔值，指示文件是否已关闭。
- encoding: 文件使用的编码名称，如果以文本模式打开。
- newlines: 文件使用的换行模式，如果以文本模式打开。

以下是使用其中一些属性的示例：

```
f = open("example.txt", "r")
print(f.name)
f.close()
```

这将打印文件名 "example.txt"

### 9.1.4 文件编码

Python 中的文件编码是指字符在文件中的表示方式。Python 中最常用的文件编码是 UTF-8 和 UTF-16。UTF-8 是一种可变宽度编码，可以表示所有 Unicode 字符，而 UTF-16 使用固定宽度编码，每个字符需要 2 字节。在 Python 中打开文件时，可以使用 open() 函数的 encoding 参数指定编码。例如，要使用 UTF-8 编码打开名为 "example.txt" 的文件，请使用以下代码：

```
with open("example.txt", "r", encoding="utf-8") as f:
    content = f.read()
```

如果打开文件时不指定编码，Python 会尝试使用名为 chardet 的库自动检测编码。但是，此方法可能并不总是可靠，因此明确指定编码是一种良好的做法。

您也可以使用 io 模块以特定编码打开文件。

```
import io
with io.open("example.txt", "r", encoding="utf-8") as f:
    content = f.read()
```

需要注意的是，如果处理非英文文本，应始终指定文件的编码，以确保文本正确显示。

### 9.1.5 关闭文件

在 Python 中，文件在不再需要后必须关闭，以释放系统资源并确保对文件所做的更改被正确保存。在 Python 中关闭文件有两种方法：使用 close() 方法和使用 with 语句。close() 方法用于关闭使用 open() 函数打开的文件。例如，以下代码以读取模式打开名为 "example.txt" 的文件，读取其内容，然后关闭文件：

```
f = open("example.txt", "r")
content = f.read()
f.close()
```

需要注意的是，如果忘记关闭文件，或在文件打开时发生错误，文件可能处于不一致状态，数据可能会丢失。一种更推荐的打开和关闭文件的方法是使用 with 语句。with 语句会自动处理文件关闭，即使发生错误也是如此。以下是一个示例：

```
with open("example.txt", "r") as f:
    content = f.read()
```

当 with 语句下缩进的代码块执行完毕时，文件会自动关闭。值得注意的是，open() 函数返回的文件对象还有一个 __exit__() 方法，当 with 语句下缩进的代码块执行完毕时会调用该方法，__exit__() 方法随后会调用 close() 方法。

## 9.2 write() 和 read() 方法

在 Python 中，write() 和 read() 方法用于从文件读取数据和向文件写入数据。

write() 方法用于向文件写入数据。它接受一个字符串作为参数并将其写入文件。例如，以下代码以写入模式打开名为 "example.txt" 的文件，向文件写入一些文本，然后关闭文件：

### 9.2.1 向文件写入

在 Python 中，可以使用文件对象的 write() 方法向文件写入。write() 方法接受一个字符串作为参数并将其写入文件。

以下是向新文件 "example.txt" 写入的示例

```
with open("example.txt", "a") as f:
    f.write("This is an additional line.")
```

您也可以通过将字符串列表传递给 writelines() 方法来向文件写入多行。它将列表的每个元素作为文件中的单独一行写入。

```
lines = ["Line 1", "Line 2", "Line 3"]
with open("example.txt", "w") as f:
    f.writelines(line + "\n" for line in lines)
```

值得注意的是，write() 方法以字节而非字符串形式写入数据，因此如果要写入字符串数据，需要先使用 encode() 方法对其进行编码。

```
with open("example.txt", "w", encoding="utf-8") as f:
    f.write("Hello, World!")
```

您也可以在 Python 中使用 io 模块写入文件

```
import io
with open("example.txt", "w", encoding="utf-8") as f:
    f.write("Hello, World!")
```

### 9.2.2 从文件读取

在 Python 中，可以使用文件对象的 read() 方法从文件读取。read() 方法读取文件的全部内容并将其作为字符串返回。

以下是读取文件 "example.txt" 内容的示例：

```
with open("example.txt", "r") as f:
    content = f.read()
    print(content)
```

您也可以通过向 read() 方法传递参数来分块读取文件，而不是一次性读取整个文件。该参数是每次要读取的字节数。例如，以下代码读取文件的前 100 字节：

```
with open("example.txt", "r") as f:
    content = f.read(100)
    print(content)
```

## 9.3 Python 文件方法

在 Python 中，有几个内置方法可用于处理文件：

### 表 9.2：内置文件方法

| 方法名 | 说明 |
|---|---|
| open(file, mode) | 此函数用于打开文件并返回文件对象。file 参数是文件名，mode 参数用于指定打开文件的模式，例如 'r' 表示读取，'w' 表示写入，'a' 表示追加。 |
| file.read([size]) | 此方法从文件中最多读取 size 个字节。如果未指定 size 参数，则读取整个文件。 |
| file.readline() | 此方法从文件中读取单行。 |
| file.readlines() | 此方法读取文件的所有行并将其作为列表返回。 |
| file.write(string) | 此方法将字符串的内容写入文件。 |
| file.writelines(list) | 此方法将字符串列表写入文件。 |
| file.seek(offset[, whence]) | 此方法将文件位置更改为给定的偏移量。whence 参数是可选的，默认值为 0，表示绝对文件定位。 |
| file.tell() | 此方法返回当前文件位置。 |
| file.close() | 此方法关闭文件。 |

