

## 格式化字符串

使用数据时，创建列表、字典和对象时，您通常可能希望打印出结果。将字符串与数据合并很容易，尤其是使用 Python 3，因为早期版本的 Python 倾向于使事情变得复杂。

### 字符串格式化

自 Python 3 起，字符串格式化变得更加整洁，使用 .format 函数结合花括号。这是一种比早期版本更合理、更规范的方法。

### 步骤 1

Python 中的基本格式化是使用花括号将每个变量调用到字符串中：

```python
name="Conan"
print("The barbarian hero of the Hyborian Age is:
{}".format(name))
```

![](img/b81521b57a17d06e8550659ac0dc5b51_53_0.png)

### 步骤 3

当然，您也可以将整数加入其中：

```python
number=10000
print("{} of {} was a skilled mercenary,
and thief too. He once stole {} gold from a
merchant.".format(name, place, number))
```

![](img/b81521b57a17d06e8550659ac0dc5b51_53_1.png)

### 步骤 2

请记住使用两组括号关闭 print 函数，因为您将变量包裹在一组括号中，而将 print 函数包裹在另一组括号中。您可以在单个 print 函数中包含多个字符串格式化实例：

```python
name="Conan"
place="Cimmeria"
print("{} hailed from the North, in a cold land
known as {}".format(name, place))
```

![](img/b81521b57a17d06e8550659ac0dc5b51_53_2.png)

### 步骤 4

应用字符串格式化有多种不同的方法，有些很简单，如我们在此所示；其他方法可能要复杂得多。这完全取决于您希望从程序中获得什么。关于字符串格式化的常用参考位置是 Python Docs 网页，位于 www.docs.python.org/3.1/library/string.html。在这里，您将找到大量帮助。

![](img/b81521b57a17d06e8550659ac0dc5b51_53_3.png)

### 步骤 5

有趣的是，您可以使用字符串格式化函数引用列表。您需要在列表名称前放置一个星号：

```python
numbers=1, 3, 45, 567546, 3425346345
print("Some numbers: {}, {}, {}, {}, {}".format(*numbers))
```

![](img/b81521b57a17d06e8550659ac0dc5b51_54_0.png)

### 步骤 8

您也可以以同样的方式打印用户输入的内容：

```python
name=input("What's your name? ")
print("Hello {}.".format(name))
```

![](img/b81521b57a17d06e8550659ac0dc5b51_54_1.png)

### 步骤 6

在列表中使用索引时，使用字符串格式化调用列表也同样适用。您可以根据每个项目的位置（从 0 到存在的任意数量）对其进行索引：

```python
numbers=1, 4, 7, 9
print("More numbers: {3}, {0}, {2}, {1}.".format(*numbers))
```

![](img/b81521b57a17d06e8550659ac0dc5b51_54_2.png)

### 步骤 9

您可以扩展这个简单的代码示例，以显示用户输入姓名的第一个字母：

```python
name=input("What's your name? ")
print("Hello {}.".format(name))
lname=list(name)
print("The first letter of your name is a {0}".format(*lname))
```

![](img/b81521b57a17d06e8550659ac0dc5b51_54_3.png)

### 步骤 7

正如您可能猜到的，您可以在单个列表中混合字符串和整数，以便在 .format 函数中调用：

```python
characters=["Conan", "Belit", "Valeria", 19, 27, 20]
print ("{0} is {3} years old. Whereas {1} is {4} years old.".format(*characters))
```

![](img/b81521b57a17d06e8550659ac0dc5b51_54_4.png)

### 步骤 10

您还可以调用一对列表，并在同一个 print 函数中单独引用它们。回顾步骤 7 中的代码，您可以按如下方式修改：

```python
names=["Conan", "Belit", "Valeria"]
ages=[25, 21, 22]
Creating two lists. Now you can call each list, and individual items:
print("{0[0]} is {1[0]} years old. Whereas {0[1]} is {1[1]} years old.".format(names, ages))
```

![](img/b81521b57a17d06e8550659ac0dc5b51_54_5.png)

## 日期和时间

使用数据时，访问时间通常很方便。例如，您可能希望为条目添加时间戳，或查看用户何时登录系统以及登录时长。幸运的是，得益于 Time 模块，获取日期和时间很容易。

### 时间大师

time 模块包含帮助您检索当前系统时间、从字符串读取日期、格式化时间和日期等功能的函数。

### 步骤 1

首先，您需要导入 time 模块。它是 Python 3 内置的模块，因此您不需要进入命令提示符并 pip 安装它。导入后，您可以使用简单的命令调用当前时间和日期：

```python
import time
time.asctime()
```

![](img/b81521b57a17d06e8550659ac0dc5b51_55_0.png)

### 步骤 3

您可以通过输入以下内容来查看时间呈现的结构：

```python
time.localtime()
```

输出显示如下：'time.struct_time(tm_year=2017, tm_mon=9, tm_mday=7, tm_hour=9, tm_min=6, tm_sec=13, tm_wday=3, tm_yday=250, tm_isdst=0)'；显然这取决于您的当前时间，而不是上面显示的时间。

![](img/b81521b57a17d06e8550659ac0dc5b51_55_1.png)

### 步骤 2

time 函数被分成九个元组，这些元组像其他元组一样被分成索引项，如下屏幕截图所示。

| 索引 | 字段 | 值 |
|---|---|---|
| 0 | 四位年份 | 2016 |
| 1 | 月份 | 1 到 12 |
| 2 | 日期 | 1 到 31 |
| 3 | 小时 | 0 到 23 |
| 4 | 分钟 | 0 到 59 |
| 5 | 秒 | 0 到 61（60 或 61 为闰秒） |
| 6 | 星期 | 0 到 6（0 为星期一） |
| 7 | 一年中的天数 | 1 到 366（儒略日） |
| 8 | 日光节约时间 | -1, 0, 1，-1 表示库确定 DST |

### 步骤 4

time 模块内置了众多函数。其中最常见的一个是 .strftime()。使用它，您可以将时间元组转换为字符串，从而呈现各种参数。例如，要显示当前星期几，可以使用：

```python
time.strftime("%A")
```

![](img/b81521b57a17d06e8550659ac0dc5b51_55_2.png)

### 步骤 5

这自然意味着您可以将各种函数融入到自己的代码中，例如：

```python
time.strftime("%a")
time.strftime("%b")
time.strftime("%b")
time.strftime("%H")
time.strftime("%H%M")
```

![](img/b81521b57a17d06e8550659ac0dc5b51_56_0.png)

### 步骤 8

您在上一节末尾看到，在计算用户想要的任意小数位数的圆周率 Pi 的代码中，您可以在 Python 中计时某个特定事件。取上面的代码并稍作修改，加入：

```python
start_time=time.time()
```

然后还有：

```python
endtime=time.time()-start_time
```

![](img/b81521b57a17d06e8550659ac0dc5b51_56_1.png)

### 步骤 6

请注意最后两个条目，即 %H 和 %H%M，如您所见，这些分别是小时和分钟，如最后一个条目所示，以 %H%M 输入在 Shell 中不能正确显示时间。您可以轻松使用以下内容纠正此问题：

```python
time.strftime("%H:%M")
```

![](img/b81521b57a17d06e8550659ac0dc5b51_56_2.png)

### 步骤 9

输出将类似于下面的屏幕截图。计时器函数需要位于输入语句的两侧，因为那是创建变量名的时候，具体取决于用户登录所花的时间。然后，时间长度将作为 endtime 变量显示在代码的最后一行。

![](img/b81521b57a17d06e8550659ac0dc5b51_56_3.png)

### 步骤 7

这意味着您将能够显示当前时间或某事发生的时间，例如用户输入姓名时的时间。尝试在编辑器中运行此代码：

```python
import time
name=input("Enter login name: ")
print("Welcome", name, "\n")
print("User:", name, "logged in at", time.strftime("%H:%M"))
```

尝试进一步扩展它，以包括日期、月份、年份等等。

![](img/b81521b57a17d06e8550659ac0dc5b51_56_4.png)

### 步骤 10

使用 time 模块可以做很多事情；其中一些也相当复杂，例如显示自 1970 年 1 月 1 日以来的秒数。如果您想深入了解 time 模块，则在 Shell 中输入：help(time) 以显示 time 模块的当前 Python 版本帮助文件。

![](img/b81521b57a17d06e8550659ac0dc5b51_56_5.png)

