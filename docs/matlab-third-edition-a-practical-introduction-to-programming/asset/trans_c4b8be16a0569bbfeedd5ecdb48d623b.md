

调用此函数的示例如下：

```
>> [h, m, s] = breaktime(7515)
h =
 2
m =
 5
s =
 15
```

与之前一样，将函数返回的所有值存储在单独的变量中非常重要。

### 6.1.2 完成任务而不返回值的函数

许多函数并不计算值，而是完成某项任务，例如打印格式化输出。由于这些函数不返回任何值，因此函数头中没有输出参数。

不返回任何值的函数定义的一般形式如下：

```
functionname.m
function functionname(input arguments)
% Comment describing the function
Statements here
end
```

请注意函数头中缺少什么：没有输出参数，也没有赋值运算符。

例如，以下函数仅以句子格式打印传递给它的数字参数：

```
printem.m
function printem (a,b)
% printem prints two numbers in a sentence format
% Format: printem (num1, num2)
fprintf('The first number is %.1f and the second is %.1f\n',a,b)
end
```

由于该函数不执行任何计算，因此函数头中没有输出参数，也没有赋值运算符 (=)。调用 printem 函数的示例如下：

```
>> printem(3.3, 2)
The first number is 3.3 and the second is 2.0
```

请注意，由于该函数不返回值，因此不能从赋值语句中调用它。任何尝试这样做都会导致错误，例如：

```
>> x = printem(3, 5) % Error!!
Error using printem
Too many output arguments.
```

因此，我们可以将不返回值的函数调用视为一条独立的语句，因为函数调用不能嵌入到其他语句中，例如赋值语句或输出语句。

不返回任何值的函数所完成的任务（例如，fprintf 语句的输出或图形）有时被称为副作用。一些函数注释标准包括将副作用放在块注释中。

### 练习 6.2

编写一个函数，接收一个向量作为输入参数，并以句子格式打印向量中的各个元素。

```
>> printveclems([5.9 33 11])
Element 1 is 5.9
Element 2 is 33.0
Element 3 is 11.0
```

### 6.1.3 返回值与打印的函数

计算并返回值（通过输出参数）的函数通常不会同时打印它们；这留给调用的脚本或函数。将这些任务分开是良好的编程实践。

如果函数只是打印一个值，而不是返回它，那么该值无法在后续计算中使用。例如，以下是一个仅打印圆周长的函数：

```
calccircum.m
function calccircum(radius)
% calccircum displays the circumference of a circle
% but does not return the value
% Format: calccircum (radius)
disp(2 * pi * radius)
end
```

调用此函数会打印周长，但无法存储该值以便在后续计算中使用：

```
>> calccircum(3.3)
20.7345
```

由于函数不返回任何值，尝试将值存储在变量中会导致错误：

```
>> c = calcircum(3.3)
Error using calcircum
Too many output arguments.
```

相比之下，以下函数计算并返回周长，以便可以存储并在其他计算中使用。例如，如果圆是圆柱的底面，我们希望计算圆柱的表面积，则需要将 calccircum2 函数的结果乘以圆柱的高度。

```
calccircum2.m
function circle_circum = calccircum2(radius)
% calccircum2 calculates and returns the
% circumference of a circle
% Format: calccircum2(radius)
circle_circum = 2 * pi * radius;
end
```

```
>> circumference = calccircum2(3.3)
circumference =
20.7345
```

```
>> height = 4;
>> surf_area = circumference * height
surf_area =
82.9380
```

### 6.1.4 向函数传递参数

在迄今介绍的所有函数示例中，函数调用中至少传递了一个参数，作为函数头中相应输入参数的值。这种将参数值传递给函数中输入参数的方法称为按值传递。

但是，在某些情况下，不需要向函数传递任何参数。例如，考虑一个仅打印带两位小数的随机实数的函数：

```
printrand.m
function printrand()
% printrand prints one random number
% Format: printrand or printrand()
fprintf('The random # is %.2f\n',rand)
end
```

调用此函数的示例如下：

```
>> printrand()
The random # is 0.94
```

由于没有向函数传递任何内容，函数调用的括号中没有参数，函数头中也没有。函数和函数调用中甚至都不需要括号。以下方法也可行：

```
printrandp.m
function printrandp
% printrandp prints one random number
% Format: printrandp or printrandp()
fprintf('The random # is %.2f\n',rand)
end
```

```
>> printrandp
The random # is 0.52
```

实际上，无论函数头中是否有空括号，函数都可以带或不带空括号进行调用。

这是一个既不接收任何输入参数也不返回任何输出参数的函数示例；它只是完成了一项任务。

以下是另一个不接收任何输入参数但返回值的函数示例。该函数提示用户输入字符串并返回输入的值。

```
stringprompt.m
function outstr = stringprompt
% stringprompt prompts for a string and returns it
% Format: stringprompt or stringprompt()
disp('When prompted, enter a string of any length.')
outstr = input('Enter the string here: ','s');
end
```

```
>> mystring = stringprompt
When prompted, enter a string of any length.
Enter the string here: Hi there
mystring =
Hi there
```

### 练习 6.3

编写一个函数，提示用户输入至少一个字符的字符串，循环进行错误检查以确保字符串至少有一个字符，并返回该字符串

### 快速问题！

重要的是，函数调用中的参数数量必须与函数头中的输入参数数量相同，即使该数量为零。另外，如果函数返回多个值，则重要的是在赋值语句左侧的向量中拥有相同数量的变量来“捕获”所有值。虽然变量不足不是错误，但返回的一些值将会丢失。以下问题旨在突出这一点。

给定以下函数头（请注意，这只是函数头，而不是完整的函数定义）：

```
function [outa, outb] = qq1(x, y, z)
```

以下对该函数的拟议调用中，哪些是有效的？

- a) [var1, var2] = qq1(a, b, c);
- b) answer = qq1(3, y, q);
- c) [a, b] = myfun(x, y, z);
- d) [outa, outb] = qq1(x, z);

### 答案

第一个拟议的函数调用 (a) 是有效的。有三个参数传递给函数头中的三个输入参数，函数名为 qq1，并且赋值语句中有两个变量来存储函数返回的两个值。函数调用 (b) 是有效的，尽管只有函数返回的第一个值会存储在 answer 中，第二个值将丢失。函数调用 (c) 无效，因为函数名给定错误。函数调用 (d) 无效，因为只向函数传递了两个参数，但函数头中有三个输入参数。

## 6.2 MATLAB 程序组织

通常，MATLAB 程序由一个调用函数来执行实际工作的脚本组成。

### 6.2.1 模块化程序

模块化程序是将解决方案分解为模块，并将每个模块实现为函数的程序。调用这些函数的脚本通常称为主程序。

为了演示这一概念，我们将使用计算圆面积的非常简单的示例。在第 6.3 节中将给出一个更长、更现实的示例。对于此示例，计算圆面积的算法有三个步骤：

- 获取输入（半径）
- 计算面积
- 显示结果。

在模块化程序中，将有一个主脚本（或者可能是一个函数）来调用三个独立的函数以完成这些任务：

