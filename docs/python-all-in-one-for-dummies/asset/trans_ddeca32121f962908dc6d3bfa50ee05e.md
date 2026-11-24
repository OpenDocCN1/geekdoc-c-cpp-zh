

```
content = f.read()
print(content)
```

content 变量存储了文本文件中所有内容的副本。我们打印该变量以显示其内容。文件中每行末尾的换行符在打印时会在屏幕上开始新的一行。

这里是使用 readlines() 而不是 read 的相同代码：

```
with open('quotes.txt') as f:
    content = f.readlines()
    print(content)
```

这段代码的输出如下：

```
["I've had a perfectly wonderful evening, but this wasn't it.",
 'Groucho Marx\n', "The difference between stupidity and genius is that\n genius has its limits.\n", 'Albert Einstein\n', 'We are all here on earth to help others; what on earth the others are here for, I have no idea.\n',
 'W. H. Auden\n', 'Ending a sentence with a preposition is something up\n with which I will not put.\n', 'Winston Churchill\n']
```

输出周围的方括号告诉你它是一个列表。列表中的每个项都用引号括起来并用逗号分隔。每个项末尾的 \n 是结束文件中行的换行符。

与 readlines()（复数）不同，readline() 从文件中只读取一行。该行从文件中的当前位置延伸到下一个换行符。再次执行 readline() 会读取文件中的下一行，以此类推。例如，假设你运行此代码：

```
with open('quotes.txt') as f:
    content = f.readline()
    print(content)
```

输出为

```
I've had a perfectly wonderful evening, but this wasn't it.
```

在此之后再次执行 readline() 将读取下一行。如你所料，在 readline() 和 readlines() 方面，你可能希望使用循环以更具控制力的方式访问所有数据。

## 遍历文件

你可以使用 readlines() 或 readline() 遍历文件。readlines() 方法始终一次性读取整个文件。因此，如果文件非常大，你的计算机可能在读取完文件之前内存（RAM）就耗尽了。但如果你知道文件的大小且它相对较小（也许只有几千行或更少数据），readlines() 是获取所有数据的快速方式。该数据将在列表中，因此你将遍历列表而不是文件。你也可以遍历二进制文件，但它们不像文本文件那样有文本行。因此，二进制文件是分块读取的，你将在本节末尾看到。

## 使用 readlines() 循环

当你使用 readlines() 读取文件时，你会一次性读取整个文件作为列表。因此，你并不是真正逐行遍历文件。相反，你遍历 readlines() 存储在内存中的项目列表。代码如下所示：

```
with open("quotes.txt") as f:
    # Reads in all lines first, then loops through.
    for one_line in f.readlines():
        print(one_line)
```

如果你运行此代码，输出将是双倍行距，因为每个列表项末尾都有一个换行符，然后 print 在每次循环中通常会添加自己的换行符。如果你想保留单倍行距，请在 print 语句中添加 end=""（确保在 = 后使用两个单引号或双引号且没有空格）。这是一个示例：

```
with open("quotes.txt") as f:
    # Reads in all lines first, then loops through.
    for one_line in f.readlines():
        print(one_line, end="")
```

此代码的输出如下：

I've had a perfectly wonderful evening, but this wasn't it.
Groucho Marx
The difference between stupidity and genius is that genius has its limits.
Albert Einstein
We are all here on earth to help others; what on earth the others are here for, I have no idea.
W. H. Auden

> Ending a sentence with a preposition is something up with which I will not
> put.
> Winston Churchill

假设你对该输出满意但想稍微改进一下。你希望在每个引语下方的名称缩进几个空格，并在名称下方添加一个空行。你该怎么做呢？嗯，Python 有一个内置的 enumerate() 函数，当与列表一起使用时，它会计算循环的次数，从 0 开始。因此，与前面示例中所示的 for 循环不同，你编写 for one_line in enumerate(f.readlines()):。在每次循环中，one_line[0] 包含该行的编号，one_line[1] 包含其内容（行的文本），你可以使用模运算符 % 查看计数器是否为偶数，该运算符返回除法后的余数。因此，当你对偶数计算 % 2（模 2）时，你总是得到 0。奇数除以 2 时余数始终为 1。因此，你可以这样编写代码：

```
with open("quotes.txt") as f:
    # Reads in all lines first, then loops through.
    # Count each line starting at zero.
    for one_line in enumerate(f.readlines()):
        # If counter is even number, print with no extra newline
        if one_line[0] % 2 == 0:
            print(one_line[1], end='')
        # Otherwise print a couple spaces and an extra newline.
        else:
            print(' ' + one_line[1])
```

输出如下：

```
I've had a perfectly wonderful evening, but this wasn't it.
Groucho Marx

The difference between stupidity and genius is that genius has its limits.
Albert Einstein

We are all here on earth to help others; what on earth the others are here
for, I have no idea.
W. H. Auden

Ending a sentence with a preposition is something up with which I will not
put.
Winston Churchill
```

## 使用 readline() 循环

如果你不太确定正在读取的文件的大小或运行应用程序的计算机中的 RAM 数量，使用 readlines() 读取整个文件可能有风险。如果没有足够的内存来容纳整个文件，当应用程序内存耗尽时会崩溃。为了保险起见，你可以一次遍历文件的一行，这样在任何给定时间内存中只有文件的一行内容。

要使用此方法，你打开文件，读取一行，并将其放入变量中。然后只要（while）变量不为空，就遍历文件。因为文件中的每一行都包含一些文本，直到读取完最后一行后变量才会为空。以下是这种循环方法的代码：

```python
with open("quotes.txt") as f:
    one_line = f.readline()
    while one_line:
        print(one_line, end="")
        one_line = f.readline()
```

对于较大的文件，这种方法是首选，因为你永远不会一次读取整个文件。唯一的潜在问题是忘记在循环中包含 .readline() 以推进到下一行。如果你忘记 readline()，你会陷入无限循环，一遍又一遍地打印第一行。如果你发现自己处于这种情况，请在代码运行的终端窗格中按 Ctrl+C 以停止循环。

你可以使用 .readline() 在 Python 中完成相同的格式，即在每个引语下方缩进名称并添加一个空行。在你的代码中，从 1 开始计数器。创建一个循环，一次从文本文件中读取一行。在该循环中，每次循环将计数器变量加 1。然后在偶数行上缩进并添加额外空格，如下所示：

```python
# Store a number to use as a loop counter.
counter = 1

# Open the file.
with open("quotes.txt") as f:
    # Read one line from the file.
    one_line = f.readline()

    # As long as there are lines to read...
    while one_line:
        # If the counter is an even number, print a couple spaces.
        if counter % 2 == 0:
            print(" " + one_line)
        # Otherwise print with no newline at the end.
        else:
            print(one_line, end="")
        # Increment the counter
        counter += 1
        # Read the next line.
        one_line = f.readline()
```

此循环的输出与第二个 readlines() 循环的输出相同，其中每个作者的名称都缩进，并且由于使用了没有 end='' 的 print() 而后面跟着一个额外的空行。

你可以使用生成式 AI 来编写打开和遍历文件的代码。例如，要求 Copilot 或 ChatGPT 编写 Python 代码以打开名为 whatever.txt 的文本文件并遍历其内容。包括针对文件未找到的异常处理程序。然后只需修改它生成的代码以满足你的需求。

## 追加与覆盖文件

每次使用文件时，了解 write 和 append 之间的区别都很重要。如果文件包含信息，你以写入模式打开它并写入内容，则新内容将覆盖（替换）文件中已有的任何内容。这无法撤销。因此，如果文件的内容很重要，你要确保不犯这个错误。要将内容添加到文件末尾，请以追加（a）模式打开文件，然后使用 .write() 向文件写入内容。

假设你想将名称 Peña Calderón 添加到本章前面使用的 names.txt 文件中。这个名称以及文件中已有的名称都使用超出英文字母表的特殊字符，因此你需要将编码设置为 UTF-8。另外，如果你想在单独的行上显示文件中的每个名称，请在要添加的名称末尾添加 \n（换行符）。你的代码应该如下所示：

```
# New name to add with \n to mark end of line.
new_name = "Peña Calderón\n"
# Open names.txt in append mode with encoding.
with open("names.txt", "a", encoding="utf-8") as f:
    f.write(new_name)
```

要验证它是否有效，请启动一个新的代码块，没有缩进，以便 names.txt 文件自动关闭。然后以读取（r）模式打开文件并打印其内容。图 1-6 显示了添加新名称的代码以及添加名称后显示 names.txt 文件的代码。

