
这里是一个实现该算法的函数：

```
function indexvec = createind(vec)
% createind returns an index vector for the
% input vector in ascending order
% Format: createind(inputvector)
% Initialize the index vector
len = length(vec);
indexvec = 1:len;

for i = 1:len-1
    indlow = i;
    for j=i+1:len
        % Compare values in the original vector
        if vec(indexvec(j)) < vec(indexvec(indlow))
            indlow = j;
        end
    end
    % Exchange elements in the index vector
    temp = indexvec(i);
    indexvec(i) = indexvec(indlow);
    indexvec(indlow) = temp;
end
end
```

例如，对于刚才给出的成绩向量：

```
>>> clear grade_index

>>> grade_index = createind(grades)
grade_index =
     2     5     1     6     4     3

>>> grades(grade_index)
ans =
    70    80    85    91    95   100
```

### 12.4.1 向量结构体的索引

通常，当数据结构是结构体向量时，需要按不同字段顺序遍历向量。例如，对于先前定义的 _软件包_ 向量，可能需要按 _成本_ 或 _价格_ 字段顺序进行遍历。

与根据这些字段对整个结构体向量进行排序相比，根据这些字段对向量进行索引可能更高效；例如，可以基于 _成本_ 创建一个索引向量，并基于 _价格_ 创建另一个。

| 编号 | 成本 | 价格 | 代码 |
|---|---|---|---|
| 123 | 19.99 | 39.95 | g |
| 456 | 5.99 | 49.99 | l |
| 587 | 11.11 | 33.33 | w |

| | |
|---|---|
| 1 | 2 |
| 2 | 3 |
| 3 | 1 |

| | |
|---|---|
| 1 | 3 |
| 2 | 1 |
| 3 | 2 |

这些索引向量将如以前一样创建，通过比较字段，但交换整个结构体。一旦创建了索引向量，就可以用它们以所需顺序遍历软件包向量。例如，用于打印软件包信息的函数已被修改，除了结构体向量外，还传递索引向量，并且函数使用该索引向量进行迭代。

```
printpackind.m
function printpackind(packstruct, indvec)
% printpackind prints a table showing all
% values from a vector of packages structures
% using an index vector for the order
% Format: printpackind(vector of packages, index vector)
fprintf('Item # Cost Price Code\n')
no_packs = length(packstruct);
for i = 1:no_packs
    fprintf('%5d %6.2f %6.2f %3c\n', ...
    packstruct(indvec(i)).item_no, ...
    packstruct(indvec(i)).cost, ...
    packstruct(indvec(i)).price, ...
    packstruct(indvec(i)).code)
end
end
```

```
>> printpackind(packages, cost_ind)
Item # Cost Price Code
456 5.99 49.99 l
587 11.11 33.33 w
123 19.99 39.95 g
>> printpackind(packages, price_ind)
Item # Cost Price Code
587 11.11 33.33 w
123 19.99 39.95 g
456 5.99 49.99 l
```

## 实践 12.4

修改函数 createind 以创建 cost_ind 索引向量。

## 12.5 搜索

搜索意味着在列表或向量中查找一个值（键）。我们已经看到 MATLAB 有一个名为 find 的函数，它将返回数组中满足条件的索引。为了考察编程方法，本节将考察两种搜索算法：

- 顺序搜索
- 二分搜索

### 12.5.1 顺序搜索

顺序搜索通过从开头开始逐个循环遍历向量元素来查找键。通常，返回找到键的元素的索引。例如，这里有一个函数，它会在向量中搜索键，如果找到键则返回索引，如果未找到则返回值 0：

```
function index = seqsearch(vec, key)
% seqsearch performs an inefficient sequential search
% through a vector looking for a key; returns the
% index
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

以下是调用此函数的两个示例：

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

此示例假设键仅在向量的一个元素中找到。此外，虽然它可行，但不是一个非常高效的算法。如果向量很大，且键在开头处找到，它仍会遍历向量的其余部分。改进版本会一直循环直到找到键或搜索完整个向量。换句话说，使用 **while** 循环而不是 **for** 循环；条件有两个部分。

```
smartseqsearch.m

function index = smartseqsearch(vec, key)
% Smarter sequential search: searches a vector
% for a key that ends when it is found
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

### 12.5.2 二分搜索

**二分搜索**假设向量已预先排序。该算法类似于在电话簿（按字母顺序排序）中查找姓名的方式。要查找键的值：

- 查看中间元素：
  - 如果那是键，则已找到索引
  - 如果不是键，则决定是搜索该位置之前还是之后的元素，并调整搜索所在的值范围，重新开始此过程。

要实现此功能，我们将使用变量 **low** 和 **high** 来指定搜索的值范围。开始时，**low** 的值为 1，**high** 的值为向量的长度。变量 **mid** 将是 **low** 到 **high** 范围中间元素的索引。如果在 **mid** 处未找到键，则有两种调整范围的可能方法。如果键小于 **mid** 处的值，则将 **high** 改为 **mid - 1**。如果键大于 **mid** 处的值，则将 **low** 改为 **mid + 1**。

一个示例是在向量中搜索键 91：

| 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|
| 70 | 80 | 85 | 91 | 95 | 100 |

下表显示了此搜索算法每次迭代中将发生的情况。

| 迭代 | 低 | 高 | 中 | 找到？ | 操作 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 1 | 6 | 3 | 否 | 将 low 移动到 mid + 1 |
| 2 | 4 | 6 | 5 | 否 | 将 high 移动到 mid - 1 |
| 3 | 4 | 4 | 4 | 是 | 完成！索引是 mid |

键在向量的第四个元素中找到了。

另一个示例：搜索键 82。

| 迭代 | 低 | 高 | 中 | 找到？ | 操作 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 1 | 6 | 3 | 否 | 将 high 移动到 mid - 1 |
| 2 | 1 | 2 | 1 | 否 | 将 low 移动到 mid + 1 |
| 3 | 2 | 2 | 2 | 否 | 将 low 移动到 mid + 1 |
| 4 | 3 | 2 | | | 结束！ |

low 的值不能大于 high；这意味着键不在向量中。因此，算法会重复，直到找到键或直到 low > high，这意味着键不存在。

以下函数实现了此二分搜索算法。该函数接收两个参数：排序后的向量和一个键（或者，该函数也可以对向量进行排序）。low 和 high 的值初始化为向量中的第一个和最后一个索引。输出参数 outind 初始化为 0，这是如果未找到键函数将返回的值。函数会循环，直到 low 大于 high 或找到键为止。

```
binsearch.m

function outind = binsearch(vec, key)
% binsearch searches through a sorted vector
% looking for a key using a binary search
% Format: binsearch(sorted vector, key)

low = 1;
high = length(vec);
outind = 0;

while low < high && outind == 0
    mid = floor((low + high)/2);
    if vec(mid) == key
        outind = mid;
    elseif key < vec(mid)
        high = mid - 1;
    else
        low = mid + 1;
    end
end

end
```
