
要打印的表达式。在此示例中，%d 是格式信息的一个示例。

%d 有时被称为 **占位符**，因为它指定了字符串后面表达式的值应打印的位置。占位符中的字符称为 **转换字符**，它指定正在打印的值的类型。还有其他占位符，但以下是简单占位符的列表：

- %d 整数（它实际上代表十进制整数）
- %f 浮点数（实数）
- %c 单个字符
- %s 字符串

字符串末尾的字符 `\n` 是一个称为 **换行符** 的特殊字符，打印它时，随后的输出会移到下一行。

### 快速问题！

如果 `fprintf` 语句末尾省略了换行符，你认为会发生什么？

**答：** 如果没有它，下一个提示符会出现在输出的同一行上。它仍然是一个提示符，因此可以输入表达式，但如这里所示，看起来很混乱。

```
>>> fprintf('The value is %d, surely!',...
4>3)
The value is 64, surely!>> 5 + 3
ans =
 8
```

不过，请注意，使用 `disp` 函数时，提示符始终会出现在下一行：

```
>> disp('Hi')
Hi
>>
```

另外，请注意，省略号可以用在字符串后面，但不能用在中间。

### 快速问题！

如何在输出中获得空行？

**答：** 连续使用两个换行符。

```
>>> fprintf('The value is %d\n\nOK!',4^3)
The value is 64

OK!
```

这也指出，换行符可以出现在字符串的任何位置；打印时，输出会移到下一行。

请注意，换行符也可以用于输入语句中的提示符。例如，

```
>> x = input('Enter the \nx coordinate: ');
Enter the
x coordinate: 4
```

不过，这是输入提示符中允许的唯一格式字符。

要打印两个值，格式字符串中会有两个占位符，格式字符串后面会有两个表达式。表达式按顺序填充占位符。

```
>> fprintf('The int is %d and the char is %c\n', ...
33 - 2, 'x')
The int is 31 and the char is x
```

> **注意**
> 如果字段宽度大于必要宽度，将打印 **前导空格**，如果指定的小数位数多于必要位数，将打印 **尾随零**。

**fprintf** 的占位符中也可以包含字段宽度，它指定打印时总共使用多少个字符。例如，%5d 表示打印整数时的字段宽度为 5，%10d 表示打印字符串时的字段宽度为 10。对于浮点数，也可以指定小数位数；例如，%6.2f 表示字段宽度为 6（包括小数点和两位小数），并保留两位小数。对于浮点数，也可以只指定小数位数；例如，%.3f 表示保留三位小数，无论字段宽度如何。

```
>> fprintf('The int is %d and the float is %6.2f\n', 5, 4.9)
The int is   5 and the float is   4.90
```

### 快速问题！

如果你尝试用以下方式在字段宽度为 3、保留两位小数的情况下打印 1234.5678，你认为会发生什么？

```
>> fprintf('%3.2f\n', 1234.5678)
1234.57
```

如果字段宽度不足以打印数字，字段宽度会被增加。基本上，截断数字会产生误导性结果，但四舍五入小数位数对数字的影响不大。

**答：** 它会打印完整的 1234，但将小数四舍五入到两位，即，

### 快速问题！

如果使用 %d 转换字符但尝试打印实数，会发生什么？

**答：** MATLAB 将使用指数表示法显示结果。

```
>> fprintf('%d\n', 1234567.89)
1.234568e+006
```

> 注意：如果你想要指数表示法，这不是获得它的正确方法；相反，可以使用可用的转换字符。使用帮助浏览器查看此选项以及许多其他选项！

格式字符串有许多其他选项。例如，正在打印的值可以在字段宽度内使用减号左对齐。以下示例显示了使用 %5d 和使用 %-5d 打印整数 3 的区别。下面的 x 用于显示间距。

```
>> fprintf('The integer is xx%5dxx and xx%-5dxx\n',3,3)
The integer is xx   3xx and xx3   xx
```

另外，通过指定“小数位数”可以截断字符串：

```
>> fprintf('The string is %s or %.2s\n', 'street', 'street')
The string is street or st
```

除了换行符之外，格式字符串中还可以打印几个特殊字符。要打印斜杠，需要连续使用两个斜杠；同样，要打印单引号，需要连续使用两个单引号。另外，\t 是制表符。

```
>> fprintf('Try this out: tab\t quote '' slash \\ slash \\\n')
Try this out: tab quote slash/
```

## 打印向量和矩阵

对于向量，如果格式字符串中包含转换字符和换行符，则无论向量本身是行向量还是列向量，都会按列打印。

```
>> vec = 2:5;
>> fprintf('%d\n', vec)
2
3
4
5
```

如果没有换行符，它会按行打印，但下一个提示符会出现在同一行上：

```
>> fprintf('%d', vec)
2345>>
```

不过，在脚本中，可以打印一个单独的换行符来避免此问题。用空格分隔数字也是更好的做法。

```
printvec.m
% This demonstrates printing a vector
vec = 2:5;
fprintf('%d ', vec)
fprintf('\n')
```

```
>> printvec
2 3 4 5
>>
```

如果已知向量中的元素个数，可以指定相应数量的转换字符，然后加上换行符：

```
>> fprintf('%d %d %d %d\n', vec)
2 3 4 5
```

不过，这不够通用，因此不推荐使用。

对于矩阵，MATLAB 会按列展开矩阵。例如，考虑以下随机 2 x 3 矩阵：

```
>> mat = [5 9 8; 4 1 10]
mat =
     5     9     8
     4     1    10
```

指定一个转换字符，然后加上换行符，将按一列打印矩阵中的元素。首先打印的是第一列的值，然后是第二列，依此类推。

```
>> fprintf('%d\n', mat)
5
4
9
1
8
10
```

如果指定三个 %d 转换字符，fprintf 将在每行输出中打印三个数字，但矩阵仍按列展开。它首先打印第一列的两个数字（跨输出的第一行），然后打印第二列的第一个值，依此类推。

```
>> fprintf('%d %d %d\n', mat)
5 4 9
1 8 10
```

不过，如果使用三个 %d 转换字符打印矩阵的转置，矩阵将按创建时的形式打印。

```
>> fprintf('%d %d %d\n', mat') % Note the transpose
5 9 8
4 1 10
```

对于向量和矩阵，即使无法指定格式，disp 函数通常也比 fprintf 更易于使用，因为它以直观的方式显示结果。例如，

```
>> mat = [15 11 14; 7 10 13]
mat =
    15    11    14
     7    10    13
>> disp(mat)
    15    11    14
     7    10    13
```

```
>> vec = 2:5
vec =
     2   3   4   5
>> disp(vec)
     2   3   4   5
```

## 2.4 带输入和输出的脚本

现在将所有这些结合起来，我们可以实现本章开头的算法。以下脚本计算并打印圆的面积。它首先提示用户输入半径，读取半径，然后根据该半径计算并打印圆的面积。

```
script2.m
% This script calculates the area of a circle
% It prompts the user for the radius
% Prompt the user for the radius and calculate
% the area based on that radius
fprintf('Note: the units will be inches.\n')
radius = input('Please enter the radius: ');
area = pi * (radius^2);
% Print all variables in a sentence format
fprintf('For a circle with a radius of %.2f inches,\n', ...
radius)
fprintf('The area is %.2f inches squared\n',area)
```

执行脚本会产生以下输出：

```
>> script2
Note: The units will be inches.
Please enter the radius: 3.9
For a circle with a radius of 3.90 inches,
The area is 47.78 inches squared
```

请注意，前两个赋值语句（包括输入）的输出通过在末尾加上分号来抑制。在脚本中通常这样做，以便程序显示内容的精确格式由 fprintf 函数控制。

## 练习 2.3

编写一个脚本，分别提示用户输入一个字符和一个数字，并以字段宽度 4 打印字符，以及以字段宽度 5、左对齐且保留两位小数打印数字。通过输入不同宽度的数字来测试此功能。
