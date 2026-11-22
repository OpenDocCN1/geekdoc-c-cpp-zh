

```
FUNCTIONS
quad(a, b, c)
sphere_vol(r)
FILE
C:\Users\hanna\spyder_proj_w_env\code\my_math.py
```

这个文档字符串为用户提供了 `my_math` 模块的良好概览。不用担心函数描述有些简略。如你在后面的章节中将看到，函数有自己的文档字符串，你可以在其中详细说明函数的用途、参数、输出等等。

## 记录类

类的文档字符串应遵循与模块级文档字符串相同的模式。它应总结类的行为并列出公共方法和实例变量。任何子类、构造函数和方法都应有自己的文档字符串。你应在记录类的所有文档字符串之后插入一个空行。

以下是 Starship 类的文档字符串示例：

```
class Starship:
"""
A class to represent a starship.
---
Attributes
---
name : str
    name of the ship
torpedoes : int
    number of photon torpedoes
phasers : int
    number of phaser banks
crew : int
    number of crew members
Methods
---
info():
    Print the ship's attributes.

fire_all():
    Return the sum of the weapon attributes as an integer.
"""
```

这个文档字符串很简单，但这没关系，因为文档字符串的主要用途之一是在使用类时提供动态提示（参见图 13-4）。因此，你希望尽可能简洁地呈现信息。

在这种情况下，我们以一行摘要开头，然后列出属性。此列表包括属性名称、其数据类型和简要描述。接下来，我们列出类方法及其各自的一行摘要。

## 记录函数和方法

函数或方法的文档字符串应总结其行为，并记录其参数、返回值、副作用以及引发的任何异常或调用时限制（如适用）。你应指明可选参数和关键字参数。

一般来说，如果你的函数或方法不接受参数且返回单个值，一行摘要应提供足够的文档。此摘要应使用祈使语气；换句话说，使用“Return”而不是“Returns”。

```
def warning():
    """Print structural integrity warning message."""
    print("She canna take it Cap'n! She's gonna blow!")
```

以下是一个更长的文档字符串，用于接受两个单词的函数，如果单词是变位词（由相同字母以不同顺序组成），则返回 True，否则返回 False。它提供了关于函数参数和返回值的信息：

```
def is_anagram(word1, word2):
    """Check if two strings are anagrams and return a Boolean.

    Arguments:
    word1: a string
    word2: a string

    Returns:
    Boolean
    """
    return sorted(word1.lower()) == sorted(word2.lower())

print(is_anagram('forest', 'softer'))
```

以下是此代码的输出。因为“softer”是“forest”的变位词，比较返回 True：

```
In [6]: runfile('C:/Users/hanna/oop/junk.py', wdir='C:/Users/hanna/oop')
True
```

如果函数的参数有默认值，你应该提及它们。以下是使用 tax_rate 参数的示例：

```
def calc_taxes(taxable_income, tax_rate=0.24):
    """
Calculate Federal taxes based on taxable income and rate.

Args:
    taxable_income: int      Income after qualified deductions.
    tax_rate: float          Federal tax rate as decimal value.
                             Defaults to 24% tax bracket.

Returns: int
    Federal taxes owed.
"""
```

## 使用 doctest 保持文档字符串更新

更新程序时很容易忘记编辑相关的文档字符串。借助 doctest 内置模块，你可以在文档字符串中嵌入用法示例，以检查代码与其文档之间是否存在偏差。

doctest 模块会搜索看起来像交互式 Python 会话的文本片段，然后执行这些会话以验证它们是否完全按所示工作。让我们看一个简单的函数，它接收星舰的曲线因子值并将其调整到可接受的操作范围内。粗体高亮的代码表示嵌入的测试用例：

```
def warp(factor):
    """Return input warp factor adjusted to allowable values.

    Args:
        factor: int      warp factor

    Returns: int
        warp factor adjusted to operating limits

    Raise: ValueError
        value value must be float or integer

>>> warp(5)
5
>>> warp(3.5)
3
>>> warp(12)
10
>>> warp(-4)
0
>>> warp(0)
0
>>> warp('ten')
Traceback (most recent call last):
  -
ValueError: factor must be a number
...
if isinstance(factor, (int, float)):
    speed = int(factor)
    if speed < 0:
        speed = 0
    elif speed > 10:
        speed = 10
    return speed
else:
    raise ValueError("factor must be a number")

if __name__ == "__main__":
    import doctest
    doctest.testmod()
```

测试用例检查可接受和不可接受的值。不可接受的值是那些无法通过比较语句的值，例如 12 和 -4。

你可以用多种方式运行 doctest。一种方法是在文本编辑器中按 F5 运行脚本。另一种方法是打开控制台，导入 doctest 模块和你的自定义模块（不带 .py 扩展名），并调用 testmod() 方法，如下所示：

```
In [7]: import doctest
In [8]: import set_warp

In [9]: doctest.testmod(set_warp)
Out[9]: TestResults(failed=0, attempted=6)
```

由于没有测试失败，你得到了测试结果的缩写摘要。如果你返回文档字符串并将 warp(-4) 的预期结果从 0 编辑为 4，那么在重新运行该方法时你会看到以下输出（请先保存脚本）：

```
In [10]: doctest.testmod(set_warp)
**********************************************************************
File "C:\\Users\\hanna\\...\\file_play\\set_warp.py", line 21, in set_warp.warp
Failed example:
    warp(-4)
Expected:
    4
Got:
    0
**********************************************************************
1 items had failures:
   1 of   6 in set_warp.warp
***Test Failed*** 1 failures.
Out[10]: TestResults(failed=1, attempted=6)
```

要打印 doctest 模块尝试的内容、它期望的内容以及它发现的内容的详细日志，请将 verbose=True 传递给 testmod()。以下是无失败情况的结果：

```
In [11]: doctest.testmod(set_warp, verbose=True)
Trying:
warp(5)
Expecting:
ok
5
Trying:
warp(3.5)
Expecting:
3
ok
Trying:
warp(12)
Expecting:
10
ok
Trying:
warp(-4)
Expecting:
0
ok
Trying:
warp(0)
Expecting:
0
ok
Trying:
warp('ten')
Expecting:
Traceback (most recent call last):
...
ValueError: factor must be a number
ok
1 items had no tests:
set_warp
1 items passed all tests:
6 tests in set_warp.warp
6 tests in 2 items.
6 passed and 0 failed.
Test passed.
```

你也可以从 Anaconda 提示符或终端运行 doctest，只需导航到存放 Python 文件的目录，然后使用 `-v` 开关（用于详细模式）运行以下命令：

```
python _your_file_name.py -v
```

若要获得简单摘要，请省略 `-v` 开关。

除了检查模块的文档字符串是否最新外，你还可以使用 doctest 验证测试文件或测试对象中的交互式示例是否按预期工作。这被称为回归测试，可确保先前开发和测试过的软件在更改后仍能正常运行。

你还可以使用 doctest 为软件包编写教程文档，并大量配备输入-输出示例。要了解更多信息，请访问 [Python doctest 文档](https://docs.python.org/3/library/doctest.html)。

## 在 Spyder 代码分析窗格中检查文档字符串

你可以使用 Spyder IDE 检查你的文档字符串是否符合既定准则。结果将显示在代码分析窗格中（该窗格在第 4 章第 85 页介绍过），以及文本编辑器本身中。

## 设置 Spyder 首选项

要设置 Spyder 以检查文档字符串，请在顶部工具栏上单击 工具 ▶ 首选项。在 首选项 窗口中，单击 完成和代码检查。然后，选择 文档字符串样式 选项卡。你应该会看到图 14-2 所示的窗口。确保选中 启用文档字符串样式代码检查 复选框。

![](img/3b0a354c7b79ca72ad906e36596b24ff_424_0.png)

图 14-2：Spyder 的文档字符串样式窗口

用于选择文档字符串代码检查规范的下拉菜单提供三个选项：PEP 257、NumPy 和 Custom。如前所述，PEP 257 是 Python 的官方文档字符串指南，因此我们将在此使用它。

除了 PEP 257 之外，科学界的一些成员使用 NumPy 文档字符串标准（[NumPy 文档字符串标准安装指南](https://numpydoc.readthedocs.io/en/latest/install.html)）。你可以在 [Sphinxcontrib-Napoleon 示例](https://sphinxcontrib-napoleon.readthedocs.io/en/latest/example_numpy.html) 中找到此样式的示例。

你还可以根据 [错误代码](http://www.pydocstyle.org/en/stable/error_codes.html) 选择显示或忽略某些错误。

