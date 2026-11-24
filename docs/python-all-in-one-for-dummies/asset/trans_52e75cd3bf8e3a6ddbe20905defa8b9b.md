
你希望代码执行正常进行。你可以向代码中添加一个 `else:` 块，以处理没有错误可捕获的情况。

```
try:
    The thing that might cause an exception
catch a common exception:
    Explain the problem
catch Exception as e:
    Show the generic error message
else:
    Continue on here only if no exceptions raised
```

如果将此代码转换为普通英语，流程逻辑如下：

- 尝试打开文件。
- 如果文件不存在，告知用户并停止。
- 如果有其他错误，显示通用错误消息并停止。
- 否则，继续执行其余代码。

通过将 `try:` 限制为最可能引发异常的那一件事，我们可以在代码尝试继续执行之前将其彻底停止。但如果没有引发异常，代码将在 `else:` 下方正常继续执行，此时之前的异常处理程序不再重要。以下是带有注释的全部代码，解释了正在发生的事情：

```
try:
    # Open the file named people.csv
    the_file = open("people.csv")
    # Watch for common errors and stop program if it happens.
except FileNotFoundError:
    print("Sorry, I don't see a file named people.csv here")
    # Catch any unexpected error.
except Exception as err:
    print(err)
# Otherwise, if nothing bad has happened by now, just keep going.
else:
    # File must be open by now if we got here.
    print("\n")  # Print a blank line.
    # Print each line from the file.
    for one_line in the_file:
        print(one_line)
    the_file.close()
    print("Success!")
```

> > 与 Python 一贯的情况一样，缩进非常重要。请确保按照本章所示缩进你自己的代码。否则，你的代码将无法正常工作。

图 7-6 还显示了所有代码以及在 VS Code 中运行该代码的结果。

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_268_0.png)

图 7-6 带有 try 异常处理程序的代码，以及在没有异常时的 else: 块。

## 使用 try ... except ... else ... finally

如果你查看 Python 异常处理的完整语法，你会在末尾看到另一个选项，如下所示：

```
try:
    try to do this
except ErrorType as e:
    if ErrorType happens, execute this
except:
    if something else bad happens, execute this
else:
    if no exceptions, continue on normally here
finally:
    do this code no matter what happened above
```

无论发生什么，finally 代码都会在 try 块结束时执行。例如，如果你在函数内部，并且 except 块使用 return 退出函数，finally 代码仍然会执行。如果没有这种功能，finally 块就相当于将其代码放在 try 块之后和外部。

为了说明这一点，即将出现的代码将名为 file_is_open 的变量设置为 False。然后它尝试打开文件。如果无法打开文件，第一个 except 块会捕获错误，因此程序不会崩溃。file_is_open 变量保持设置为 False。

如果可以打开文件，else: 块会执行，将 file_is_open 变量设置为 True，然后在屏幕上显示文件内容。

最后（在 finally: 块中），代码检查 file_is_open 是否为 True，如果是 True，则关闭文件。因此，无论情况如何，程序都将在不崩溃的情况下运行，并且还会确保在继续执行下一段代码之前关闭文件。

```
# A variable that starts out False.
file_is_open = False

try:
    # Open the file named people.csv
    the_file = open("people.csv")

# Watch for common error and stop program if it happens.
except FileNotFoundError:
    print("Sorry, I don't see a file named people.csv here")

# Otherwise, if nothing bad has happened by now, just keep going.
else:
    # file must be open by now. Set the open status to True.
    file_is_open = True
    # Show the file contents.
    for one_line in the_file:
        print(one_line)
finally:
    # This executes no matter what. So if the file is open, it's closed.
    if file_is_open:
        the_file.close()
    print("File is closed now")
```

如果你忘记了 Python try ... catch 块的语法，只需让 Copilot、Claude.ai 或其他生成式 AI 为 try、except、else、finally 块编写 Python 代码。这将为你提供一个示例中的基本语法。

这些示例说明，你可以控制程序中易受用户错误或其他外部异常影响的小部分究竟会发生什么，同时允许其他代码正常运行。

## 引发你自己的异常

Python 有大量内置异常用于识别和确定错误，在编写和测试代码时你会看到这一点，尤其是在刚开始学习时。但是，你并不局限于内置异常。如果你的应用存在内置异常未涵盖的漏洞，你可以发明自己的异常。

有关 Python 可以捕获的所有不同异常的详细列表，请查看 Python.org 文档中的 https://docs.python.org/3/library/exceptions.html。

引发你自己的错误的一般语法是

```
raise error
```

将 error 替换为你想要引发的已知错误的名称（例如 FileNotFoundError）。或者，如果该错误未被任何内置错误涵盖，你可以直接使用 raise Exception，这将执行代码中 except Exception: 下的所有内容。

作为一个实际示例，假设你希望满足两个条件才能让程序成功运行：

- people.csv 文件必须存在，以便你可以打开它。
- people.csv 文件必须包含多于一行的数据。第一行包含列名，而非数据，因此如果文件只有列标题，你将视其为空。

以下是处理该情况中异常处理部分的一个示例：

```
# A variable that starts out False.
file_is_open = False

try:
    # Open the file named people.csv
    the_file = open('people.csv')
    # Count the number of lines in file.
    line_count = len(the_file.readlines())
    # If there are fewer than 2 lines, raise exception.
    if line_count < 2:
        raise Exception

# Handles missing file error.
except FileNotFoundError:
    print("\nThere is no people.csv file here")

# Handles all other exceptions
except Exception as e:
    print("\nAn unexpected error occurred.")

# Otherwise, if nothing bad has happened by now, just keep going.
else:
    # File must be open by now. Set the open status to True.
    file_is_open = True
    # Reset the file pointer to the beginning of the file.
    the_file.seek(0)
    for one_line in the_file:
        print(one_line)

finally:
    # This executes no matter what. So the file is closed if it was open.
    if file_is_open:
        the_file.close()
    print("File is closed now")
```

我们将逐步讲解这段代码。第一行尝试打开 people.csv 文件：

```
try:
    # Open the file named people.csv.
    the_file = open('people.csv')
```

如果 people.csv 文件不存在，执行将跳转到以下异常处理程序，该程序会告知用户文件不存在：

```
except FileNotFoundError:
    print("\nThere is no people.csv file here")
```

假设文件已找到且未抛出错误，文件现在已打开，下一行代码会统计文件中有多少行：

```
line_count = len(the_file.readlines())
```

如果文件为空，行数将为 0。如果文件仅包含列标题，如下所示：

```
Username,FirstName,LastName,DateJoined
```

长度将为 1。你希望其余代码仅在文件长度为 2 或更多时运行。因此，如果行数少于 2，代码将引发异常。对于此情况没有内置的预定义异常。但是，你可以让应用使用 raise Exception（大写 E）引发一般异常：

```
if line_count < 2:
    raise Exception
```

一般异常的处理程序如下所示：

```
# Handles all other exceptions
except Exception as e:
    print("\n\nAn unexpected error occurred.")
```

如果没有发生错误，文件将被打开，其内容显示。如果文件已打开，则将其关闭，如之前的代码示例所示。

Python 中的所有异常都是对象，或者是继承自 Python 基类 Exception 的类的实例。要创建自己的异常，你将 Exception 类用作基类（类似于 Member 类曾作为不同类型用户的基类）。然后你将错误定义为该基类的子类。

在你的代码中，使用以下代码定义自定义异常类：

```
class CustomException(Exception):
    def __init__(self, message="A custom exception occurred"):
        self.message = message
        super().__init__(self.message)
```

CustomException 类继承自 Exception 类，这意味着它可以看起来和行为像任何预定义异常，但使用你自己的措辞。
