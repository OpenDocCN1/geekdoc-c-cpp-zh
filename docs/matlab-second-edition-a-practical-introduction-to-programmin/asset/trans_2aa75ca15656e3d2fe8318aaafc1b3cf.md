

where fhandle 存储 *函数句柄*；它本质上是引用函数的一种方式。句柄使用 @ 运算符赋给变量名。括号中的参数对应传递给函数的参数，与其他任何类型的函数一样。*函数体* 是函数的主体，可以是任何有效的 MATLAB® 表达式。例如，这里是一个计算并返回圆面积的匿名函数：

```
>> ciarea = @ (radius) pi * radius .^ 2;
```

函数句柄名是 *ciarea*。一个参数被传递给输入参数 *radius*。函数体是表达式 *pi * radius .^ 2*。使用 ^ 运算符，以便可以将半径向量传递给函数。

然后使用句柄并向其传递参数来调用函数。使用函数句柄的函数调用看起来就像使用函数名的函数调用一样：

```
>> ciarea(4)
ans =
   50.2655
```

```
>> ciarea(1:4)
ans =
   3.1416  12.5664  28.2743  50.2655
```

与存储在 M 文件中的函数不同，如果没有参数传递给匿名函数，函数定义和函数调用中仍然必须包含括号。例如，以下是一个打印带两位小数的随机实数的匿名函数，以及对此函数的调用：

```
>> ptran = @ () fprintf('%.2f\n',rand);
>> ptran()
0.95
```

仅键入函数句柄的名称将显示其内容，即函数定义。

```
>> ptran
ptran =
  @ () fprintf('%.2f\n',rand)
```

这就是为什么必须使用括号来调用函数，即使没有传递参数。

匿名函数可以保存到 MAT 文件中，并在需要时加载。

```
>> ciarea = @ (radius) pi * radius .^ 2;
>> save anonfns ciarea
>> clear
>> load anonfns
>> who
Your variables are:
ciarea

>> ciarea
ciarea =
 @(radius) pi * radius .^ 2
```

其他匿名函数可以追加到此 MAT 文件中。尽管匿名函数的一个优点是它们不必保存到单独的 M 文件中，但将一组相关的匿名函数保存在单个 MAT 文件中通常很有用。经常使用的匿名函数可以保存在 MAT 文件中，然后在每个 MATLAB 命令窗口中从此 MAT 文件加载。

### 练习 10.1

创建自己的匿名函数来计算圆、矩形和其他东西（由你决定）的面积。将这些匿名函数存储在名为 myareas.mat 的文件中。

## 10.2 函数句柄的用途

函数句柄也可以为匿名函数以外的函数创建，包括内置函数和用户定义函数。例如，以下将为内置阶乘函数创建一个函数句柄：

```
>> facth = @factorial;
```

@ 运算符获取函数的句柄，然后将其存储在变量 facth 中。

然后可以使用句柄来调用函数，就像匿名函数的句柄一样，例如：

```
>> facth(5)
ans =
 120
```

使用函数句柄调用函数而不是使用函数名称本身并不能说明其有用性，因此一个明显的问题是：为什么除了匿名函数以外的函数也需要函数句柄。

### 10.2.1 函数函数

使用函数句柄的一个原因是能够将函数传递给其他函数——这些被称为函数函数。例如，假设我们有一个创建 x 向量的函数。y 向量是通过在每个 x 点上求值函数来创建的，然后绘制这些点。

```
fnfnexamp.m
function fnfnexamp (funh)
% fnfnexamp receives the handle of a function
% and plots that function of x (which is 1:25:6)
% Format: fnfnexamp(function handle)
x = 1 : 25 : 6 ;
y = funh (x) ;
plot (x, y, 'ko')
xlabel ( 'x' )
ylabel ( 'fn(x)' )
title (func2str (funh) )
end
```

我们想要做的是将函数作为输入参数 funh 的值传递，例如 sin、cos 或 tan。仅传递函数名是不行的：

```
>> fnfnexamp(sin)
??? Error using ==> sin
Not enough input arguments.
```

相反，我们必须传递函数的句柄：

```
>> fnfnexamp(@sin)
```

这将创建 y 向量为 sin(x)，然后显示如图 10.1 所示的图。函数 func2str 将函数句柄转换为字符串；这用于标题。

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_312_0.png)

图 10.1 通过传递函数句柄到 plot 创建的 sin 图

改为传递 cos 函数的句柄将绘制余弦而不是正弦：

```
>> fnfnexamp(@cos)
```

我们也可以将任何用户定义或匿名函数的句柄传递给 fnfnexamp 函数。

还有一个内置函数 str2func，它将字符串转换为函数句柄。包含函数名的字符串可以作为输入参数传递，然后转换为函数句柄。

```
fstrfn2.m
function fstrfn2(funstr)
% fstrfn2 receives the name of a function as a string
% it converts this to a function handle and
% then plots the function of x (which is 1:25:6)
% Format: fstrfn2(function name as string)
x = 1:.25:6;
funh = str2func(funstr) ;
y = funh(x);
plot(x,y,'ko')
xlabel('x')
ylabel('f(x)')
title('fn(x)')
end
```

通过向函数传递字符串来调用它，将创建相同的图：

```
>> fstrfn2('sin')
```

### 练习 10.2

编写一个函数，它将接收 x 向量和函数句柄作为输入参数，创建一个向量 y，该向量是 x 的函数（无论传递哪个函数句柄），并绘制 x 和 y 向量的数据，标题中包含函数名。

MATLAB 有一些内置函数函数。一个内置函数函数是 fplot，它在指定的极限之间绘制函数。调用 fplot 的形式是

```
fplot(fnhandle,[xmin xmax] )
```

例如，要将 sin 函数传递给 fplot，可以传递其句柄（结果见图 10.2）：

```
>> fplot(@sin,[-pi pi])
```

fplot 函数是一个很好的快捷方式——不需要创建 x 和 y 向量，并且它绘制连续曲线而不是离散点。

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_314_0.png)

图 10.2 使用 fplot 创建的 sin 图

函数 feval 将求值函数句柄并为指定参数执行函数。例如，以下等同于 sin(3.2)：

```
>> feval(@sin, 3.2)
ans =
-0.0584
```

## 10.3 可变数量的参数

迄今为止我们编写的函数包含固定数量的输入和输出参数。例如，在我们之前定义的以下函数中，有一个输入参数和两个输出参数：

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

然而，情况并非总是如此。可以有可变数量的参数，包括输入参数和输出参数。内置单元数组 varargin 可用于存储可变数量的输入参数，内置单元数组 varargout 可用于存储可变数量的输出参数。这些是单元数组，因为参数可能是不同类型，只有单元数组才能在各个元素中存储不同种类的值。函数 nargin 返回传递给函数的输入参数的数量，函数 nargout 确定从函数返回的预期输出参数的数量。

### 10.3.1 可变数量的输入参数

例如，以下函数 areafori 具有可变数量的输入参数，可以是一个或两个。函数名代表“面积，英尺或英寸”。如果只向函数传递一个参数，它表示英尺半径。如果传递两个参数，第二个可以是字符 'i'，表示结果应以英寸为单位（对于任何其他字符，默认假设为英尺）。

