

我们已经看到MATLAB中的内置函数factorial用于计算阶乘，并且我们已经看到如何使用运行乘积实现迭代定义。现在我们将改为编写一个名为fact的递归函数。该函数将接收一个整数n，为简单起见，我们假设它是正整数，并将使用之前给出的递归定义来计算n!。

```
function facn = fact(n)
% function recursively finds n!
% Format: fact (n)
if n == 1
    facn = 1;
else
    facn = n * fact(n - 1);
end
end
```

该函数计算一个值，使用if-else语句在基本情况和一般情况之间进行选择。如果传递给函数的值是1，则函数返回1，因为1!等于1。否则，适用一般情况。根据定义，该函数正在计算的n的阶乘定义为n乘以(n - 1)的阶乘。因此，该函数将n * fact(n - 1)赋给输出参数。

这是如何工作的？与上面为3!描绘的示例完全相同。让我们跟踪一下如果将整数3传递给函数会发生什么：

- fact(3) 尝试赋值 3 * fact(2)
- fact(2) 尝试赋值 2 * fact(1)
- fact(1) 赋值 1
- fact(2) 赋值 2
- fact(3) 赋值 6

当函数首次被调用时，3不等于1，因此执行语句

```
facn = n * fact(n - 1);
```

这将尝试将3 * fact(2)的值赋给facn，但此表达式尚未可以求值，因此暂时无法赋值，因为首先必须找到fact(2)的值。

因此，赋值语句被对fact函数的递归调用中断。对函数fact(2)的调用导致尝试赋值2 * fact(1)，但同样，此表达式尚未可以求值。接下来，对函数fact(1)的调用导致赋值语句完整执行，因为它只赋值1。一旦达到基本情况，中断的赋值语句就可以按逆序求值了。

调用该函数产生与内置factorial函数相同的结果，如下所示：

```
>> fact(5)
ans =
 120

>> factorial(5)
ans =
 120
```

递归阶乘函数是递归函数的一个非常常见的示例。然而，这有点是个糟糕的示例，因为计算阶乘不需要递归。在编程中，也可以同样好地使用for循环（或者，当然，MATLAB中的内置函数）。

另一个更好的示例是一个不返回任何内容，而只是打印的递归函数。以下函数prtwords接收一个句子，并按逆序打印句子中的单词。prtwords函数的算法如下：

- 将一个句子作为输入参数接收。
- 使用strtok将句子分解为第一个单词和句子的其余部分。
- 如果句子的其余部分不为空（即，如果还有更多内容），则递归调用prtwords函数并将句子的其余部分传递给它。
- 打印单词。

函数定义如下：

```
prtwords.m
function prtwords(sent)
% prtwords recursively prints the words in a string
% in reverse order
% Format: prtwords(string)

[word, rest] = strtok(sent);
if ~isempty(rest)
    prtwords(rest)
end
disp(word)
end
```

以下是调用该函数并传递句子“what does this do”的示例：

```
>> prtwords('what does this do')
do
this
does
what
```

调用函数时发生情况的大纲如下：

```
The function receives 'what does this do'
It breaks it into word = 'what', rest = ' does this do'
Since "rest" is not empty, calls prtwords, passing "rest"
    The function receives ' does this do'
    It breaks it into word = 'does', rest = ' this do'
    Since "rest" is not empty, calls prtwords, passing "rest"
        The function receives ' this do'
        It breaks it into word = 'this', rest = ' do'
        Since "rest" is not empty, calls prtwords, passing "rest"
            The function receives ' do'
            It breaks it into word = 'do', rest = ''
            "rest" is empty so no recursive call
            Print 'do'
    Print 'this do'
Print 'does'
Print 'what'
```

在此示例中，基本情况是字符串的其余部分为空——换句话说，已到达原始句子的末尾。每次调用函数时，函数的执行都会被对该函数的递归调用中断，直到达到基本情况。当达到基本情况时，整个函数都可以执行，包括打印单词（在基本情况下，单词为"do"）。

一旦该函数的执行完成，程序将返回到单词为"this"的先前版本的函数，并完成

## 练习 10.4

对于以下函数，

```
function outvar = recurfn(num)
% Format: recurfn(number)
if num < 0
    outvar = 4;
else
    outvar = 3 + recurfn(num - 1);
end
end
```

调用函数recurfn(2,3)将返回什么？思考一下，然后输入该函数并测试它。

通过打印单词“this”来完成执行。此过程继续；函数的各个版本按逆序完成，因此程序最终按逆序打印句子中的单词。

## 总结

## 常见陷阱

- 尝试仅将函数名传递给一个函数；相反，必须传递函数句柄
- 认为nargin是varargin中的元素数量（可能是，但不一定；nargin是输入参数的总数）
- 忘记递归函数的基本情况

## 编程风格指南

- 当函数体仅由一个简单表达式组成时，使用匿名函数。
- 将相关的匿名函数一起存储在一个MAT文件中。
- 如果某些输入和/或输出始终会传递到/从函数，则为它们使用标准输入参数/输出参数。只有在事先不知道是否需要其他输入/输出参数时，才使用varargin和varargout。
- 尽可能使用迭代而非递归。

| MATLAB 保留字 | |
| :--- | :--- |
| end（用于函数） | |

| MATLAB 函数和命令 | |
| :--- | :--- |
| func2str | varargin |
| str2func | varargout |
| fplot | nargin |
| feval | nargout |

| MATLAB 运算符 | |
| :--- | :--- |
| 匿名函数句柄 @ | |

## 练习

1. 可以使用斯特林公式来近似阶乘：

$n! \approx \sqrt{2 \pi n} (\frac{n}{e})^n$

编写一个匿名函数来实现此功能。

2. 空气中声速为每秒49.2 \(\sqrt{T}\)英尺，其中T是华氏绝对温度（度Rankine）。编写一个匿名函数来计算此值。将一个参数（以度R为单位的空气温度）传递给该函数，它将返回声速。

3. 参数x的双曲正弦定义为

hyperbolicsine(x) = (e^x - e^-x)/2

编写一个匿名函数来实现此功能。将您的结果与内置函数sinh进行比较。

4. 在狭义相对论中，洛伦兹因子是一个数字，用于描述当速度相对于光速显著时，速度对各种物理性质的影响。从数学上讲，洛伦兹因子给出为

\(\gamma = \frac{1}{\sqrt{1 - \frac{v^2}{c^2}}}\)

编写一个匿名函数gamma，它将接收速度v并计算洛伦兹因子。使用3 x 10^8 m/s作为光速c。

5. 创建一组用于长度转换的匿名函数，并将它们存储在名为lenconv.mat的文件中。为每个函数起一个描述性名称，例如cmtoinch，用于从厘米转换为英寸。

6. 编写一个函数，它将以x和y向量的形式接收数据，以及一个绘图函数的句柄，并生成图形。例如，对该函数的调用将类似于 wsfun(@x, y, @bar)。

7. 编写一个函数plot2fnhand，它将接收两个函数句柄作为输入参数，并在两个Figure窗口中显示这些函数的图表，标题中包含函数名。该函数将创建一个从1到n的x向量（其中n是4到10之间的随机整数）。例如，如果函数如下调用：

>> plot2fnhand(@sqrt, @exp)

且随机整数为5，则Figure窗口1将显示x = 1:5的sqrt函数，第二个Figure窗口将显示x = 1:5的exp(x)。

8. 编写一个匿名函数来实现以下二次函数：3x^2 - 2x + 5。然后，使用fplot在-6到6的范围内绘制该函数的图像。

9. 使用feval作为完成以下函数调用的替代方法：

abs (-4)
size(zeros(4))

对于第二个，使用feval两次！

10. 有一个名为cellfun的内置函数，它为单元数组中的每个元素求值。创建一个单元数组，然后调用cellfun函数，传递length函数的句柄和单元数组，以确定单元数组中每个元素的长度。

