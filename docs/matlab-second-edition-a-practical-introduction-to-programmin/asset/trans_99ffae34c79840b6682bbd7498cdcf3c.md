

## 快速问题！—续

```
matcolsum.m
function outsum = matcolsum(mat)
% matcolsum finds the sum of every column in a matrix
% Returns a vector of the column sums
% Format: matcolsum(matrix)
[row col] = size(mat);

% Preallocate the vector to the number of columns
outsum = zeros(1,col);

% Every column is being summed so the outer loop
% has to be over the columns
for i = 1:col
    % Initialize the running sum to 0 for every column
    runsum = 0;
    for j = 1:row
        runsum = runsum + mat(j,i);
    end
    outsum(i) = runsum;
end
```

请注意，输出参数将是一个行向量，其列数与输入参数矩阵相同。另外，由于该函数正在为每一列计算总和，runsum 变量必须在每一列初始化为 0，因此它在外层循环中初始化。

```
>> matcolsum(mat)
ans =
   5   9  12
```

当然，MATLAB 中内置的 sum 函数也能完成同样的事情，正如我们之前所见。

```
>> mat = [3:5; 2 5 7]
mat =
   3   4   5
   2   5   7
```

## 练习 4.6

修改函数 matcolsum。创建一个函数 matrowsum，用于计算并返回所有行总和的向量，而不是列总和。例如，调用它并传递 mat 变量将产生以下结果：

```
>> matrowsum(mat)
ans =
   12   14
```

请注意，由于内置的 sum 函数对每一列求和，使用 sum 查找每一行总和的一种方法是转置矩阵，如下所示：

```
>> sum(mat')
ans =
12   14
```

对于矩阵，cumsum 函数返回一个矩阵，该矩阵由矩阵参数的第一行组成，然后是第一行和第二行的值的总和（对于具有两行的矩阵）。

```
>> cumsum(mat)
ans =
3   4   5
5   9   12
```

min 和 max 函数也按列操作；这些函数查找每一列中的最小值或最大值。

```
>> mat
mat =
3   4   5
2   5   7
```

```
>> max(mat)
ans =
3   5   7
```

## 4.2.2 组合嵌套 for 循环和 if 语句

嵌套循环内部的语句可以是任何有效语句，包括任何选择语句。例如，循环中的动作或动作的一部分可以是 if 或 if-else 语句。

例如，假设有一个名为 datavals.dat 的文件，其中包含实验记录的结果。但是，有些被错误地记录了。这些数字都应该是正数。下面的脚本从该文件读取数据到矩阵中。它打印每一行中仅正数的总和。我们假设文件包含整数，但不假设文件中有多少行，也不假设每行有多少个数字。

```
sumonlypos.m
% Sums only positive numbers from file
% Reads from the file into a matrix and then
% calculates and prints the sum of only the
% positive numbers from each row
load datavals.dat;
[r c] = size(datavals);
for i = 1:r
    sumrow = 0;
    for j = 1:c
        if datavals(i,j) >= 0
            sumrow = sumrow + datavals(i,j);
        end
    end
    fprintf('The sum for row %d is %d\n',i,sumrow)
end
```

例如，如果文件包含：

```
33  -11   2
 4    5   9
22    5  -7
 2   11   3
```

程序的输出将如下所示：

```
>> sumrowpos
The sum for row 1 is 35
The sum for row 2 is 18
The sum for row 3 is 27
The sum for row 4 is 16
```

文件被加载，数据存储在矩阵变量中。脚本查找矩阵的维度，然后使用嵌套循环遍历矩阵中的所有元素；外层循环遍历行，内层循环遍历列。对于每个元素，if-else 语句确定该元素是否为正数。它只将正值添加到行总和中。由于每一行都找到了总和，sumrow 变量在每一行初始化为 0，即在外层循环内部。

## 快速问题！

在这个示例中，如果循环顺序颠倒，即外层循环遍历列，内层循环遍历行，会有影响吗？

答案：是的，因为我们想要每一行的总和，所以外层循环必须遍历行。

## 练习 4.7

编写一个函数 mymatmin，用于查找矩阵参数中每一列的最小值，并返回列最小值的向量。调用该函数的示例如下。

```
>> mat = round(rand(3,4)*19+1)
mat =
   15   19   17    5
    6   14   13   13
    9    5    3   13
>> mymatmin(mat)
ans =
    6    5    3    5
```

## 快速问题！

练习 4.7 中的函数 mymatmin 对于向量参数也适用吗？答案：是的，应该适用，因为向量只是矩阵的一个子集。在这种情况下，循环动作之一只会执行一次（如果是行向量则针对行，如果是列向量则针对列）。

## 4.3 WHILE 循环

while 语句用作 MATLAB 中的条件循环；当事先不知道动作将重复多少次时，它用于重复执行一个动作。while 语句的一般形式是：

```
while condition
  action
end
```

动作（由任意数量的语句组成）会在条件为真时一直执行。

其工作原理是：首先计算条件。如果逻辑上为真，则执行动作。因此，一开始，while 语句就像 if 语句一样。然而，此时会再次计算条件。如果它仍然为真，则再次执行动作。然后，条件再次被计算。如果它仍然为真，则再次执行动作。然后，条件……最终，这必须停止！最终，动作中的某些内容必须改变条件中的某些内容，使其变为假。条件必须最终变为假，以避免无限循环。（如果发生这种情况，Ctrl-C 将退出循环。）

作为条件循环的示例，我们将编写一个函数，用于查找大于输入参数 high 的第一个阶乘。之前，我们编写了一个函数来计算特定的阶乘。例如，要计算 5!，我们计算了乘积 1 * 2 * 3 * 4 * 5。在那种情况下，使用了 for 循环，因为已知循环将重复五次。现在，我们不知道循环将重复多少次。

基本算法是有两个变量，一个遍历值 1、2、3 等等，另一个存储每个步骤中迭代器的阶乘。我们从 1 和 1 的阶乘（即 1）开始。然后，我们检查阶乘。如果它不大于 high，迭代器变量将递增到 2，并找到其阶乘（2）。如果这仍然不大于 high，迭代器将递增到 3，函数将找到其阶乘（6）。这会持续下去，直到我们得到第一个大于 high 的阶乘。

因此，递增变量并查找其阶乘的过程会重复，直到得到第一个大于 high 的值。这是使用 while 循环实现的：

```
factgthigh.m
function facgt = factgthigh(high)
% factgthigh returns the first factorial > input
% Format: factgthigh(InputInteger)

i=0;
fac=1;
while fac <= high
    i=i+1;
    fac = fac * i;
end
facgt = fac;
end
```

调用该函数并将 5000 传递给输入参数 high 的示例如下：

```
>> factgthigh(5000)
ans =
   5040
```

迭代器变量 i 初始化为 0，运行乘积变量 fac（将存储每个 i 值的阶乘）初始化为 1。第一次执行 while 循环时，条件为真：1 小于或等于 5000。因此，执行循环的动作，即将 i 递增到 1，fac 变为 1（1 * 1）。

执行循环动作后，条件再次被计算。由于它仍然为真，因此执行动作：i 递增到 2，fac 得到值 2（1 * 2）。值 2 仍然 <=5000，因此动作将再次执行：i 递增到 3，fac 得到值 6（2 * 3）。这会持续下去，直到找到第一个大于 5000 的 fac 值。一旦 fac 达到这个值，条件将为假，while 循环将结束。此时，阶乘被赋给输出参数，从而返回该值。

