

该函数使用内置的单元数组 varargin，用于存储任意数量的输入参数。函数 nargin 返回传递给该函数的输入参数个数。在此例中，半径是传递的第一个参数，因此存储在 varargin 的第一个元素中。如果传递了第二个参数（即 nargin 为 2），则它是一个指定单位的字符。

```
function area = areafori (varargin)
% areafori returns the area of a circle in feet
% The radius is passed, and potentially the unit of
% inches is also passed, in which case the result will be
% given in inches instead of feet
% Format: areafori (radius) or areafori (radius, 'i')

n = nargin; % number of input arguments
radius = varargin(1); % Given in feet by default

if n == 2
    unit = varargin(2);
    if unit == 'i' % if inches is specified, convert the radius
        radius = radius * 12;
    end
end

area = pi * radius .^ 2;
end
```

> 注意
> 花括号用于引用单元数组 varargin 中的元素。

以下是调用此函数的一些示例：

```
>> areafori(3)
ans =
   28.2743

>> areafori (1, 'i')
ans =
  452.3893
```

在此例中，假设半径始终会传递给该函数。因此可以修改函数头，以指明将传递半径，然后传递可变数量的其余参数（要么没有，要么一个）：

```
function area = areafori2 (radius, varargin)
% areafori2 returns the area of a circle in feet
% The radius is passed, and potentially the unit of
% inches is also passed, in which case the result will be
% given in inches instead of feet
% Format: areafori2(radius) or areafori2(radius, 'i')
n = nargin; % number of input arguments
if n == 2
    unit = varargin{1};
    % If inches is specified, convert the radius
    if unit == 'i'
        radius = radius * 12;
    end
end
area = pi * radius .^ 2;
end
```

```
>> areafori(1, 'i')
ans =
   452.3893

>> areafori(3)
ans =
   28.2743
```

请注意，nargin 返回输入参数的总数，而不仅仅是单元数组 varargin 中的参数数量。

带有可变数量输入参数的函数头基本上有两种格式。对于具有一个输出参数的函数，选项如下：

```
function outarg = fname(varargin)
```

```
function outarg = fname(input arguments, varargin)
```

要么某些输入参数内置于函数头中，而 varargin 存储传递的其他任何内容，要么所有输入参数都放入 varargin 中。

## 练习 10.3

等比数列的和由以下公式给出

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_316_0.png)

编写一个名为 geosumr 的函数，接收 r 的值并计算并返回等比数列的和。如果向函数传递了第二个参数，则它是 n 的值；否则，函数会为 n 生成一个随机整数（范围从 5 到 30）。请注意，完成此操作不需要循环。以下对该函数的调用示例说明了结果应是什么。

```
>> geosumr(1) % 1 + 1^1 + 1^2 + 1^3 + 1^4 + 1^5
ans =
   6
```

```
>> g = geometer(2,4) % 1 + 2^1 + 2^2 + 2^3 + 2^4
g =
   31

>> geometer(1) % 1 + 1^1 + 1^2 + 1^3 + ... ?
ans =
   12
```

请注意，在最后一个示例中，为 n 生成了一个随机整数（必定为 11）。为函数使用以下头，并填写其余部分：

```
function sgs = geometer(r, varargin)
```

## 10.3.2 可变数量的输出参数

也可以指定可变数量的输出参数。例如，将一个输入参数传递给以下函数 typesize。该函数始终返回一个字符，指定输入参数是标量（'s'）、向量（'v'）还是矩阵（'m'）。该字符通过输出参数 arrtype 返回。

此外，如果输入参数是向量，则函数返回向量的长度；如果输入参数是矩阵，则函数返回矩阵的行数和列数。使用输出参数 varargout，它是一个单元数组。因此，对于向量，长度通过 varargout 返回；对于矩阵数组，行数和列数均通过 varargout 返回。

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
```

```
>> typesize(5)
ans =
s
```

```
>> [arrtype, len] = typesize(4:6)
arrtype =
v
len =
3
```

```
>> [arrtype, r, c] = typesize(4:6:3:5)
arrtype =
m
r =
2
c =
3
```

在所示示例中，用户必须实际知道参数的类型，以确定赋值语句左侧应有多少个变量。如果变量过多，将导致错误。

```
>> [arrtype, r,c] = typesize(4:6)
Error in ==> typesize at 7
[r c] = size(inputval);
```

??? 输出参数 "varargout(2)"（以及可能的其他参数）在调用 "C:\\path\\typesize.m>typesize" 时未赋值。

可以调用函数 nargout 来确定调用函数时使用了多少个输出参数。例如，在以下函数 mysize 中，将一个矩阵传递给该函数。该函数的行为类似于内置函数 size，即返回行数和列数。但是，如果使用三个变量来存储调用此函数的结果，它还将返回元素总数：

```
mysize.m
function [row col varargout] = mysize(mat)
% mysize returns dimensions of input argument
% and possibly also total # of elements
% Format: mysize(inputArgument)

[row col] = size(mat);

if nargout == 3
    varargout{1} = row*col;
end
end
```

```
>> [r c] = mysize(eye(3))
r =
 3
c =
 3
```

```
>> [r c elem] = mysize(eye(3))
r =
 3
c =
 3
elem =
 9
```

在前一个示例中对 `mysize` 函数的第一次调用中，`nargout` 的值为 2，因此该函数仅返回输出参数 `row` 和 `col`。在第二次调用中，由于赋值语句左侧有三个变量，`nargout` 的值为 3；因此，该函数还返回了元素总数。

带有可变数量输出参数的函数头基本上有两种格式：

```
function varargout = fname(input args)
function [output args, varargout] = fname(input args)
```

要么某些输出参数内置于函数头中，而 `varargout` 存储返回的任何其他内容，要么所有内容都放入 `varargout` 中。函数的调用方式如下：

```
[ variables ] = fname(input args) ;
```

**注意**
函数 `nargout` 不返回函数头中的输出参数数量，而是返回从函数中预期的输出参数数量（即，调用函数时赋值语句左侧向量中的变量数量）。

## QUICK QUESTION！

将摄氏度温度传递给名为 `converttemp` 的函数。我们可以如何编写此函数，使其将此温度转换为华氏度，并可能还转换为开尔文，具体取决于输出参数的数量？转换公式如下：

F = 9/5 C + 32
K = C + 273.15

以下是对该函数的可能调用：

```
>> df = converttemp(17)
df =
```

```
62.6000
>> [df dk] = converttemp(17)
df =
 62.6000
dk =
 290.1500
```

**答案：** 我们可以用两种不同的方式编写此函数：一种在函数头中仅使用 `varargout`，另一种在函数头中既有华氏度的输出参数，又有 `varargout`。

## QUICK QUESTION!—CONT'D

```
converttemp.m

function [degreesF, varargout] = converttemp(degreesC)
% converttemp converts temperature in degrees C
%   to degrees F and maybe also K
% Format: converttemp(C temperature)

degreesF = 9/5*degreesC + 32;
n = nargout;
if n == 2
    varargout{1} = degreesC + 273.15;
end
end
```

```
converttempi.m

function varargout = converttempi(degreesC)
% converttempi converts temperature in degrees C
%   to degrees F and maybe also K
% Format: converttempi(C temperature)

n = nargout;
varargout{1} = 9/5*degreesC + 32;
if n == 2
    varargout{2} = degreesC + 273.15;
end
end
```

## 10.4 嵌套函数

正如我们所见，循环可以嵌套，即一个循环在另一个循环内部，函数也可以嵌套。嵌套函数的术语是，外部函数内部可以包含内部函数。当函数嵌套时，每个函数都必须有 end 语句（类似于循环）。嵌套函数的一般格式如下：

```
outer function header

body of outer function

inner function header
    body of inner function
end % inner function

more body of outer function

end % outer function
```

