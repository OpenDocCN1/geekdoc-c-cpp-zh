

## 步骤 5

这自然意味着你可以将各种函数融入到自己的代码中，例如：

```python
time.strftime("%a")
time.strftime("%b")
time.strftime("%b")
time.strftime("%H")
time.strftime("%H%M")
```

![](img/e4c13757d4e90165bf028d9da386af01_56_0.png)

## 步骤 8

你在上一节末尾看到过，在计算用户想要的任意小数位数圆周率Pi的代码中，你可以在Python中计时某个特定事件。取上面的代码并稍作修改，加入：

```python
start_time=time.time()
```

然后是：

```python
endtime=time.time()-start_time
```

![](img/e4c13757d4e90165bf028d9da386af01_56_1.png)

## 步骤 6

注意最后两个条目，带有%H和%H%M，如你所见，这些分别是小时和分钟，正如最后一个条目所示，将它们作为%H%M输入不会在Shell中正确显示时间。你可以轻松通过以下方式纠正这一点：

```python
time.strftime("%H:%M")
```

![](img/e4c13757d4e90165bf028d9da386af01_56_2.png)

## 步骤 9

输出将类似于下面的截图。计时器函数需要位于输入语句的任一侧，因为变量名就是在那时创建的，具体取决于用户登录花了多长时间。然后时间长度将作为endtime变量显示在代码的最后一行。

![](img/e4c13757d4e90165bf028d9da386af01_56_3.png)

## 步骤 7

这意味着你将能够显示当前时间或某事发生的时间，例如用户输入他们的名字。在编辑器中尝试此代码：

```python
import time
name=input("Enter login name: ")
print("Welcome", name, "\\d")
print("User:", name, "logged in at", time.strftime("%H:%M"))
```

尝试进一步扩展它以包括日期、月份、年份等等。

![](img/e4c13757d4e90165bf028d9da386af01_56_4.png)

## 步骤 10

Time模块可以做很多事情；其中一些也相当复杂，例如显示自1970年1月1日以来的秒数。如果你想深入了解Time模块，那么在Shell中输入：help(time)以显示Time模块的当前Python版本帮助文件。

![](img/e4c13757d4e90165bf028d9da386af01_56_5.png)

## 打开文件

在Python中，你可以在程序中读取文本文件和二进制文件。你也可以写入文件，这是我们接下来要探讨的内容。读取和写入文件使你能够从程序中输出和存储数据。

### 打开、读取和写入

在Python中，你创建一个文件对象，类似于创建变量，只是使用open()函数传入文件。文件通常分类为文本或二进制。

### 步骤 1

首先在系统的文本编辑器中输入一些文本。文本编辑器最好，而不是文字处理器，因为文字处理器包含背景格式和其他元素。在我们的示例中，我们有罗伯特·E·霍华德的诗《西米里安》。你需要将文件保存为poem.txt。

![](img/e4c13757d4e90165bf028d9da386af01_57_0.png)

### 步骤 3

如果你现在在Shell中输入poem，你将得到关于你刚刚要求打开的文本文件的一些信息。你现在可以使用poem变量来读取文件的内容：

```python
poem.read()
```

请注意，文本中的\n条目表示新行，就像你之前使用的那样。

![](img/e4c13757d4e90165bf028d9da386af01_57_1.png)

### 步骤 2

你使用open()函数将文件作为对象传入变量。你可以随意命名文件对象，但你需要告诉Python你要打开的文本文件的名称和位置：

```python
poem=open("/home/pi/Documents/Poem.txt")
```

![](img/e4c13757d4e90165bf028d9da386af01_57_2.png)

### 步骤 4

如果你第二次输入poem.read()，你会注意到文本已从文件中删除。你需要再次输入：poem=open("/home/pi/Documents/Poem.txt")来重新创建文件。但是这次，输入：

```python
print(poem.read())
```

这次，\n条目被新行和可读文本所取代。

![](img/e4c13757d4e90165bf028d9da386af01_57_3.png)

### 步骤 5

就像列表、元组、字典等等一样，你能够索引文本的单个字符。例如：

```python
poem.read(5)
```

显示前五个字符，而再次输入：

```python
poem.read(5)
```

将显示接下来的五个字符。输入(1)将一次显示一个字符。

![](img/e4c13757d4e90165bf028d9da386af01_58_0.png)

### 步骤 8

进一步扩展这一点，你可以使用readlines()获取文本的所有行并将它们存储为多个列表。这些可以存储为一个变量：

```python
poem=open("/home/pi/Documents/Poem.txt")
lines=poem.readlines()
lines[0]
lines[1]
lines[2]
```

![](img/e4c13757d4e90165bf028d9da386af01_58_1.png)

### 步骤 6

同样，你可以使用readline()函数一次显示一行文本。例如：

```python
poem=open("/home/pi/Documents/Poem.txt")
poem.readline()
```

将显示文本的第一行，而使用：

```python
poem.readline()
```

将再次显示下一行文本。

![](img/e4c13757d4e90165bf028d9da386af01_58_2.png)

### 步骤 9

你还可以使用for语句将文本行读回给我们：

```python
for lines in lines:
    print(lines)
```

由于这是Python，还有其他方法可以产生相同的输出：

```python
poem=open("/home/pi/Documents/Poem.txt")
for lines in poem:
    print(lines)
```

![](img/e4c13757d4e90165bf028d9da386af01_58_3.png)

### 步骤 7

你可能已经猜到，你可以将readline()函数传入变量，从而允许你在需要时再次调用它：

```python
poem=open("/home/pi/Documents/Poem.txt")
line=poem.readline()
line
```

![](img/e4c13757d4e90165bf028d9da386af01_58_4.png)

### 步骤 10

让我们想象一下，你想要一次打印一个字符，就像旧式点阵打印机一样。你可以使用Time模块结合你在这里学到的内容。尝试此代码：

```python
import time
poem=open("/home/pi/Documents/Poem.txt")
lines=poem.read()
for lines in lines:
    print(lines, end="")
    time.sleep(.15)
```

输出很有趣，并且可以轻松地融入到你自己的代码中。

![](img/e4c13757d4e90165bf028d9da386af01_58_5.png)

## 写入文件

在Python中读取外部文件的能力当然很方便，但写入文件更好。使用write()函数，你能够将程序的结果输出到文件中，然后可以将其read()回Python。

### 写入和关闭

write()函数比read()稍微复杂一些。除了文件名，你还必须包含一个访问模式，它决定相关文件是以读取模式还是写入模式打开。

### 步骤 1

首先打开IDLE并输入以下内容：

```python
t=open("/home/pi/Documents/text.txt","w")
```

将目标从/home/pi/Documents更改为你自己的系统。此代码将使用变量“t”以写入模式创建一个名为text.txt的文本文件。如果该位置没有该名称的文件，它将创建一个。如果已经存在，它将覆盖它，所以要小心。

![](img/e4c13757d4e90165bf028d9da386af01_59_0.png)

### 步骤 2

你现在可以使用write()函数向文本文件写入内容。这与read()的工作方式相反，是写入行而不是读取行。尝试此代码：

```python
t.write("You awake in a small, square room. A single table stands to one side, there is a locked door in front of you.")
```

请注意109。这是你输入的字符数。

![](img/e4c13757d4e90165bf028d9da386af01_59_1.png)

### 步骤 3

但是，实际的文本文件仍然是空白的（你可以通过打开它来检查）。这是因为你已经将文本行写入了文件对象，但尚未将其提交到文件本身。write()函数的一部分是你需要将更改提交到文件；你可以通过输入以下内容来完成：

```python
t.close()
```

![](img/e4c13757d4e90165bf028d9da386af01_59_2.png)

### 步骤 4

如果你现在用文本编辑器打开文本文件，你可以看到你创建的行已写入文件。这为我们提供了一些有趣的可能性的基础：也许是创建你自己的日志文件，甚至是冒险游戏的开端。

![](img/e4c13757d4e90165bf028d9da386af01_59_3.png)

