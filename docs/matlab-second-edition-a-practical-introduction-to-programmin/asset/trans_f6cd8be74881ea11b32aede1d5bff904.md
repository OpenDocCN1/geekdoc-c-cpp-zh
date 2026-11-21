

## 快速问题！--续

```
readnums.m
% Loop until the user enters n positive numbers
n=3;
fprintf('Please enter %d positive numbers\n\n',n)
for i=1:n
    inputnum=input('Enter a positive number: ');
    while inputnum <= 0
        inputnum = input('Invalid! Enter a positive number: ');
    end
end
fprintf('Thanks, you entered a %.1f \n',inputnum)
end
```

```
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

## 整数的错误检查

由于 MATLAB 默认对所有值都使用 double 类型，为了检查用户是否输入了整数，程序必须将输入值转换为整数类型（例如 int32），然后检查它是否等于原始输入。以下示例说明了这一概念。

如果变量 num 的值是实数，将其转换为 int32 类型会对其进行四舍五入，因此结果与原始值不同。

```
>> num = 3.3;
>> inum = int32(num)
inum =
   3
```

```
>> num == inum
ans =
   0
```

另一方面，如果变量 num 的值是整数，将其转换为整数类型不会改变其值。

```
>> num = 4;
>> inum = int32(num)
inum =
   4
```

```
>> num == inum
ans =
  1
```

以下脚本利用这一思想对整数数据进行错误检查；它会循环，直到用户正确输入一个整数为止。

readoneint.m

```
% Error-check until the user enters an integer
inputnum = input('Enter an integer: ');
num2 = int32(inputnum) ;
while num2 ~= inputnum
    inputnum = input('Invalid! Enter an integer: ');
    num2 = int32(inputnum);
end
fprintf('Thanks, you entered a %d\n',inputnum)
```

运行此脚本的示例如下：

```
>> readoneint
Enter an integer: 9.5
Invalid! Enter an integer: 3.6
Invalid! Enter an integer: -11
Thanks, you entered a -11
```

```
>> readoneint
Enter an integer: 5
Thanks, you entered a 5
```

将这些想法结合起来，以下脚本会循环，直到用户正确输入一个正整数。条件有两部分，因为该值必须为正且必须是整数。

readoneposint.m

```
% Error-checks until the user enters a positive integer
inputnum = input('Enter a positive integer: ');
num2 = int32(inputnum);
while num2 ~= inputnum || num2 < 0
    inputnum = input('Invalid! Enter a positive integer: ');
    num2 = int32(inputnum);
end
fprintf('Thanks, you entered a %d\n',inputnum)
```

```
>> readoneposint
Enter a positive integer: 5.5
Invalid! Enter a positive integer: -4
Invalid! Enter a positive integer: 11
Thanks, you entered a 11
```

## 练习 4.9

修改前面的脚本，以读取 $n$ 个正整数，而不仅仅是一个。

## 总结

### 常见陷阱

- 忘记将累加和或计数变量初始化为 0
- 忘记将累积乘积变量初始化为 1
- 在需要循环的情况下，未意识到如果某个操作需要对矩阵中的每一行执行，则外层循环必须遍历行（如果某个操作需要对每一列执行，则外层循环必须遍历列）
- 未意识到 while 循环的操作可能根本不会被执行
- 未能对程序输入进行错误检查

### 编程风格指南

- 仅在必要时才使用循环进行重复：
  - for 语句用于计数循环
  - while 语句用于条件循环
- 如果希望使用内置常量 i 和 j，请不要将 i 或 j 用作迭代器变量名
- 缩进循环体
- 如果循环变量仅用于指定循环体要执行的次数，请使用冒号运算符 1:n，其中 n 是要执行的次数
- 尽可能预分配向量和矩阵（在事先知道大小时）
- 在循环中读取数据时，只有在需要再次访问单个数据值时，才将其存储在数组中

| MATLAB 保留字 |
|---|
| while | end |
| for | |

| MATLAB 函数和命令 |
|---|
| factorial | cumprod |
| sum | min |
| prod | max |
| cumsum | |

## 练习

- 1. 编写一个 `for` 循环，以 0.2 为步长打印从 1.5 到 3.1 的实数列。

- 2. 编写一个函数 `sumsteps2`，它计算并返回从 1 到 n 以步长 2 求和的结果，其中 n 是传递给函数的参数。例如，如果传递 11，它将返回 1 + 3 + 5 + 7 + 9 + 11。请使用 `for` 循环完成此操作。调用函数的形式如下：
  
  ```
  >> sumsteps2(11)
  ans =
  36
  ```

- 3. 编写一个函数 `proby2`，它接收一个正整数 n 的值，并计算并返回从 1 到 n（如果 n 是偶数，则从 1 到 n - 1）的奇整数的乘积。

- 4. 提示用户输入一个整数 n，并打印 “I love this stuff!” n 次。

- 5. 在命令行窗口中，编写一个 `for` 循环，遍历从 32 到 255 的整数。对于每个整数，显示字符编码中对应的字符。

- 6. 在命令行窗口中，编写一个 `for` 循环，以句子格式打印向量变量中的元素。例如，如果向量如下：
  
  ```
  >> vec = [5.5 11 3.45];
  ```
  
  则结果应为：
  
  ```
  Element 1 is 5.50.
  Element 2 is 11.00.
  Element 3 is 3.45.
  ```
  
  无论向量中有多少个元素，该 `for` 循环都应正常工作。

- 7. 编写一个脚本，它将：
  - 生成一个 2 到 5 之间的随机整数
  - 循环那么多次，以
  - 提示用户输入一个数字
  - 打印迄今输入的数字之和，保留一位小数

信号处理应用有很多。电压、电流和声音都是在生物医学工程、声学和电信等多种学科中研究的信号示例。从连续信号中采样离散数据点是一个重要概念

- 8. 一名音响工程师从麦克风录制了一个声音信号。该声音信号被“采样”，即记录了离散间隔处的值（而不是连续声音信号）。每个数据样本的单位是伏特。然而，麦克风并非始终开启，因此低于某个阈值的数据样本被视为麦克风未开启时采样的数据值，因此不是有效数据样本。音响工程师想知道声音信号的平均电压。

编写一个脚本，它将提示用户输入阈值和数据样本的数量，然后输入各个数据样本。程序将打印平均值和有效数据样本的计数，或者如果没有有效数据样本，则打印错误消息。命令行窗口中的输入和输出示例如下所示。

```
Please enter the threshold below which samples will be considered to be invalid: 3.0
Please enter the number of data samples to enter: 7
Please enter a data sample: 0.4
Please enter a data sample: 5.5
Please enter a data sample: 5.0
Please enter a data sample: 2.1
Please enter a data sample: 6.2
Please enter a data sample: 0.3
Please enter a data sample: 5.4
```

4 个有效数据样本的平均值为 5.53 伏特。

注意
在没有有效数据样本的情况下，程序将打印错误消息，而不是右侧显示的最后一行。

- 9. 编写一个脚本，它将把数据从文件加载到矩阵中。先创建数据文件，并确保文件中每一行的值数量相同，以便可以将其加载到矩阵中。使用 for 循环，它将创建与矩阵行数相同数量的图形窗口，并在单独的图形窗口中绘制每一行的数字。

- 10. 一台机器切割 N 段管道。每次切割后，每段管道都会被称重并测量长度；这两个值随后存储在名为 pipedat 的文件中（每行先存储重量，再存储长度）。不考虑单位，重量应在 2.1 到 2.3 之间（包含），长度应在 10.3 到 10.4 之间（包含）。以下只是用于处理这些数据的长脚本的开头部分。目前，脚本只计算有多少个废品。废品是指重量和/或长度无效的任何管道段。举个简单的例子——如果 N 为 3（即文件中有三行），文件存储如下：

```
2.14 10.30
2.32 10.36
2.20 10.35
```

则只有一个废品，即第二个，因为它太重了。脚本将打印：

```
There were 1 rejects.
```

- 11. 改进上一个问题的输出。如果只有一个废品，应打印 "There was 1 reject."，否则，对于 n 个废品，应打印 "There were n rejects."。

