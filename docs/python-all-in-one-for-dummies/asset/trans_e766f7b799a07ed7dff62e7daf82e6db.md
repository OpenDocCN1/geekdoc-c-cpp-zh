

```
try:
    The things you want the code to do
except Exception:
    What to do if it can't do what you want it to do
```

以下是如何重写 showfilecontents.py 代码以处理丢失（或拼写错误）的文件错误：

```
try:
    # Open file and show its name.
    the_file = open('people.csv')
    print(the_file.name)
except Exception:
    print("Sorry, I don't see a file named people.csv here")
```

由于应用程序要打开的文件可能丢失，你以 try: 开头，然后在其下尝试打开文件。如果文件打开，print() 语句将运行并显示文件名。但如果尝试打开文件引发异常，程序不会崩溃并显示通用错误消息。相反，它会显示普通计算机用户可以理解的消息，如图 7-4 所示。

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_262_0.png)

## 关于异常的具体说明

我们之前的代码示例优雅地处理了文件未找到错误。但较大的应用程序可能有许多潜在出错的地方，你希望以不同方式处理每个错误。为此，你可以定义多个错误处理程序，如下一节所述。

假设你手动修复文件名，使其如最初预期的那样为 people.csv。如前所示，当你运行代码且没有错误时，输出仅为文件名。在打印文件名的那一行下方，我们添加了另一行代码：

```python
try:
    # Open file and show its name.
    the_file = open('people.csv')
    print(the_file.name)
    print(the_file.wookems())
except Exception:
    print("Sorry, I don't see a file named people.csv here")
```

运行此代码时，文件名不是问题，因此输出显示 people.csv，如你所料。然而，下一行代码 print(the_file.wookems()) 抛出错误，因为我们没有定义名为 wookems() 的方法。不幸的是，错误消息仍然与之前相同，尽管错误原因是 Python 中不存在名为 .wookems() 的方法：

```
people.csv
Sorry, I don't see a file named people.csv here
```

那么，为什么错误消息说找不到名为 people.csv 的文件，而我们知道文件已找到且下一行代码才是导致错误的原因呢？问题出在 except Exception: 行上，它表示“如果在该 try 块中引发任何异常，则执行 except 行下方的代码。”

要解决此问题，你需要将 Exception: 替换为你希望 Python 捕获的特定异常。但你如何知道该特定异常是什么？很简单。未进行异常处理时引发的异常是：

```
FileNotFoundError: [Errno 2] No such file or directory: 'people.csv'
```

第一个词是异常的名称，你可以用它来替代通用的 Exception 名称，如下所示：

```python
try:
    # Open file and show its name.
    the_file = open('people.csv')
    print(the_file.name)
    print(the_file.wookems())
except FileNotFoundError:
    print("Sorry, I don't see a file named people.csv here")
```

诚然，隔离文件未找到错误对错误的方法名没有任何帮助。然而，错误的方法名不是异常；它是需要在代码中通过将 .wookems() 替换为你想要使用的方法名来纠正的编程错误。至少你看到的错误消息不是具有误导性的 "Sorry, I don't see a file named people.csv here" 错误。代码正常工作，因此在被指示时会显示文件名。然后当它到达包含错误 .wookems() 方法的那一行时，它会抛出错误——但不是与文件未找到相关的错误。它会显示此错误的正确错误消息，即 object has no attribute 'wookems'，如图 7-5 所示。

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_264_0.png)

图 7-5：显示了正确的错误消息。

同样，如果你考虑处理 .wookems 错误，那不是你会为其编写异常处理程序的异常。当程序依赖的外部某物不可用时，会发生异常。编程错误，例如不存在的方法名，是程序内部的错误，必须由编写代码的程序员在那里进行纠正。

GitHub Copilot、ChatGPT、Claude.ai 和其他生成式 AI 产品可以为你编写 Python 异常处理程序。只需要求 AI 为文件未找到编写 Python 异常处理程序。但将 "file not found" 替换为你试图处理的任何异常。

## 防止应用程序崩溃

你可以在 `try` 块中堆叠 `except:` 语句来处理不同的错误。只需注意，当异常发生时，它会从顶部开始逐个检查。如果找到与异常匹配的处理程序，它会引发该处理程序。如果发生了你未处理的某些异常，你会得到标准 Python 错误消息。但也有绕过的方法。

如果你想避免 Python 错误消息，可以在代码中以 `except Exception:` 开头最后一个异常处理程序。该行表示“如果发生的错误之前没有被某个异常处理，则改用该异常处理程序。”换句话说，兜底异常处理程序处理代码中未被处理的任何异常。例如，这里我们有两个处理程序，一个用于文件未找到错误，另一个用于其他所有情况：

```
try:
    # Open file and see its name.
    the_file = open("people.csv")
    # Print a couple blank lines then the first line from the file.
    print("\n\n", the_file.readline())
    # Close the file.
    the_file.close()
except FileNotFoundError:
    print("Sorry, I don't see a file named people.csv here")
except Exception:
    print("Sorry, something else went wrong")
```

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_265_0.png)

运行此代码会产生以下输出：

```
Username,FirstName,LastName,Role,DateJoined

Sorry, something else went wrong
```

第一行显示 `people.csv` 文件中的第一行文本。第二行是来自第二个 `except:` 语句的输出，内容为 `Sorry, something else went wrong`。此消息含糊不清，无法帮助你找到问题。

编写自己的异常处理程序时，请务必确保特定错误（如 `FileNotFoundError`）的代码位于通用错误（如 `Exception`）处理程序之前。否则，通用异常会被捕获并在到达特定错误的错误处理程序之前停止程序执行。

与其为未知异常只打印一条通用消息，不如将错误消息捕获到变量中，然后显示该变量的内容以查看消息。像往常一样，你可以随意命名变量，尽管许多人使用 e 或 err 作为 error 的缩写。

例如，考虑前面代码的以下重写。通用处理程序 `except Exception` 现在末尾带有 `as e`，这意味着“无论在此处捕获什么异常，都将错误消息放入名为 e 的变量中。”然后下一行使用 `print(e)` 显示 `e` 变量的内容：

```python
try:
    # Open file and show its name.
    the_file = open('people.csv')
    # Print a couple blank lines then the first line from the file.
    print('\n\n')
    print(the_file.readline())
    the_file.wookems()

except FileNotFoundError:
    print("Sorry, I don't see a file named people.csv here")
except Exception as e:
    print(e)
```

运行此代码会显示以下内容：

```
Username,FirstName,LastName,Role,DateJoined
'io.TextIOWrapper' object has no attribute 'wookems'
```

第一行只是 people.csv 文件中的第一行文本。代码中没有错误，该文件也存在，所以一切顺利。第二行是

```
'io.TextIOWrapper' object has no attribute 'wookems'
```

这不是通俗易懂的英语，但总比“Something else went wrong”好。至少“object has no attribute ‘wookems’”这一部分让你知道问题与单词 wookems 有关。你优雅地处理了错误，应用程序没有崩溃。而且你至少获得了一些关于错误的信息，这些信息对你应该有帮助，尽管对于不了解应用程序内部工作原理的用户来说可能没有帮助。

## 添加 else 分支

在前面的示例中，我们使用一个错误处理程序来处理文件未找到错误，并使用第二个处理程序来处理其他所有情况。但在现实生活中，你可能需要处理更多种类的错误。因此，可能会有针对各种错误的 `except` 块。但是，如果你试图捕获的任何错误都没有发生呢？在这种情况下，

