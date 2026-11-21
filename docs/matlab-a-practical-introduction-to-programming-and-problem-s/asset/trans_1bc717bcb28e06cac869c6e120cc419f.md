

## 13.5.1 顺序查找

顺序查找通过从开头开始逐个遍历向量元素来完成，以查找键。通常返回找到键所在元素的索引。例如，下面是一个函数，它会在向量中搜索键，如果未找到键则返回索引或值 0：

```
seqsearch.m

function index = seqsearch(vec, key)
% seqsearch performs an inefficient sequential search
% through a vector looking for a key; returns the index
% Format: seqsearch(vector, key)

len = length(vec);
index = 0;

for i = 1:len
    if vec(i) == key
        index = i;
    end
end
end
```

下面是调用此函数的两个示例：

```
>> values = [85 70 100 95 80 91];
>> key = 95;
>> seqsearch(values, key)
ans =
    4

>> seqsearch(values, 77)
ans =
    0
```

此示例假设键仅在向量的一个元素中找到。此外，虽然它可行，但不是非常高效的算法。如果向量很大，且键位于开头，它仍会遍历向量的其余部分。改进版本会在找到键或搜索完整个向量时停止循环。换句话说，使用 while 循环而不是 for 循环；条件包含两部分。

```
smartseqsearch.m

function index = smartseqsearch(vec, key)
% Smarter sequential search; searches a vector
% for a key but ends when it is found
% Format: smartseqsearch(vector, key)

len = length(vec);
index = 0;
i = 1;

while i < len && vec(i) ~= key
  i = i + 1;
end

if vec(i) == key
  index = i;
end
end
```

## 13.5.2 二分查找

二分查找假设向量已预先排序。该算法类似于在电话目录（按字母顺序排序）中查找姓名的方式。要查找键的值：

- 查看中间的元素：
  - 如果那是键，则已找到索引。
  - 如果不是键，则决定搜索此位置之前还是之后的元素，并调整搜索所在的值范围，然后重新开始此过程。

要实现此功能，我们将使用变量 low 和 high 来指定搜索的值范围。开始时，low 的值为 1，high 的值为向量的长度。变量 mid 将是 low 到 high 范围中间元素的索引。如果在 mid 未找到键，则有两种调整范围的方法。如果键小于 mid 处的值，则将 high 改为 mid - 1。如果键大于 mid 处的值，则将 low 改为 mid + 1。

示例是在向量中搜索键 91：

| 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|
| 70 | 80 | 85 | 91 | 95 | 100 |

下表显示此搜索算法每次迭代的情况。

| 迭代 | 低 | 高 | 中 | 是否找到 | 操作 |
|---|---|---|---|---|---|
| 1 | 1 | 6 | 3 | 否 | 将 low 移至 mid + 1 |
| 2 | 4 | 6 | 5 | 否 | 将 high 移至 mid - 1 |
| 3 | 4 | 4 | 4 | 是 | 完成！索引是 mid |

键在向量的第四个元素中找到。

另一个示例：搜索键 82。

| 迭代 | 低 | 高 | 中 | 是否找到 | 操作 |
|---|---|---|---|---|---|
| 1 | 1 | 6 | 3 | 否 | 将 high 移至 mid - 1 |
| 2 | 1 | 2 | 1 | 否 | 将 low 移至 mid + 1 |
| 3 | 2 | 2 | 2 | 否 | 将 low 移至 mid + 1 |
| 4 | 3 | 2 | 结束！ | | |

low 的值不能大于 high；这意味着键不在向量中。因此，算法会重复，直到找到键或 low > high，这意味着键不存在。

下面的函数实现了此二分查找算法。该函数接收两个参数：排序后的向量和一个键（或者，该函数也可以对向量进行排序）。low 和 high 的值初始化为向量中的第一个和最后一个索引。输出参数 outind 初始化为 0，即如果未找到键，函数将返回的值。函数会循环，直到 low 大于 high 或找到键为止。

### binsearch.m

```
function outind = binsearch( vec, key )
% binsearch searches through a sorted vector
%  looking for a key using a binary search
%  Format: binsearch( sorted vector, key )

low = 1;
high = length( vec );
outind = 0;

while low <= high && outind == 0
    mid = floor( (low + high) / 2 );
    if vec( mid ) == key
        outind = mid;
    elseif key < vec( mid )
        high = mid - 1;
    else
        low = mid + 1;
    end
end
end
```

下面是调用此函数的示例：

```
>> vec = round( rand( 1, 7 ) * 29 + 1 )
vec =
  2  11  25  1  5  7  6

>> svec = sort(vec)
svec =
 1  2  5  6  7 11 25

>> binsearch(svec, 4)
ans =
 0

>> binsearch(svec, 25)
ans =
 7

>> binsearch(svec, 5)
ans =
 3
```

二分查找也可以实现为递归函数。下面的递归函数实现了此二分查找算法。该函数接收四个参数：排序后的向量、要搜索的键，以及 low 和 high 的值（开始时分别为 1 和向量的长度）。如果键不在向量中，它将返回 0；否则返回找到的元素的索引。算法中的基本情况是 low > high，这意味着键不在向量中，或者已找到键。否则，一般情况是调整范围并再次调用二分查找函数。

```
recbinsearch.m

function outind = recbinsearch (vec, key, low, high)
% recbinsearch recursively searches through a vector
% for a key; uses a binary search function
% The min and max of the range are also passed
% Format: recbinsearch (vector, key, rangemin, rangemax)

mid = floor((low + high)/2);

if low > high
    outind = 0;
elseif vec(mid) == key
    outind = mid;
elseif key < vec(mid)
    outind = recbinsearch (vec, key, low, mid-1);
else
    outind = recbinsearch (vec, key, mid+1, high);
end
end
```

调用此函数的示例如下：

```
>> recbinsearch(svec, 5,1,length(svec))
ans =
 3

>> recbinsearch(svec, 25,1,length(svec))
ans =
7

>> recbinsearch(svec, 4,1,length(svec))
ans =
0
```

## 摘要

### 常见陷阱

- 忘记 max 和 min 仅返回最大值或最小值第一次出现的索引。
- 未意识到数据集中存在可能极大改变统计函数结果的异常值。
- 按字段对结构体向量进行排序时，忘记虽然排序算法中只比较相关字段，但必须交换整个结构体。
- 忘记在使用二分查找前必须先对数据集进行排序。

### 编程风格指南

- 在进行统计分析之前，从大型数据集中删除最大值和最小值，以处理异常值问题。
- 使用 sortrows 按字母顺序对存储在矩阵中的字符串进行排序；对于单元数组，可以使用 sort。
- 当需要根据多个不同字段按顺序遍历结构体向量时，基于这些字段创建索引向量可能比多次对结构体向量进行排序更高效。

| mean | union | ismember |
| var | intersect | issorted |
| std | unique | sort |
| mode | setdiff | sortrows |
| median | setxor | |

## 练习

- 1. 实验数据值存储在文件中。创建一个以矩阵形式包含随机值的文件用于测试。编写一个脚本来加载数据，然后确定文件中最大数和最小数之间的差值。

- 2. 数据集的 *范围* 是最大值与最小值之差。名为 *tensile.dat* 的数据文件存储了一些铝样品的抗拉强度。创建一个测试数据文件；读取抗拉强度并打印最小值、最大值和范围。

**注意**
该函数接收的不是向量；相反，所有值都是单独的参数。

- 3. 编写一个函数 *mymin*，它将接收任意数量的参数并返回最小值。例如，

```
>> mymin( 3, 6, 77, 2, 99)
ans =
2
```

- 4. 在弹珠制造厂，质量控制工程师从两条生产线中各随机选取八颗弹珠，并以毫米为单位测量每颗弹珠的直径。对于这里的每个数据集，使用内置函数确定均值、中位数、众数和标准差。

```
Prod. line A: 15.94 15.98 15.94 16.16 15.86 15.86 15.90 15.88
Prod. line B: 15.96 15.94 16.10 16.10 15.92 16.00 15.96 16.02
```

假设弹珠所需的直径为 16 mm。根据你得到的结果，哪条生产线在满足规格方面更好？*(提示：考虑均值和标准差。)*

- 5. 游泳池的化学平衡对游泳者的安全很重要。池水的 pH 值每天都在测量，结果存储在文件中。创建一个数据文件来模拟这些测量；数值应为 7 到 8 之间的随机数。从文件中读取 pH 值并计算 pH 值的均值和标准差。

- 6. 一批 500 欧姆电阻正在由质量工程师进行测试。名为 *testresist.dat* 的文件存储了一些已测量电阻的电阻值。电阻值在文件中每行存储一个。创建这种格式的数据文件。然后，加载信息并计算并打印电阻值的均值、中位数、众数和标准差。另外，计算有多少个电阻在 500 欧姆的 1% 范围内。

- 7. 编写一个函数 *calvals*，它将根据调用函数时使用的输出参数数量来计算向量的最大值、最小值和均值。以下是函数调用示例：

```
>> vec=[4 9 5 6 2 7 1 6 0];
>> [mmax, mmin, mmean]= calvals(vec)
mmax =
16
mmin =
0
mmean =
6
>> [mmax, mmin]= calvals(vec)
```

