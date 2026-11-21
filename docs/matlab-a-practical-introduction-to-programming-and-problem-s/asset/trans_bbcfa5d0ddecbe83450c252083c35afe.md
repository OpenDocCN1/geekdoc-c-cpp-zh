

`explain` 函数的算法如下：

- 打印关于 e、exp 函数以及如何求近似值的说明。

`limit` 函数的算法如下：

- 调用子函数 `askforn` 提示用户输入一个整数 n。
- 使用 n 计算并打印 e 的近似值。

子函数 `askforn` 的算法如下：

- 提示用户为 n 输入一个正整数。
- 循环打印错误消息并重新提示，直到用户输入一个正整数。
- 返回正整数 n。

`expfn` 函数的算法如下：

- 将 x 的值作为输入参数接收。
- 打印 exp(x) 的值。
- 为项数 n 分配一个任意值（另一种方法是提示用户输入此值）。
- 调用子函数 `apex`，使用包含 n 项的级数求 exp(x) 的近似值。
- 打印此近似值。

子函数 `apex` 的算法如下：

- 将 x 和 n 作为输入参数接收。
- 初始化一个用于级数项累加和的变量（第一项为 1）和一个用于分母阶乘的累积乘积变量。
- 循环将 n 项加到累加和中。
- 返回得到的和。

整个程序由以下 M 文件脚本和四个 M 文件函数组成：

```matlab
application.m
% This script explores e and the exponential function
% Call a function to display a menu and get a choice
choice = eoption;
% Choice 4 is to exit the program
while choice ~= 4
    switch choice
    case 1
        % Explain e
        explain;
case 2
    % Approximate e using a limit
    limit;
case 3
    % Approximate exp(x) and compare to exp
    x = input('Please enter a value for x: ');
    expfn(x);
end
% Display menu again and get user's choice
choice = eoption;
end
```

```matlab
eoption.m
% Function choice = eoption
% eoption prints the menu of options and error-checks
% until the user pushes one of the buttons
% Format: eoption or eoption()
choice = menu('Choose an e option', 'Explanation', ...
    'Limit', 'Exponential function', 'Exit Program');
% If the user closes the menu box rather than
% pushing one of the buttons, choice will be 0
while choice == 0
    disp('Error - please choose one of the options.')
    choice = menu('Choose an e option', 'Explanation', ...
        'Limit', 'Exponential function', 'Exit Program');
end
end
```

```matlab
explain.m
% Function explain
% explain explains a little bit about e
% Format: explain or explain()
fprintf('The constant e is called the natural')
fprintf(' exponential base.\n')
fprintf('It is used extensively in mathematics and')
fprintf(' engineering.\n')
fprintf('The value of the constant e is ~ 2.718\n')
fprintf('Raising e to the power of x is so common that\n')
fprintf('This is called the exponential function.\n')
fprintf('An approximation for e is found using a limit.\n')
fprintf('An approximation for the exponential function\n')
fprintf('can be found using a series.\n')
end
```

```matlab
limit.m
function limit
% limit returns an approximate of e using a limit
% Format: limit or limit()
% Call a subfunction to prompt user for n
n = askforn;
fprintf('An approximation of e with n = %d is %.2f\n', ...
    n, (1 + 1/n)^n)
end

function outn = askforn
% askforn prompts the user for n
% Format: askforn or askforn()
% It error-checks to make sure n is a positive integer

inputnum = input('Enter a positive integer for n: ');
num2 = int32(inputnum);
while num2 ~= inputnum || num2 < 0
    inputnum = input('Invalid! Enter a positive integer: ');
    num2 = int32(inputnum);
end
outn = inputnum;
end
```

```matlab
expfn.m
function expfn(x)
% expfn compares the built-in function exp(x)
% and a series approximation and prints
% Format: expfn(x)

fprintf('Value of built-in exp(x) is %.2f\n', exp(x))

% n is arbitrary number of terms
n = 10;
fprintf('Approximate exp(x) is %.2f\n', apex(x,n))
end

function outval = apex(x,n)
% apex approximates e to the x power using terms up to
% x to the nth power
% Format: apex(x,n)

% Initialize the running sum in the output argument
% outval to 1 (for the first term)
outval = 1;
% runprod is the factorial in the denominator
runprod = 1;

for i = 1:n
    runprod = runprod * i;
    outval = outval + (x^i)/runprod;
end
end
```

![](img/bc8d48fdf2085fada03ec857f02d9145_209_0.png)

图 6.1 应用程序的菜单窗口

运行脚本将弹出图 6.1 中所示的菜单。

随后发生的情况将取决于用户按下哪个按钮。每次用户按下按钮时，都会调用相应的函数，然后此菜单会再次出现。此过程将持续到用户按下“退出程序”按钮。将给出运行脚本的示例，涉及不同的按钮按压序列。

在以下示例中，用户：

- 关闭了导致错误消息并弹出新菜单的菜单窗口
- 选择了“解释”
- 选择了“退出程序”

```
>> application
Error - please choose one of the options.
The constant e is called the natural exponential base.
It is used extensively in mathematics and engineering.
The value of the constant e is ~ 2.718
Raising e to the power of x is so common that
this is called the exponential function.
An approximation for e is found using a limit.
An approximation for the exponential function
can be found using a series.
```

在以下示例中，用户：

- 选择了“极限”
  - 在提示输入 n 时，先后输入了两个无效值，最终输入了一个有效的正整数。
- 选择了“退出程序”

```
>> application
Enter a positive integer for n: -4
Invalid! Enter a positive integer: 5.5
Invalid! Enter a positive integer: 10
An approximation of e with n = 10 is 2.59
```

为了查看 n 增大时 e 近似值的差异，用户在以下示例中反复选择“极限”，并每次输入越来越大的值：

```
>> application
Enter a positive integer for n: 4
An approximation of e with n = 4 is 2.44
Enter a positive integer for n: 10
An approximation of e with n = 10 is 2.59
Enter a positive integer for n: 30
An approximation of e with n = 30 is 2.67
Enter a positive integer for n: 100
An approximation of e with n = 100 is 2.70
```

在以下示例中，用户：

- 选择了“指数函数”
  - 提示时，输入了 4.6 作为 x
- 再次选择了“指数函数”
  - 提示时，输入了 -2.3 作为 x
- 选择了“退出程序”

```
>> application
Please enter a value for x: 4.6
Value of built-in exp(x) is 99.48
Approximate exp(x) is 98.71
Please enter a value for x: -2.3
Value of built-in exp(x) is 0.10
Approximate exp(x) is 0.10
```

## 6.4 变量作用域

任何变量的**作用域**是其有效的工作区。在命令行窗口中创建的工作区称为**基础工作区**。

如前所述，如果在任何函数中定义了变量，则它是该函数的**局部变量**，这意味着它仅在该函数内部被知晓和使用。局部变量仅在函数执行期间存在；函数停止执行时，它们将不再存在。例如，在以下计算向量元素之和的函数中，有一个局部循环变量 `i`。

```matlab
mysum.m
function runsum = mysum(vec)
% mysum returns the sum of a vector
% Format: mysum(vector)
runsum = 0;
for i=1:length(vec)
    runsum = runsum + vec(i);
end
end
```

运行此函数不会向基础工作区添加任何变量，如以下所示：

```
>> clear
>> who
>> disp(mysum([5 9 1]))
15
>> who
>>
```

此外，在命令行窗口中定义的变量不能在函数中使用。

然而，脚本（与函数不同）确实会与命令行窗口中定义的变量进行交互。例如，将函数更改为脚本 mysumscript。

```matlab
mysumscript.m
% This script sums a vector
vec = 1:5;
runsum = 0;
for i=1:length(vec)
    runsum = runsum + vec(i);
end
disp(runsum)
```

脚本中定义的变量确实会成为基础工作区的一部分：

```
>> clear
>>
>> who
>> mysumscript
15
>> who
Your variables are:

runsum vec
```

在命令行窗口中定义的变量可以在脚本中使用，但不能在函数中使用。例如，向量 vec 可以在命令行窗口中定义（而不是在脚本中），然后在脚本中使用：

```matlab
mysumscriptii.m
% This script sums a vector from the Command Window
runsum = 0;
for i=1:length(vec)
    runsum = runsum + vec(i);
end
```

```
>> clear
>> vec = 1:7;
>> who
Your variables are:

vec
>> mysumscriptii
Your variables are:

i   runsum vec
>> runsum
runsum =
28
```

### 注意

**然而，这种编程风格非常糟糕。** 将向量 vec 传递给函数要好得多。

