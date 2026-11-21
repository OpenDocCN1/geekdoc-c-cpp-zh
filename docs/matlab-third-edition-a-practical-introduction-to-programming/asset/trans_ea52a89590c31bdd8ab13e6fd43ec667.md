

`fihandlevar` 存储 **函数句柄**；它本质上是指代函数的一种方式。句柄由 `@` 运算符返回，然后将此句柄赋给左侧的变量 `fihandlevar`。括号中的参数对应于传递给函数的参数，与其他任何类型的函数一样。函数体是函数的主体，可以是任何有效的 MATLAB® 表达式。例如，这里是一个计算并返回圆面积的匿名函数：

```
>> circarea = @(radius) pi * radius .^ 2;
```

函数句柄变量名为 `circarea`。有一个输入参数 `radius`。函数体是表达式 `pi * radius .^ 2`。使用 `.^` 数组运算符，以便可以将半径向量传递给函数。

然后使用句柄调用函数并向其传递参数；在这里，是半径或半径向量。使用函数句柄的函数调用看起来就像使用函数名的函数调用一样：

```
>> circarea(4)
ans =
   50.2655

>> areas = circarea(1:4)
areas =
   3.1416  12.5664  28.2743  50.2655
```

可以使用 `class` 函数查找 `circarea` 的类型：

```
>> class(circarea)
ans =
function_handle
```

与存储在 M 文件中的函数不同，如果未向匿名函数传递任何参数，函数定义和函数调用中仍必须包含括号。例如，以下是一个打印带两位小数的随机实数的匿名函数，以及对该函数的调用：

```
>> ptran = @() fprintf('%.2f\n',rand);
>> ptran()
0.95
```

仅输入函数句柄的名称将显示其内容，即函数定义。

```
>> ptran
ptran =
  @() fprintf('%.2f\n',rand)
```

这就是为什么必须使用括号来调用函数，即使未传递任何参数。

匿名函数可以保存到 MAT 文件中，并在需要时加载。

```
>> circarea = @ (radius) pi * radius .^ 2;
>> save anonfns circarea
>> clear
>> load anonfns
>> who
Your variables are:
circarea
>> circarea
circarea =
@ (radius) pi * radius .^ 2
```

其他匿名函数可以追加到此 MAT 文件中。尽管匿名函数的一个优点是无需保存到单独的 M 文件中，但将一组相关的匿名函数保存在单个 MAT 文件中通常很有用。经常使用的匿名函数可以保存在 MAT 文件中，然后在每个 MATLAB 命令窗口中从此 MAT 文件加载。

### 练习 10.1

创建自己的匿名函数来执行一些温度转换。将这些匿名函数保存在名为 "tempconverters.mat" 的文件中。

## 10.2 函数句柄的用途

函数句柄也可以为匿名函数以外的函数创建，包括内置函数和用户定义的函数。例如，以下代码将为内置阶乘函数创建一个函数句柄：

```
>> facth = @factorial;
```

`@` 运算符获取函数的句柄，然后将其存储在变量 `facth` 中。

然后可以使用句柄来调用函数，就像匿名函数的句柄一样，如下所示：

```
>> facth(5)
ans =
120
```

使用函数句柄调用函数而不是使用函数名称，本身并不能说明这有什么用处，因此一个显而易见的问题是：为什么除了匿名函数以外的函数也需要函数句柄。

### 10.2.1 函数函数

使用函数句柄的一个原因是能够将函数传递给其他函数——这些被称为 *函数函数*。例如，假设我们有一个创建 x 向量的函数。y 向量是通过在每个 x 点上求值函数来创建的，然后绘制这些点。

```
fnfnexamp.m
function fnfnexamp(funh)
% fnfnexamp receives the handle of a function
% and plots that function of x (which is 1:.25:6)
% Format: fnfnexamp(function handle)

x = -1:.25:6;
y = feval(x);
plot(x,y,'ko')
xlabel('x')
ylabel('fn(x)')
title([func2str(funh)])
end
```

我们想要做的是将一个函数作为输入参数 *funh* 的值传递，例如 sin、cos 或 tan。仅传递函数名是不行的：

```
>> fnfnexamp(sin)
Error using sin
Not enough input arguments.
```

相反，我们必须传递函数的句柄：

```
>> fnfnexamp(@sin)
```

![](img/3b93cb4d1f6d35d306ed3d0318c4ec24_317_0.png)

图 10.1 通过将函数句柄传递给绘图函数创建的 sin 图

这将创建 y 向量为 sin(x)，然后显示如图 10.1 所示的图。函数 `func2str` 将函数句柄转换为字符串；这用于标题。

如果改为传递 cos 函数的句柄，则会绘制余弦而不是正弦：

```
>> fnfnexamp(@cos)
```

我们也可以将任何用户定义或匿名函数的句柄传递给 `fnfnexamp` 函数。请注意，如果变量存储函数句柄，则只传递变量名（不带 `@` 运算符）。例如，对于我们之前定义的匿名函数：

```
>> fnfnexamp(circarea)
```

函数 `func2str` 将返回匿名函数的定义作为字符串，该字符串也可用作标题。例如：

```
>> circarea = @ (radius) pi * radius .^ 2;
>> fname = func2str(circarea)
fname =
@(radius)pi*radius.^2
```

还有一个内置函数 `str2func`，它可以将字符串转换为函数句柄。包含函数名的字符串可以作为输入参数传递，然后转换为函数句柄。

```
function fstrfnm
% function fstrfn(funstr)
% fstrfn receives the name of a function as a string
% It converts this to a function handle and
% then plots the function of x (which is 1:.25:6)
x = 1:.25:6;
fhun = str2func(funstr);
y = fhun(x);
plot(x,y,'ko')
xlabel('x')
ylabel('fn(x)')
title(funstr)
end
```

通过向函数传递字符串来调用它，将创建与图 10.1 相同的图：

```
>> fstrfn('sin')
```

### 练习 10.2

编写一个函数，它将接收 x 向量和函数句柄作为输入参数，创建一个向量 y（即 x 的函数，无论传递哪个函数句柄），并绘制 x 和 y 向量的数据，标题为函数名。

MATLAB 有一些内置的函数函数。一个内置的函数函数是 `fplot`，它在指定的极限之间绘制函数。调用 `fplot` 的形式为：

```
fplot(fnhandle, [xmin, xmax])
```

例如，要将 sin 函数传递给 `fplot`，需要传递其句柄（结果见图 10.2）。

```
>> fplot(@sin, [-pi pi])
```

![](img/3b93cb4d1f6d35d306ed3d0318c4ec24_318_0.png)

`fplot` 函数是一个很好的快捷方式——不需要创建 x 和 y 向量，并且它绘制连续曲线而不是离散点。

### 快速问题！

可以将匿名函数传递给 **fplot** 函数吗？
**答案**：可以，如下所示：

```
>> circarea = @ (radius) pi * radius .^ 2;
>> fplot(circarea, [1, 5])
>> title(func2str(circarea))
```

请注意，在这种情况下，调用 **fplot** 时不使用 `@` 运算符，因为 `circarea` 已经存储了函数句柄。

函数函数 `feval` 将求值函数句柄并为指定参数执行函数。例如，以下代码等同于 sin(3.2)：

```
>> feval(@sin, 3.2)
ans =
-0.0584
```

另一个内置函数函数是 `fzero`，它查找指定值附近函数的零点。例如：

```
>> fzero(@cos,4)
ans =
4.7124
```

## 10.3 可变数量的参数

我们迄今编写的函数都包含固定数量的输入参数和固定数量的输出参数。例如，在我们之前定义的以下函数中，有一个输入参数和两个输出参数：

```
areacirc.m
function [area, circum] = areacirc(rad)
% areacirc returns the area and
% the circumference of a circle
% Format: areacirc(radius)
area = pi * rad .* rad;
circum = 2 * pi * rad;
end
```

