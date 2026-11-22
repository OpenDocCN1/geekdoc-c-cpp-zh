
这里，你从用户处接受一个名字，将其转换为小写，并将其与 "potter" 进行比较。如果名称不匹配，你使用 raise 关键字并调用 Exception 类，向其传递一条自定义消息。
现在，运行文件并在提示时输入 "Houdini"。你应该在控制台中看到以下一般输出（为简洁起见已截断）：

```
Enter Harry's last name: Houdini
Traceback (most recent call last):
  ...
--snip--
File "C:/Users/hanna/file_play/junk.py", line 1, in <module>
    raise Exception("I was looking for Potter!")
Exception: I was looking for Potter!
```

要强制 Python 引发其内置异常之一，请使用内置异常类的名称（参见表 7-4）替换你之前使用的 Exception 类。在此示例中，我们引发 Python 的内置 TypeError 异常：

```
number = 'Steve'
if isinstance(number, int):
    pass
else:
    raise TypeError("Only integers are accepted.")
```

你可以在 https://docs.python.org/3/tutorial/errors.html 上阅读更多关于 raise 的内容。

### 忽略错误

如果你在循环时想要忽略错误怎么办？例如，假设你已使用 Python 的 None 关键字在数据集（data）中定义缺失或空示例值：

```
In [82]: data = [24, 42, 5, 26, None, 101]
```

你不想从数据集中删除这个占位符，因为它包含有价值的信息。它能让你知道数据集不完整，以及缺失数据的位置。但是，如果你尝试遍历数据并对其进行某些操作（例如将每个值除以 2），None 值将引发 TypeError 并导致程序崩溃：

```
In [83]: for sample in data:
   ...:     print(f"{sample / 2}")
   ...: 
12.0
21.0
2.5
13.0
Traceback (most recent call last):
  File "C:\Users\hanna\AppData\Local\Temp\ipykernel_5140/163932511.py", line 2, in <module>
print(f'{sample / 2}')
TypeError: unsupported operand type(s) for /: 'NoneType' and 'int'
```

我们可以组合多个流程控制元素来处理此缺失数据。在此，我们在 for 循环中使用带有 except 子句的 try 语句：

```
In [84]: for sample in data:
    ...:     try:
    ...:         x = sample / 2
    ...:         print(x)
    ...:     except TypeError:
    ...:         print("missing data")
12.0
21.0
2.5
13.0
missing data
50.5
```

现在，循环运行完成并标记出缺失数据的位置。
但是，如果你想完全跳过缺失数据怎么办？例如，你希望将输出传递给某个其他数学运算，而“缺失数据”值会干扰该运算？在这种情况下，请使用 continue 语句，如下所示：

```
In [85]: for sample in data:
    ...:     try:
    ...:         x = sample / 2
    ...:         print(x)
    ...:     except TypeError:
    ...:         continue
12.0
21.0
2.5
13.0
50.5
```

循环现在将缺失值视为不存在，因为它在遇到该值时会继续循环。请记住，continue 会立即将控制权返回到循环的开头。

## 使用日志跟踪执行

要控制程序的流程，你需要知道它在关键位置返回的内容。跟踪这一点的一种方法是使用 print() 函数。这允许你打印输出、变量的数据类型或关于重要步骤的其他有用信息。

print() 函数对小型程序效果很好，但如果你仅用它来质量控制代码，可能会付出代价。为了清理代码和输出，你可能需要稍后返回，删除所有包含 print() 的行，或者将它们注释掉（在行首放置 #），以便它们不运行。

对于大型程序，更好的选择是使用 logging 模块。该模块是随 Python 附带的标准库的一部分，它可以提供关于程序在你选择的任何位置正在执行的操作的自定义报告。五个日志级别允许你按重要性对消息进行分类。这些级别列于表 10-3 中。

### 表 10-3: Python 的日志级别

| 级别 | 函数 | 描述 |
| :--- | :--- | :--- |
| DEBUG | logging.debug() | 用于诊断问题的详细信息 |
| INFO | logging.info() | 确认事物按预期工作 |
| WARNING | logging.warning() | 工作代码中的意外事件或潜在的未来问题 |
| ERROR | logging.error() | 一个错误阻止了代码按预期运行 |
| CRITICAL | logging.critical() | 可能导致程序停止的严重错误 |

需要记录消息的大型程序在控制台中难以编写，因此请在 Spyder 的文本编辑器中输入以下示例，并将其保存为类似 logging.py 的名称。此代码使用 logging 来检查元音计数程序是否正常工作：

```
import logging
logging.basicConfig(level=logging.DEBUG,
                    format='%(asctime)s %(levelname)s - %(message)s')
word = 'scarecrow'
VOWELS = 'aeiouy'
num_vowels = 0
for letter in word:
    if letter in VOWELS:
        num_vowels += 1
        logging.debug("Letter & vowel count = %s-%s", letter, num_vowels)
```

保存文件并按 F5（或单击运行按钮）以执行代码。你应该看到以下一般输出：

```
In [86]: runfile('C:/Users/hanna/spyder-py3/temp.py', wdir='C:/Users/hanna/spyder-py3')
202x-09-27 14:37:30,578 DEBUG - letter & vowel count = s-0
202x-09-27 14:37:30,580 DEBUG - letter & vowel count = c-0
202x-09-27 14:37:30,581 DEBUG - letter & vowel count = a-1
202x-09-27 14:37:30,581 DEBUG - letter & vowel count = r-1
202x-09-27 14:37:30,581 DEBUG - letter & vowel count = e-2
202x-09-27 14:37:30,582 DEBUG - letter & vowel count = r-2
202x-09-27 14:37:30,582 DEBUG - letter & vowel count = c-2
202x-09-27 14:37:30,582 DEBUG - letter & vowel count = o-3
202x-09-27 14:37:30,583 DEBUG - letter & vowel count = w-3
```

让我们看看你做了什么。导入模块后，你使用 basicConfig() 方法来设置和格式化你想要查看的调试信息。DEBUG 级别是最低级别的信息，用于诊断详细信息。在此处添加时间戳 (%(asctime)s) 并非必要，但在调试长时间运行的程序时可能会变得重要。

设置好要计数的单词、元音常量和计数变量后，你开始遍历单词中的字母的 for 循环，并将每个字母与 VOWELS 的内容进行比较。如果字母匹配，你将 num_vowels 计数器加 1。

对评估的每个字母，你使用 logging.debug() 输入要与当前计数一起显示的自定义文本消息。日志输出在控制台中显示。你可以看到时间戳、日志级别和累积元音计数，以及哪些字母更改了计数。在此示例中，只有元音会更改计数，因此程序似乎按预期工作。

你可以将记录的消息重定向到永久文本文件，而不是在屏幕上显示它们。只需在 logging.basicConfig() 函数中使用 filename 关键字，如下所示：

```
logging.basicConfig(filename='vowel_counter_log.txt',
                    level=logging.DEBUG,
                    format='%(asctime)s %(levelname)s - %(message)s')
```

按原样编写，此代码将日志文件保存到与 Python 文件相同的文件夹中。要将其保存到其他位置，你需要指定路径。

print() 函数和 logging 都会减慢程序速度。但是，禁用日志消息更容易。使用 logging.disable() 函数，你可以用一行代码关闭某个级别的所有消息，如下所示：

```
import logging
logging.disable(logging.CRITICAL)
```

将 logging.disable() 放在程序顶部附近，就在 import 语句下方，可以让你轻松找到它，并通过用井号注释掉来开关消息，如下所示：

```
import logging
#logging.disable(logging.CRITICAL)
```

logging.disable() 方法将抑制指定级别及更低级别的所有消息。因为 CRITICAL 是最高级别，你可以使用它来禁用每个级别的消息。这比查找和编辑（或注释掉）多个 print() 调用要容易得多。

有关 logging 模块的更多详细信息，请查看 https://docs.python.org/3/library/logging.html 上的文档。有关基本教程，请访问 https://docs.python.org/3/howto/logging.html。
