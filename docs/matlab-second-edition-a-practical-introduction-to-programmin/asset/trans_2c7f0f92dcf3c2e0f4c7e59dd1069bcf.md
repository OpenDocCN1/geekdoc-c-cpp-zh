

$i$ 的下一个值被加到 $runsum$ 的值上。该函数将返回最终结果，即存储在输出参数 $runsum$ 中的从 1 到输入参数 $n$ 的所有整数之和。

```
sum1ToN.m
function runsum = sum1ToN(n)
% sum1ToN returns the sum of integers from 1 to n
% Format of call: sum1ToN(n)

runsum = 0;
for i = 1:n
    runsum = runsum + i;
end
end
```

> 注意 在将和初始化为 0 以及在循环中累加时，输出被抑制了。

例如，如果将 5 传递为输入参数 $n$ 的值，该函数将计算并返回 1 + 2 + 3 + 4 + 5，即 15：

```
>> sum1ToN(5)
ans =
15
```

## 练习 4.1

编写一个函数 $sumMtoN$，它与前面的函数类似，但将计算从 $m$ 到 $n$ 的整数之和。例如，如果将整数 4 和 7 传递给该函数，它将计算 4 + 5 + 6 + 7：

```
>> sumMtoN(4,7)
ans =
22
```

for 循环的另一个非常常见的应用是查找累积乘积。例如，与其查找从 1 到 $n$ 的整数之和，不如查找从 1 到 $n$ 的整数乘积。基本上，我们想要实现

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_128_0.png)

或计算乘积 1 * 2 * 3 * 4 * ... * $n$，这被称为 $n$ 的阶乘，写作 $n!$。

### 编程概念

基本算法与查找和类似，只不过我们需要将循环变量的每个值乘到累积乘积上。区别在于，虽然累积和变量初始化为 0，但累积乘积变量必须初始化为 1。因此，第一次将值乘以它时，不会改变原始值。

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

任何正整数参数都可以传递给此函数，它将计算该数的阶乘。例如，如果传递 5，该函数将计算并返回 1 * 2 * 3 * 4 * 5，即 120。

```
>> myfact(5)
ans =
   120
```

### 高效方法

MATLAB 有一个内置函数 factorial，可用于查找整数 n 的阶乘。

```
>> factorial(5)
ans =
   120
```

## 向量的求和与乘积

前面的示例查找了按固定间隔排列的值的和或乘积，例如从 1 到整数 n。然而，我们经常希望查找向量中元素的和和/或乘积，而不论这些值是什么。例如，我们将编写一个函数来对向量中的所有元素求和。

### 编程概念

向量作为参数传递给函数。函数遍历向量的所有元素，从 1 到向量的长度，将它们全部加到累积和中。

```
myvecsum.m
function outarg = myvecsum(vec)
% myvecsum returns the sum of the elements in a
% vector
% Format of call: myvecsum(vector)

outarg = 0;
for i = 1:length(vec)
    outarg = outarg + vec(i);
end
end
```

任何向量都可以传递给此函数；例如，我们可以直接在方括号中指定元素的值：

```
>> myvecsum([5 9 4])
ans =
   18
```

### 高效方法

MATLAB 有一个内置函数 sum，可用于对向量中的所有值求和。同样，任何向量都可以传递给 sum 函数：

```
>> sum([5 9 4])
ans =
   18
```

函数 myvecsum 说明了一个非常重要的概念：遍历向量中的所有元素，对每个元素执行某些操作。在此示例中，我们将向量中的每个元素加到累积和中，该累积和存储在输出参数 outarg 中。请注意，循环变量 i 用作向量的索引。

第一次循环时，当 i 的值为 1 时，vec(1)（即 5）的值被加到 outarg 的值上（即 0 + 5，或 5）。第二次循环时，当 i 的值为 2 时，vec(2)（即 9）被加到 outarg 中（现在存储 5 + 9，或 14）。然后，第三次也是最后一次循环时，vec(3)（即 4）被加进去，因此 outarg 现在存储 0 + 5 + 9 + 4，即 18。

这实际上是将值存储在向量中的一个原因。向量中的值通常代表“同一事物”，因此在程序中通常会对每个元素执行相同的操作。实现此目的的 for 循环的一般形式为

```
for i = 1:length(vectorvariable)
    do something with vectorvariable(i)
end
```

循环变量遍历向量中的所有元素，从 1 到末尾（由 length(vectorvariable) 给出），对每个元素执行某些操作，指定为 vectorvariable(i)。

作为另一个示例，我们将编写一个函数来查找向量中所有元素的乘积。

### 编程概念

向量作为参数传递给函数。函数遍历向量的所有元素，从 1 到向量的长度，将它们全部乘以累积乘积。

```
myvecprod.m
function outarg = myvecprod(vec)
% myvecprod returns the product of
% the elements in a vector
% Format of call: myvecprod(vector)

outarg = 1;
for i = 1:length(vec)
    outarg = outarg * vec(i);
end
end

>> myvecprod([5 9 4])
ans =
180
```

### 高效方法

MATLAB 有一个内置函数 prod，可返回向量中所有值的乘积。

```
>> prod([5 9 4])
ans =
180
```

### 快速问题！

我们如何编写一个函数 prodMtoN 来计算并返回整数 m 到 n 的乘积，而不假设参数的特定顺序？换句话说，函数调用 prodMtoN(3,6) 和 prodMtoN(6,3) 都将返回 3*4*5*6 的结果，即 360。

答案在以下方框中。

### 编程概念

要从较小的值循环到较大的值，我们首先需要比较它们的值，并在必要时交换它们。

```
prodMToN.m
function prodprod = prodMToN(m,n)
% prodMToN returns the product of m:n
% using a loop
% Format: prodMToN(m,n) or prodMToN(n,m)

% Make sure m is less than n
if m > n
    temp = m;
    m = n;
    n = temp;
end

% Loop to calculate the running product
runprod = 1;
for i = m:n
    runprod = runprod * i;
end
end
```

### 高效方法

与其交换 m 和 n 的值，不如使用步长为 +1 或 -1 的冒号运算符来创建向量。此外，与其循环计算累积乘积，不如使用 prod 函数。

```
prodMToNii.m
function output = prodMToNii(m,n)
% prodMToNii returns the product of m:n
% using : and prod
% Format: prodMToNii(m,n) or prodMToNii(n,m)

if m < n
    output = prod(m:n);
else
    output = prod(m:-1:n);
end
end
```

此外，MATLAB 具有函数 **cumsum** 和 **cumprod**，它们返回累积和或乘积的向量。例如，对于以下向量，第一个值是 5，因此它是 **cumsum** 返回的向量中的第一个值。然后下一个值是 9，所以 5 + 9 等于 14，最后 14 + 4 等于 18。

```
>> vec = [5 9 4];
>> cumsum(vec)
ans =

   5  14  18
```

由于 **vec** 是行向量，结果也是行向量；将列向量传递给 **cumsum** 将得到列向量。累积乘积函数 **cumprod** 则计算 5，然后是 5 * 9，最后是 5 * 9 * 4：

```
>> cumprod(vec)
ans =

   5  45  180
```

**cumsum** 和 **cumprod** 函数将返回与输入向量具有相同维度的向量。

## 预分配向量

基本上有两种编程方法可用于模拟 **cumsum** 函数。一种方法是从空向量开始，将每个累积和值连接到向量中。然而，扩展向量效率非常低。更好的方法是将向量 **预分配** 到正确的大小，然后更改每个元素的值以成为连续的累积和。这里将展示两种方法。

在以下函数中，输出参数初始化为空向量 []。然后，每次将向量中的下一个元素加到累积和时，这个新和都会连接到向量的末尾。

```
myveccumsum.m
function outvec = myveccumsum(vec)
% myveccumsum simulates cumsum for a vector
% Format: myveccumsum(vector)

outvec = [];
runsum = 0;
for i = 1:length(vec)
    runsum = runsum + vec(i);
    outvec = [outvec runsum];
end
end
```

