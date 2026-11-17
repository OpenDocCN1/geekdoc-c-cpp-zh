

清单 86:

```
with open("image.dat", "rb") as myfile:
    # Read one byte from the file
    byte = myfile.read(1)
    # If it's an empty byte, we've reached the end of the file
    while byte != b"":
        # Display numeric value for content of byte
        print(ord(byte), end=" ")
        # Continue reading until file ends
        byte = myfile.read(1)
```

在第2行，'read' 操作从文件中读取一个字节，并返回一种称为字节对象的特殊数据类型。我们需要使用特定的格式来处理它，因此在第3行我们检查它是否为空，在引号前使用 'b' 以明确我们正在处理字节。如果字节为空，则表示已到达文件末尾——因此循环停止。否则，在第4行和第5行，我们使用 'ord' 以人类可读的格式打印字节中包含的值，从文件中获取另一个字节并继续循环。

这里我们正在进入相当高级的领域，归根结底，你对二进制数据的用途将完全取决于你最终编写的具体程序。解释如何解析各种图像、声音和视频格式远远超出了本书的范围（仅其中许多格式的规格说明就比这本指南还要大！），但现在你已经掌握了基础知识，以后可以随时研究特定文件格式的结构。

## 从命令行获取文件名

到目前为止，我们一直在使用硬编码到程序中的文件名。但在许多情况下，你希望用户提供文件名，通常是在运行程序时。例如，如果用户输入 'python test.py data.txt'，那么他/她正在将 'data.txt' 作为额外参数提供，告诉程序处理它。那么，我们如何在 Python 代码中获取这些信息呢？嗯，我们需要向操作系统（OS）寻求一些帮助。操作系统可以告诉刚刚启动的 Python 程序在命令行中给出了哪些额外参数。为此，我们告诉 Python 我们需要访问一些系统（'sys'）信息，将所有命令行参数（又称 'arguments'）放入一个我们可以使用的列表中。这就是我们在这里所做的：

清单 87:

```
import sys

if len(sys.argv) == 1:
    print("No filename specified")
    sys.exit()

try:
    infile_data = open(sys.argv[1], "r").read()
    print(file_data)
except OSError as err:
    print("File couldn't be opened.")
    print(err)
```

在第1行，我们将一个附加的 Python 功能块导入到程序中，这使我们能够访问一些系统信息和服务。（我们将在本书后面详细介绍 'import' 到底做什么，敬请期待！）完成此操作后，'sys.argv' 包含用户在运行程序时在命令行中输入的参数列表。这里有一点非常重要需要注意：列表中的第一个项目，'sys.argv[0]'，是程序本身的名称——即 'test.py' 或 'listing87.py' 或你为其命名的任何名称。这意味着用户在 'python test.py' 之后输入的第一个实际文件名最终会出现在 'sys.argv[1]' 中。如果用户在运行程序时添加了更多参数，它们将出现在 'sys.argv[2]'、'sys.argv[3]' 等等中。因此，为了查明用户是否提供了额外的文件名参数，我们在第2行进行检查：如果 'sys.argv' 列表中只有一个项目，那只是 Python 程序本身的名称，这意味着用户没有指定文件名。在这种情况下，我们打印一条消息并退出回到操作系统（错误代码为1，以防操作系统需要它——我们通常用1表示错误，0表示程序运行成功后退出）。但是，如果 'sys.argv' 列表中有多个项目，则意味着用户添加了一个文件名；如前所述，这将出现在 'sys.argv[1]' 中。因此，从第7行开始，我们尝试打开和读取此文件，如果文件无法读取或不存在，则会出错退出。

![](img/1ce1cfa4b66d7134704755403865ddaf_80_0.png)

## 保存你的结果

### 在文件中搜索

如果你需要在文件中查找特定信息，Python 提供了几种方法。首先，创建一个名为 'data.txt' 的纯文本文件，包含以下四行内容：

```
Fly me to the moon
Let me play among the stars
Let me see what spring is like
On a Jupiter and Mars
```

假设你的程序需要找出单词 'spring' 在这个文件中的位置。如果我们逐行检查，可以使用以下方法：

清单 88:

```
1 text_list = open("data.txt", "r").readlines()
2
3 for counter, line in enumerate(text_list):
4

5 loc = line.find("spring")
6

7 if loc != -1:
8     print("Found on line", counter + 1, "position", loc)
```

我们在清单59中介绍过 'enumerate'，它允许我们遍历列表的同时跟踪当前处于哪个项目。因此，在这个循环的第一次迭代中，'counter' 包含 0 —— 指的是 'text_list[0]'，即文件中的第一行。在下一次迭代中，'counter' 变为 1，以此类推。并且在每次循环迭代中，文本内容都会放入我们的 'line' 字符串变量中。

代码的第4行在这里起到了关键作用：它在 'line' 字符串变量中搜索文本 'spring'，如果找到，则返回其位置（即在多少个字符之后）。如果找不到 'spring'，'loc' 将获得值 -1。因此，我们可以在第6行检查这一点，然后在第7行打印位置（如果找到了 'spring'）。

> **提示**
> 想要在搜索时忽略大小写吗？这也是可能的：最佳方法是在数据文件的小写版本中搜索小写字符串。这样，所有内容都变为小写，因此会找到所有匹配项。为此，请将清单88第4行中的 'line.find' 修改为：'line.lower().find' —— 这会生成 'line' 中文本的小写版本。（请注意，这并不会永久更改 'line' 的内容——仅用于此次比较。）之后在括号内使用小写字符串，你就可以不区分大小写地查找数据。

请注意，在这种情况下，我们将 'counter' 变量加1，因为尽管正如我们所知，Python 从零开始计数列表中的项目，但人类倾向于从1开始计数文本行。所以试着运行这段代码，更改第4行中要搜索的内容，然后查看结果。

![](img/1ce1cfa4b66d7134704755403865ddaf_81_0.png)

## 查找并更改你的位置

让我们暂时回到二进制文件——具体来说，就像我们在清单86中所做的那样，一次加载一个字节。在处理文件的过程中，Python 会跟踪我们正在读取的确切字节，即我们在文件中的位置。我们可以让 Python “告诉”我们这些信息，并且如果需要，确实可以跳转到文件中的不同位置。

在以下示例中，我们再次使用 'image.dat' 文件。我们要求用户输入一个数字（0到255之间），我们的程序将显示文件中哪些字节包含该数字——换句话说，该数字出现在文件中的哪个位置。此外，我们要求用户输入一个 'offset'，即我们开始搜索的位置。因此，如果文件大小为100KB，即大约100,000个字节，如果我们为 offset 输入50,000，Python 将只在该点之后开始搜索（文件的后半部分）。让我们看看这是如何工作的：

清单 89:

```
1 num = int(input("Enter a number to find in
2 image.dat: "))
3 offset = int(input("Enter an offset to search from: "))
4

5 with open("image.dat", "rb") as myfile:
6     myfile.seek(offset)

7

8 byte = myfile.read(1)
9 while byte != b"":
10     if ord(byte) == num:
11         print(num, "found at position", myfile.tell() - 1)
12     byte = myfile.read(1)
```

这里一小段代码中包含了大量功能，所以让我们逐一分析。首先，我们从用户那里获取两个整数数值——要搜索的数字，以及搜索应开始的文件中的 offset。接下来，我们以只读二进制模式打开 'image.dat'，然后在第5行，我们 'seek' 或跳转到用户指定的位置。第一次测试此程序时，请为 offset 使用 0（零），然后尝试更改它以查看其带来的差异。

在第7行，我们从文件当前 offset 处读取一个字节，并将其存储在我们的 'byte' 变量中，为接下来的循环做准备。请注意，每次使用 'read' 时，Python 都会更新其针对文件的内部位置计数器。当我们想要知道这个位置时，我们要求 Python “告诉”我们，如第10行所示。由于 'read' 会递增位置，因此在第10行使用 'tell' 时，其位置现在位于找到数字之后。所以我们从结果中减去1，以获得找到数字的真实位置。

尝试搜索0到255之间的任何数字，这个程序将向你显示确切哪些字节包含这些数字。然后尝试更改 offset 以删除早期字节中的结果。

> **提示**
> 你知道 'seek' 会更改文件中后续 'read' 操作的当前位置。但是，如果你想回到文件开头并从那里重新开始读取呢？答案很简单：只需将 offset 指定为零——即使用 'myfile.seek(0)'。

