

# Process the individual pixels.
for row in range(height):    # For each scan line
    for col in range(width):   # For each pixel in the line
        processPixel(imgFile)

# Skip the padding at the end.
imgFile.seek(padding, SEEK_CUR)
imgFile.close()
```

# Processes an individual pixel.
# param imgFile the binary file containing the BMP image
def processPixel(imgFile) :
    # Read the image as individual bytes.
    theBytes = imgFile.read(3)
    blue = theBytes[0]
    green = theBytes[1]
    red = theBytes[2]
```

# Process the pixel.
newBlue = 255 - blue
newGreen = 255 - green
newRed = 255 - red
```

# Write the pixel.
imgFile.seek(-3, SEEK_CUR)    # Go back 3 bytes to the start of the pixel.
imgFile.write(bytes([newBlue, newGreen, newRed]))
```

# Gets an integer from a binary file.
# param imgFile the file
# param offset the offset at which to read the integer
# Return the integer starting at the given offset
def readInt(imgFile, offset) :
    # Move the file pointer to the given byte within the file.
    imgFile.seek(offset)

    # Read the 4 individual bytes and build an integer.
    theBytes = imgFile.read(4)
    result = 0
    base = 1
    for i in range(4) :
        result = result + theBytes[i] * base
        base = base * 256

    return result
```

# Start the program.
main()
```

![](img/750b92790cdabe8df976962ba8bc905d_399_0.png)

- 17. 用大白话说，以下代码段的作用是什么？
```python
binfile.seek(0)
binfile.write(bytes([0]))
```

- 18. 你将如何修改imageproc.py程序，以翻转每个像素的绿色和蓝色值，从而产生迷幻效果？

- 19. 如果在同一图像文件上运行两次imageproc.py程序，会发生什么？

- 20. 我们能否仅使用顺序访问来实现图像处理程序？如果不能，原因是什么？

- 21. 假设一个BMP文件以BMP格式存储一个100×100像素的图像，图像数据从偏移量64开始。总文件大小是多少？

**立即练习** 现在你可以尝试本章末尾的练习：R7.9、R7.10、P7.24。

## 7.5 异常处理

处理程序错误有两个方面：*检测*和*处理*。例如，open函数可以检测到尝试从不存在的文件读取的行为。但是，它无法处理该错误。处理错误的一种令人满意的方式可能是终止程序，或者要求用户提供另一个文件名。open函数无法在这两种替代方案之间进行选择。它需要将错误报告给程序的另一部分。

在Python中，*异常处理*提供了一种灵活的机制，用于将控制权从错误检测点传递给可以处理该错误的处理程序。在以下各节中，我们将详细介绍这种机制。

### 7.5.1 引发异常

要发出异常情况信号，请使用raise语句引发异常对象。

当你检测到错误条件时，你的工作非常简单。你只需*引发*一个适当的异常，然后就完成了。例如，假设有人试图从银行账户中提取过多资金。

```python
if amount > balance :
    # Now what?
```

首先查找合适的异常。Python库提供了许多标准异常，用于发出各种异常情况的信号。图5显示了最有用的异常。（异常按树形层次结构排列，更专门的异常位于树的底部。我们将在更多细节中在第10章讨论此类层次结构。）

四处寻找可能描述你情况的异常类型。ArithmeticError异常怎么样？余额为负数算算术错误吗？不，Python可以处理负数。要提取的金额是非法值吗？确实如此。它只是太大了。因此，让我们引发ValueError异常。

```python
if amount > balance :
    raise ValueError("Amount exceeds balance")
```

![](img/750b92790cdabe8df976962ba8bc905d_400_0.png)

*当你引发异常时，正常的控制流会被中断。这类似于在危险情况下切断电流的断路器。*

### 语法7.2 引发异常

```
Syntax raise exceptionObject

if amount > balance :
    raise ValueError("Amount exceeds balance")
balance = balance - amount
```

当你引发异常时，处理将在异常处理程序中继续。

当你引发异常时，执行不会继续执行下一条语句，而是转到异常处理程序。这是下一节的主题。

### 7.5.2 处理异常

将可能导致异常的语句放在try块中，将处理程序放在except子句中。

程序中的每个异常都应该在某个位置得到处理。如果异常没有处理程序，将打印错误消息，并且程序将终止。当然，这种未处理的异常会让程序用户感到困惑。

你使用try/except语句来处理异常。将该语句放置在程序中知道如何处理特定异常的位置。try块包含一个或多个可能导致你愿意处理的那种异常的语句。每个except子句包含异常类型的处理程序。

![](img/750b92790cdabe8df976962ba8bc905d_401_0.png)

图5 异常类层次结构的一部分

### 语法7.3 处理异常

```
Syntax
try :
    statement
    statement
    ...
except ExceptionType :
    statement
    statement
except ExceptionType as varName :
    statement
    statement
    ...

This function can raise an
IOError exception.

try :
    infile = open("input.txt", "r")
    line = infile.readline()
    process(line)
except IOError :
    print("Could not open input file.")
except Exception as exceptObj :
    print("Error:", str(exceptObj))

When an IOError is raised,
execution resumes here.

Additional except clauses
can appear here. Place
more specific exceptions
before more general ones.

This is the exception object
that was raised.
```

下面是一个示例：

```python
try :
    filename = input("Enter filename: ")
    infile = open(filename, "r")
    line = infile.readline()
    value = int(line)
    ...
except IOError :
    print("Error: file not found.")
except ValueError as exception :
    print("Error:", str(exception))
```

此try块中可能引发两个异常：

- 如果无法打开给定名称的文件，open函数可以引发IOError异常。
- 如果字符串包含无法作为整数字面量一部分的字符，int函数可以引发ValueError异常。

如果实际引发了这两个异常中的任何一个，则try块中其余的指令将被跳过。针对各种异常类型，会发生以下情况：

- 如果引发IOError异常，则执行IOError异常的except子句。
- 如果发生ValueError异常，则执行第二个except子句。
- 如果引发了任何其他异常，则不会被此try块中的任何except子句处理。它将保持引发状态，直到被另一个try块处理。

每个except子句包含一个处理程序。当except IOError子句的主体被执行时，try块中的某个函数因IOError异常而失败。在此处理程序中，我们只需打印一条错误消息，指示找不到文件。

现在再看一下第二个异常处理程序：

`except ValueError as exception :`

当此处理程序的主体被执行时，它会打印异常中包含的消息。当int函数无法将字符串转换为整数值时，它会引发ValueError异常。该函数将消息作为异常的一部分，其中包含它无法转换的字符串。例如，如果传递给int函数的字符串是"35x2"，则异常中包含的消息将是invalid literal for int() with base 10: '35x2'

要获取消息，我们必须能够访问异常对象本身。你可以使用as语法将异常对象存储在变量中：

`except ValueError as exception :`

当执行ValueError的处理程序时，exception被设置为异常对象。在我们的代码中，我们随后通过调用str(exception)获取消息字符串。你可以将此操作视为将异常对象转换为字符串。

当你引发异常时，可以提供自己的消息字符串。例如，当你调用

```python
raise ValueError("Amount exceeds balance")
```

时，异常的消息是作为构造函数参数提供的字符串。在这些示例except子句中，我们只是向用户说明问题的来源。通常，最好给用户另一个机会来提供正确的输入；有关解决方案，请参见第7.6节。

### 7.5.3 finally子句

> 一旦进入try块，finally子句中的语句就保证会被执行，无论是否引发异常。

偶尔，无论是否引发异常，你都需要采取一些措施。finally结构用于处理这种情况。下面是一个典型情况。

关闭输出文件很重要，以确保所有输出都写入文件。在以下代码段中，我们打开一个输出文件，调用一个或多个函数，然后关闭文件：

```python
outfile = open(filename, "w")
writeData(outfile)
outfile.close() # May never get here.
```

![](img/750b92790cdabe8df976962ba8bc905d_403_0.png)

无论旅途中发生了什么，所有外国来访者都必须经过护照检查。同样，finally子句中的代码始终会被执行，即使发生了异常。

