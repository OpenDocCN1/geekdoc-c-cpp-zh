

将句柄传递给 cos 函数，则会绘制余弦而非正弦：

```
>> fnfnexamp(@cos)
```

我们也可以将任何用户定义或匿名函数的句柄传递给 fplot 函数。

还有一个内置函数 str2func，可将字符串转换为函数句柄。包含函数名的字符串可以作为输入参数传递，然后转换为函数句柄。

```
fstrfn2.m
function fstrfn2(funstr)
% fstrfn2 receives the name of a function as a string
% it converts this to a function handle and
% then plots the function of x (which is 1:25:6)
% Format: fstrfn2(function name as string)
x = 1:.25:6;
funn = str2func(funstr) ;
y = funn(x);
plot(x,y,'ko')
xlabel(' x ')
ylabel(' f(x) ')
title(funstr)
end
```

通过向函数传递字符串来调用它，将生成相同的图表：

```
>> fstrfn2('sin')
```

## PRACTICE 10.2

编写一个函数，接收 x 向量和函数句柄作为输入参数，生成向量 y（y 是 x 的函数，无论传递哪个函数句柄），并使用函数名作为标题绘制 x 和 y 向量的数据。

MATLAB 有一些内置的函数函数。其中一个内置函数函数是 fplot，用于在指定的限制之间绘制函数。调用 fplot 的形式为

```
fplot(fnhandle, [xmin xmax] )
```

例如，要将 sin 函数传递给 fplot，需传递其句柄（结果见图 10.2）：

```
>> fplot(@sin, [-pi pi])
```

fplot 函数是一个很好的快捷方式——无需创建 x 和 y 向量，它绘制的是连续曲线而非离散点。

![](img/bc8d48fdf2085fada03ec857f02d9145_317_0.png)

图 10.2 使用 fplot 创建的 sin 图

函数 feval 将计算函数句柄并为指定参数执行函数。例如，以下内容等同于 sin(3.2)：
>> feval(@sin, 3.2)
ans = -0.0584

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

然而，情况并非总是如此。可以有可变数量的参数，包括输入参数和输出参数。内置单元数组 varargin 可用于存储可变数量的输入参数，内置单元数组 varargout 可用于存储可变数量的输出参数。之所以是单元数组，是因为参数可能是不同类型，只有单元数组才能在各个元素中存储不同种类的值。函数 nargin 返回传递给函数的输入参数数量，函数 nargout 确定从函数返回的预期输出参数数量。

### 10.3.1 可变数量的输入参数

例如，以下函数 areafori 具有可变数量的输入参数，可以是一个或两个。函数名称代表“面积，英尺或英寸”。如果只向函数传递一个参数，则表示英尺半径。如果传递两个参数，第二个可以是字符 'i'，表示结果应以英寸为单位（对于任何其他字符，默认假设为英尺）。

该函数使用内置单元数组 varargin，用于存储任意数量的输入参数。函数 nargin 返回传递给函数的输入参数数量。在此例中，半径是传递的第一个参数，因此存储在 varargin 的第一个元素中。如果传递了第二个参数（即 nargin 为 2），则它是指定单位的字符。

```
function area = areafori(varargin)
% areafori returns the area of a circle in feet
% The radius is passed, and potentially the unit of
% inches is also passed, in which case the result will be
% given in inches instead of feet
% Format: areafori(radius) or areafori(radius, 'i')

n = nargin; % number of input arguments
radius = varargin{1}; % Given in feet by default

if n == 2
    unit = varargin{2};
    if unit == 'i' % if inches is specified, convert the radius
        radius = radius * 12;
    end
end

area = pi * radius .^ 2;
end
```

> 注 花括号用于引用单元数组 varargin 中的元素。

以下是调用此函数的一些示例：

```
>> areafori(3)
ans =
   28.2743

>> areafori(1,'i')
ans =
   452.3893
```

在此例中，假设半径始终会传递给函数。因此可以修改函数标题，以指示将传递半径，然后传递可变数量的其余输入参数（无或一个）：

```
function area = areafori2(radius, varargin)
% areafori2 returns the area of a circle in feet
% The radius is passed, and potentially the unit of
% inches is also passed, in which case the result will be
% given in inches instead of feet
% Format: areafori(radius) or areafori(radius, 'i')
n = nargin; % number of input arguments

if n == 2
   unit = varargin{1} ;
   % If inches is specified, convert the radius
   if unit == 'i'
      radius = radius * 12;
   end
end
area = pi* radius .^ 2;
end
```

```
>> areafori2(2,'i')
ans =
   452.3893

>> areafori2(3)
ans =
   28.2743
```

请注意，nargin 返回输入参数的总数，而不仅仅是单元数组 varargin 中的参数数量。

带有可变数量输入参数的函数标题基本上有两种格式。对于具有一个输出参数的函数，选项如下：

```
function outarg = fname(varargin)

function outarg = fname(input arguments, varargin)
```

要么某些输入参数内置于函数标题中，varargin 存储传递的其他任何内容，要么所有输入参数都放入 varargin 中。

## PRACTICE 10.3

等比数列的和由以下公式给出：
1 + r + r^2 + r^3 + r^4 + ... + r^n

编写一个名为 geosum 的函数，接收 r 的值并计算并返回等比数列的和。如果向函数传递第二个参数，则它是 n 的值；否则，函数为 n 生成一个随机整数（范围从 5 到 30）。请注意，完成此操作不需要循环。以下对此函数的调用示例说明了结果应为：

```
>> geosum(1.5) % 1 + 1^1 + 1^2 + 1^3 + 1^4 + 1^5
ans =
   6
```

```
>> g = geometer(2,4) % 1 + 2^1 + 2^2 + 2^3 + 2^4
g =
   31

>> geometer(1) % 1 + 1^1 + 1^2 + 1^3 ... ?
ans =
   12
```

请注意，在最后一个示例中，为 n 生成了一个随机整数（必定为 11）。为函数使用以下标题，并填写其余部分：

```
function sgs = geometer(r, varargin)
```

### 10.3.2 可变数量的输出参数

也可以指定可变数量的输出参数。例如，向以下函数 `typesize` 传递一个输入参数。该函数始终返回一个字符，指定输入参数是标量 ('s')、向量 ('v') 还是矩阵 ('m')。该字符通过输出参数 `arrtype` 返回。

此外，如果输入参数是向量，则函数返回向量的长度；如果输入参数是矩阵，则函数返回矩阵的行数和列数。使用输出参数 `varargout`，它是一个单元数组。因此，对于向量，长度通过 `varargout` 返回；对于矩阵数组，行数和列数均通过 `varargout` 返回。

```
typesize.m
function [arrtype, varargout] = typesize(inputval)
% typesize returns a character 's' for scalar, 'v'
% for vector, or 'm' for matrix input argument
% also returns length of a vector or dimensions of matrix
% Format: typesize(InputArgument)

[r c] = size(inputval);

if r==1 && c==1
    arrtype = 's';
elseif r==1 || c==1
    arrtype = 'v';
    varargout{1} = length(inputval);
else
    arrtype = 'm';
    varargout{1} = r;
    varargout{2} = c;
end
end

