

## 5.3.5 在 while 循环中对用户输入进行错误检查

在大多数应用程序中，当提示用户输入内容时，存在有效的取值范围。如果用户输入了错误的值，程序不应继续使用错误的值，或者仅仅打印一条错误消息，而应重复提示。程序应不断提示用户、读取值并对其进行检查，直到用户输入一个在正确范围内的值。这是条件循环的一个非常常见的应用：循环直到用户在程序中正确输入一个值。这称为错误检查。

例如，以下脚本提示用户输入一个正数，并循环打印错误消息并重复提示，直到用户最终输入一个正数。

```
readonenum.m

% Loop until the user enters a positive number
inputnum=input('Enter a positive number: ');
while inputnum < 0
    inputnum = input('Invalid! Enter a positive number: ');
end
fprintf('Thanks, you entered a %f \n',inputnum)
```

运行此脚本的示例如下：

```
>> readonenum
Enter a positive number: -5
Invalid! Enter a positive number: -2.2
Invalid! Enter a positive number: c
Error using input
Undefined function or variable 'c'.
Error in input (line 5)
    inputnum = input('Invalid! Enter a positive number: ');
Invalid! Enter a positive number: 44
Thanks, you entered a 44.0
```

> **注意**
> MATLAB 本身会捕获字符输入并打印一条错误消息，并重复提示，直到输入了 c。

### 快速问题！

我们如何修改前面的示例，使脚本要求用户输入 n 次正数，其中 n 是定义为 3 的整数？

### 答案

每次用户输入一个值时，脚本都会检查，并在 while 循环中不断告诉用户输入无效，直到输入一个有效的正数。通过将错误检查放在重复 n 次的 for 循环中，用户最终被迫输入三个正数，如下所示。

### 快速问题！继续

```
readnums.m

% Loop until the user enters n positive numbers
n = 3;
fprintf('Please enter %d positive numbers\n',n)
for i=1:n
    inputnum=input('Enter a positive number: ');
    while inputnum < 0
        inputnum = input('Invalid! Enter a positive number: ');
    end
end
fprintf('Thanks, you entered a %.1f \n',inputnum)
end

>> readnums
Please enter 3 positive numbers
Enter a positive number: 5.2
Thanks, you entered a 5.2
Enter a positive number: 6
Thanks, you entered a 6.0
Enter a positive number: -7.7
Invalid! Enter a positive number: 5
Thanks, you entered a 5.0
```

## 5.3.5.1 整数的错误检查

由于 MATLAB 默认对所有值使用 double 类型，为了检查用户是否输入了整数，程序必须将输入值转换为整数类型（例如 int32），然后检查它是否等于原始输入。以下示例说明了这一概念。

如果变量 num 的值是实数，将其转换为 int32 类型会对其进行四舍五入，因此结果与原始值不同。

```
>> num = 3.3;
>> num = int32(num)
num =
   3

>> num == intnum
ans =
   0
```

然而，如果变量 num 的值是整数，将其转换为整数类型不会改变该值。

```
>> num = 4;
>> num = int32(num)
num =
  4
>> num = int8(num)
ans =
  1
```

以下脚本利用这一思想对整数数据进行错误检查；它会循环，直到用户正确输入一个整数。

### readoneint.m

```
% Error-check until the user enters an integer
inputnum = input('Enter an integer: ');
num2 = int32(inputnum);
while num2 ~= inputnum
    inputnum = input('Invalid! Enter an integer: ');
    num2 = int32(inputnum);
end
fprintf('Thanks, you entered a %d \n',inputnum)
```

运行此脚本的示例如下：

```
>> readoneint
Enter an integer: 9.5
Invalid! Enter an integer: 3.6
Invalid! Enter an integer: -11
Thanks, you entered a -11

>> readoneint
Enter an integer: 5
Thanks, you entered a 5
```

将这些想法结合起来，以下脚本会循环，直到用户正确输入一个正整数。条件有两部分，因为该值必须为正且必须是整数。

### readoneposint.m

```
% Error checks until the user enters a positive integer
inputnum = input('Enter a positive integer: ');
num2 = int32(inputnum);
while num2 ~= inputnum || num2 < 0
    inputnum = input('Invalid! Enter a positive integer: ');
    num2 = int32(inputnum);
end
fprintf('Thanks, you entered a %d \n',inputnum)
```

```
>> readoneposint
Enter a positive integer: 5.5
Invalid! Enter a positive integer: -4
Invalid! Enter a positive integer: 11
Thanks, you entered a 11
```

### 练习 5.6

修改脚本 readoneposint，使其读取 n 个正整数，而不仅仅是一个。

## 5.4 使用向量和矩阵的循环：向量化

在大多数编程语言中，对向量执行操作时，会使用 **for** 循环遍历整个向量，并使用循环变量作为向量的索引。一般来说，在 MATLAB 中，假设存在一个向量变量 **vec**，索引范围从 1 到向量的长度，**for** 语句会遍历所有元素，对每个元素执行相同的操作：

```
for i = 1:length(vec)
    % do something with vec(i)
end
```

事实上，这是将值存储在向量中的一个原因。通常，向量中的值表示“同一事物”，因此，在程序中通常会对每个元素执行相同的操作。

同样，对于对矩阵的操作，需要使用嵌套循环，行和列上的循环变量用作矩阵的下标。一般来说，假设存在一个矩阵变量 **mat**，我们使用 **size** 分别返回行数和列数，并在 **for** 循环中使用这些变量。如果希望对矩阵中的每一行执行某个操作，嵌套 for 循环如下所示：

```
[r, c] = size(mat);
for row = 1:r
    for col = 1:c
        % do something with mat(row,col)
    end
end
```

如果相反，希望对矩阵中的每一列执行某个操作，外层循环将遍历列。（注意，然而，对矩阵元素的引用始终先指行索引，再指列索引。）

```
[r, c] = size(mat);
for col = 1:c
    for row = 1:r
        % do something with mat(row,col)
    end
end
```

通常，在 MATLAB 中这并非必要！虽然 **for** 循环在 MATLAB 的许多其他应用中非常有用，但它们通常不用于向量或矩阵的操作；相反，高效的方法是使用内置函数和/或运算符。这称为向量化代码。在许多其他语言中，将循环和选择语句与向量和矩阵一起使用是一项基本编程概念，因此“编程概念”和“高效方法”在本节中，以及在本书其余部分的某些程度上都被强调。

## 5.4.1 向量化求和和乘积

例如，假设我们想要执行标量乘法——在此例中将向量 v 的每个元素乘以 3——并将结果存回 v 中，其中 v 初始化如下：

```
>> v = [3 7 2 1];
```

### 编程概念

要实现此目的，我们可以遍历向量中的所有元素，并将每个元素乘以 3。在以下示例中，循环中的输出被抑制，然后显示结果向量：

```
>> for i = 1:length(v)
    v(i) = v(i) * 3;
  end
>> v
v =
 9 21 6  3
```

### 高效方法

```
>> v = v * 3
```

我们如何计算 n 的阶乘，n! = 1 * 2 * 3 * 4 *... * n？

### 编程概念

基本算法是将运行乘积初始化为 1，并将运行乘积乘以 1 到 n 之间的每个整数。这在一个函数中实现：

```
myfact.m
function runprod = myfact(n)
% myfact returns n!
% Format of call: myfact(n)

runprod = 1;
for i = 1:n
    runprod = runprod * i;
end
end
```

可以将任何正整数参数传递给此函数，它将计算该数的阶乘。例如，如果传递 5，该函数将计算并返回 1*2*3*4*5，即 120：

```
>> myfact(5)
ans =
 120
```

