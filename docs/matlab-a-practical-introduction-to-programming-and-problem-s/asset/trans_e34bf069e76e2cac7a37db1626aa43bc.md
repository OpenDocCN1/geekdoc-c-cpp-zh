

## 高效方法

在 MATLAB 中，只需使用关系运算符 > 即可自动完成此操作。

```
>> isg = vec > 5
isg =
0 1 0 0 1 1
```

请注意，使用关系运算符会创建一个由逻辑 true 或 false 值组成的向量。虽然当前示例是一个由 1 和 0 组成的向量，并且可以对向量 isg 进行数值运算，但其类型是 logical 而非 double。

```
>> doubres = isg + 5
ans =
5 6 5 5 6 6
```

| 名称 | 大小 | 字节 | 类 |
| :--- | :--- | :--- | :--- |
| doubres | 1x6 | 48 | double 数组 |
| isg | 1x6 | 6 | logical 数组 |
| vec | 1x6 | 48 | double 数组 |

要确定向量 vec 中有多少个元素大于 5，可以对结果向量 isg 使用 sum 函数：

```
>> sum(isg)
ans =
3
```

我们所做的是创建一个 *逻辑向量* isg。这个逻辑向量可用于对原始向量进行索引。例如，如果只需要向量中大于 5 的元素：

```
>> vec(isg)
ans =
9 6 11
```

这称为 *逻辑索引*。仅返回向量 vec 中对应的逻辑向量 isg 元素为逻辑 *true* 的元素。

要预分配一个全为逻辑 1 或 0 的向量或矩阵，可以使用函数 ones 和 zeros，然后将其转换为 logical 类型：

```
>> logical(zeros(2))
ans =
 0  0
 0  0
```

```
>> logical(ones(1,5))
ans =
 1  1  1  1  1
```

但是，MATLAB 还具有函数 true 和 false，它们可以完成此操作，并且比使用 logical 与 zeros 或 ones 更快、内存管理更高效：

```
>> false(2)
ans =
 0  0
 0  0
```

```
>> true(1,5)
ans =
 1  1  1  1  1
```

如何编写一个函数，该函数接收一个向量和一个整数，并返回一个逻辑向量，仅对向量中大于该整数的元素存储逻辑 true？

## 编程概念

该函数接收两个输入参数：向量和一个用于比较的整数 n（因此比使用 5 更通用一些）。它遍历输入向量中的每个元素，并根据 vec(i) > n 是 true 还是 false，在结果向量中存储 1 或 0。

```
testvecgtn.m
function outvec = testvecgtn(vec,n)
% testvecgtn tests whether elements in vector
% are greater than n or not
% Format: testvecgtn(vector, n)

% Preallocate the vector to logical false
outvec = false(size(vec));
for i = 1:length(vec)
    % Each element in the output vector stores 1 or 0
    if vec(i) > n
        outvec(i) = 1;
    else
        outvec(i) = 0;
    end
end
end
```

## 高效方法

```
testvecgtni.m
function outvec = testvecgtni(vec,n)
% testvecgtni tests whether elements in vector
% are greater than n or not with no loop
% Format: testvecgtni(vector, n)
outvec = vec > n;
```

### 5.4.1 逻辑内置函数

MATLAB 中有一些内置函数，可与逻辑向量或矩阵配合使用；其中两个是函数 any 和 all。函数 any 如果向量中有任何元素非零，则返回逻辑 true，否则返回 false。函数 all 仅当所有元素都非零时才返回逻辑 true。以下是一些示例。对于变量 vec1，所有元素都非零，因此 any 和 all 都返回 true。（回顾一下，任何非零值都可用于表示 true 的概念，而不仅仅是逻辑 1。）

```
>> vec1 = [1 3 1 2];
>> any(vec1)
ans =
  1
```

```
>> all(vec1)
ans =
  1
```

对于 vec2，有些但不是所有元素都非零；因此，any 返回 true，但 all 返回 false。

```
>> vec2 = [1 1 0 1]
vec2 =
  1   1   0   1
```

```
>> any(vec2)
ans =
1
```

```
>> all(vec2)
ans =
0
```

函数 find 返回满足给定条件的向量的索引。例如，要查找向量中所有大于 5 的元素：

```
>> vec = [5 3 6 7 2]
vec =
5 3 6 7 2
```

```
>> find(vec > 5)
ans =
3 4
```

作为使用此函数的示例，在前一章中，我们使用 while 循环解决了以下问题，但现在可以使用 find 更高效地解决它。某实验的数据已记录在名为 expdat.dat 的文件中。该文件包含一些数字，后跟一个 -99，然后是更多数字，全部在同一行上。然而，我们感兴趣的数据值仅是 -99 之前的那些值。脚本的算法如下：

- 将数据从文件读入向量。
- 创建一个新向量变量 newvec，仅包含直到但不包括 -99 的数据值。
- 使用黑色圆圈绘制新向量的值。

## 高效方法

使用 find 函数，我们可以定位存储 -99 的元素的索引。然后，新向量包含原始向量从第一个元素到存储 -99 的元素索引之前的索引的所有元素。

```
findval.m
% Reads data from a file, but only plots the numbers
% up to a flag of -99. Uses find and the colon operator
load expdat.dat
where = find(expdat == -99);
newvec = expdat(1:where-1);
plot(newvec, 'ko')
```

对于矩阵，find 函数在返回满足指定条件的索引时会使用线性索引。例如：

```
>> mata
mata =
  5   6   7   8
  9   7   5   3
```

```
>> find(mata == 5)
ans =
  1
  6
```

对于向量和矩阵，如果没有元素匹配条件，将返回一个空向量。

函数 isequal 在比较向量时很有用。在 MATLAB 中，对数组使用相等运算符会对每个元素返回 1 或 0；然后可以对结果数组使用 all 函数来确定所有元素是否相等。内置函数 isequal 也能完成此操作：

```
>> vec1 = [1 3 -4 2 99];
>> vec2 = [1 2 -4 3 99];
>> vec1 == vec2
ans =
  1   0   1   0   1
```

```
>> all(vec1 == vec2)
ans =
  0
```

```
>> isequal(vec1,vec2)
ans =
  0
```

MATLAB 还具有 or 和 and 运算符，它们对矩阵逐元素工作：

| 运算符 | 含义 |
| :--- | :--- |
| `\|` | 矩阵的逐元素 or |
| `&` | 矩阵的逐元素 and |

这些运算符将比较任意两个向量或矩阵，只要它们大小相同，就逐元素比较并返回一个相同大小的逻辑 1 和 0 组成的向量或矩阵。运算符 \|\| 和 && 仅用于标量，而不用于矩阵。例如：

```
>> v1 = [3 0 5 1];
>> v2 = [0 0 2 0];
```

```
>> v1 & v2
ans =
     0     0     1     0

>> v1 | v2
ans =
     1     0     1     1

>> v1 && v2
??? Operands to the || and && operators must be convertible to logical scalar values.
```

与数值运算符一样，了解运算符优先级规则很重要。表 5.1 显示了迄今为止介绍的运算符的规则，按优先级顺序排列。

| 运算符 | 优先级 |
|:---|:---|
| `()` 括号 | 最高 |
| 转置和幂 `'`, `.^`, `^` | |
| 一元：求负 `-`, 非 `~` | |
| 乘法、除法、`/`, `\`, `.*`, `./`, `.\` | |
| 加法、减法 `+`, `-` | |
| 冒号运算符 `:` | |
| 关系运算符 `<`, `<=`, `>`, `>=`, `==`, `~=` | |
| 逐元素 and `&` | |
| 逐元素 or `\|` | |
| and `&&` | |
| `\|\|` | |
| 赋值 `=` | 最低 |

### 5.5 向量化代码

向量化代码的术语基本上是指重写低效编写的代码（可能是用另一种语言编写的），以利用 MATLAB 的内置函数和操作。在许多情况下，这意味着使用这些内置函数和运算符，而不是编写循环和选择语句。

例如，函数 signum 如下：

```
signum.m

function outmat = signum(mat)
% signum imitates the sign function
% Format: signum(matrix)
```

```
[r c] = size(mat);
for i = 1:r
    for j = 1:c
        if mat(i, j) > 0
            outmat(i, j) = 1;
        elseif mat(i, j) == 0
            outmat(i, j) = 0;
        else
            outmat(i, j) = -1;
        end
    end
end
end
```

要测试此函数，我们将创建一个矩阵并将其传递给该函数。以下是使用此函数的示例：

```
>> mat = [0 4 -3; -1 0 2]
mat =
     0     4    -3
    -1     0     2

>> signum(mat)
ans =
     0     1    -1
    -1     0     1
```

仔细检查会发现，该函数完成的任务与内置 sign 函数相同！因此，在 MATLAB 中不需要像 signum 这样的函数。

## 快速问题！

确定以下函数完成什么任务：

```
xxx.m
function logresult = xxx(vec)
% QQ for you - what does this do?

logresult = logical(0);
i = 1;
while i <= length(vec) && logresult == 0
    if vec(i) ~= 0
        logresult = logical(1);
    end
    i = i + 1;
end
end
```

答案：该函数产生的输出与 any 函数相同。

