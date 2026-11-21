

此方法效率最高。

另一种方法是先为点创建结构体变量，然后将这些变量用作 struct 函数中的字段（而不是使用另一个 struct 函数）。

```
>> pointone = struct('x', 5, 'y', 11);
>> pointtwo = struct('x', 7, 'y', 9);
>> lineseg = struct('endpoint1', pointone,...
'endpoint2', pointtwo);
```

第三种方法（也是效率最低的方法）是一次构建一个字段来构建嵌套结构。由于这是一个结构中嵌套另一个结构的嵌套结构，这里必须使用两次点运算符才能访问实际的 x 和 y 坐标。

```
>> lineseg.endpoint1.x = 2;
>> lineseg.endpoint1.y = 4;
>> lineseg.endpoint2.x = 1;
>> lineseg.endpoint2.y = 6;
```

创建嵌套结构后，我们可以引用变量 lineseg 的不同部分。只需键入变量名，就只能显示它是一个包含两个字段（endpoint1 和 endpoint2）的结构，其中每个字段本身也是一个结构。

```
>> lineseg
lineseg =
endpoint1: [1x1 struct]
endpoint2: [1x1 struct]
```

键入其中一个嵌套结构的名称将显示该结构中的字段名和值：

```
>> lineseg.endpoint1
ans =
x: 2
y: 4
```

使用两次点运算符将引用单个坐标，如以下示例所示：

```
>> lineseg.endpoint1.x
ans =
2
```

## 快速问题！

我们如何编写一个名为 strpoint 的函数，返回包含 x 和 y 坐标的字符串 '(x,y)'？例如，它可以分别调用以创建两个端点的字符串，然后如下所示打印：

```
>> fprintf('The line segment consists of %s and %s\n'...
 strpoint(lineseg.endpoint1), ...
 strpoint(lineseg.endpoint2))
```

线段由 (2, 4) 和 (1, 6) 组成

## 答案

由于结构体的一个端点作为输入参数传递给函数，函数内部使用点运算符来引用 x 和 y 坐标。sprintf 函数用于创建返回的字符串。

```
function ptstr = strpoint(ptstruct)
% strpoint receives a struct containing x and y
% coordinates and returns a string '(x,y)'
% format: strpoint(structure with x and y fields)
ptstr = sprintf('(%d, %d)', ptstruct.x, ptstruct.y);
end
```

## 8.2.6 嵌套结构体向量

结合向量和嵌套结构，可以拥有一个结构体向量，其中某些字段本身也是结构体。下面是一个示例：一家公司为工业用途制造不同材料的圆柱体。有关它们的信息存储在程序的数据结构中。变量 cyls 是一个结构体向量，每个结构体都有 code、dimensions 和 weight 字段。dimensions 字段本身也是一个结构体，包含 rad 和 height 字段，分别表示每个圆柱体的半径和高度。

| code | cyls | dimensions | | weight |
| :---: | :---: | :---: | :---: | :---: |
| | | rad | height | |
| 1 | x | 3 | 6 | 7 |
| 2 | a | 4 | 2 | 5 |
| 3 | c | 3 | 6 | 9 |

以下是通过预分配初始化数据结构的示例：

```
>> clys(3) = struct('code', 'c', 'dimensions', ...
struct('rad', 3, 'height', 6), 'weight', 9);
>> clys(1) = struct('code', 'x', 'dimensions', ...
struct('rad', 3, 'height', 6), 'weight', 7);
>> clys(2) = struct('code', 'a', 'dimensions', ...
struct('rad', 4, 'height', 2), 'weight', 5);
```

此变量包含多个层级。例如：

- clys 是整个数据结构，是一个结构体向量
- clys(1) 是向量中的单个元素，是一个结构体
- clys(2).code 是结构体 clys(2) 中的 code 字段；它是一个字符
- clys(3).dimensions 是结构体 clys(3) 中的 dimensions 字段；它本身也是一个结构体
- clys(1).dimensions.rad 是结构体 clys(1).dimensions 中的 rad 字段；它是一个双精度数。

对于这些圆柱体，所需的计算之一可能是每个圆柱体的体积，定义为 \(\pi * r^2 * h\)，其中 r 是半径，h 是高度。以下函数 printcylvols 打印每个圆柱体的体积，并附带其代码以供识别。它调用一个子函数来计算每个体积。

```
printcylvols.m
function printcylvols(clys)
% printcylvols prints the volumes of each cylinder
% in a specialized structure
% Format: printcylvols(cylinder structure)
% It calls a subfunction to calculate each volume

for i = 1:length(clys)
    vol = cylvol(clys(i).dimensions);
    fprintf('Cylinder %c has a volume of %.1f in^3\n', ...
    clys(i).code, vol);
end
end

function cvol = cylvol(dims)
% cylvol calculates the volume of a cylinder
% Format: cylvol(dimensions struct w/ fields 'rad', 'height')
cvol = pi * dims.rad ^ 2 * dims.height;
end
```

以下是调用此函数的示例。

```
>> printcylvols(clys)
Cylinder x has a volume of 169.6 in^3
Cylinder a has a volume of 100.5 in^3
Cylinder c has a volume of 169.6 in^3
```

请注意，整个数据结构 cyls 被传递给函数。函数遍历每个元素，每个元素都是一个结构体。它为每个元素打印 code 字段，由 cyls(i).code 给出。要计算每个圆柱体的体积，只需要半径和高度，因此不必将整个结构体传递给子函数 cylvol（即 cyls(i)），而只需传递 dimensions 字段（cyls(i).dimensions）。然后函数将 dimensions 结构体作为输入参数接收，并使用点运算符引用其中的 rad 和 height 字段。

## 练习 8.5

修改函数 cylvol，以在计算体积的同时计算圆柱体的表面积（2 pi r^2 + 2 pi r h）。

## 探索其他有趣的功能

- 探索内置函数 cell2struct，它将元胞数组转换为结构体向量，以及 struct2cell，它将结构体转换为元胞数组。

- 查找在元胞数组和数值数组之间相互转换的函数。

- 探索 orderfields 函数。

- 元胞数组和结构体向量是 MATLAB 中通常使用的主要数据结构。但是，MATLAB 支持面向对象编程；因此，它具有内置类并允许你创建自己的类。使用类，你可以创建其他类型的数据结构（例如链表）。本书后续章节将在更复杂的绘图技术和图形用户界面编程的背景下介绍一些术语和概念（包括对象、句柄和回调函数）。例如，MATLAB 中有一个名为 Map 的类。使用它，你可以创建自己的 Map 对象，这本质上为你提供了一种替代的数组索引方式（例如，你可以使用字符串而不是 1、2、3 等索引）。

- 探索 deal 函数（它将值分配给变量）和 orderfields 函数，后者将结构体字段按字母顺序排列。

## 摘要

## 常见陷阱

- 混淆元胞数组中括号（元胞索引）与花括号（内容索引）的用法。

- 忘记使用括号索引向量或使用点运算符引用结构体的字段。

## 编程风格指南

- 当值为相同类型且在某种意义上代表同一事物时，使用数组。

- 当值在逻辑上相关但类型不同或不代表同一事物时，使用元胞数组或结构体。

- 存储不同长度的字符串时，使用元胞数组而非字符矩阵。

- 当希望遍历值或向量化代码时，使用元胞数组而非结构体。

- 当希望使用名称而不是索引来引用不同值时，使用结构体而非元胞数组。

| cell | iscellstr | isfield |
| --- | --- | --- |
| celldisp | struct | fieldnames |
| cellplot | rmfield | |
| cellstr | isstruct | |

| cell arrays { } |
| --- |
| 结构体的点运算符。 |

## 练习

- 1. 创建以下元胞数组：

>> ca = {'abc', 11, 3:2:9, zeros(2)}

使用 `reshape` 函数创建一个 2 x 2 矩阵。然后，编写一个引用该元胞数组最后一列的表达式。

- 2. 使用 `cell` 函数创建一个 2 x 2 元胞数组，然后在各个元素中放入值。然后，在中间插入一行，使元胞数组变为 3 x 2。

- 3. 创建一个行向量元胞数组来存储字符串 'xyz'、数字 33.3、向量 26 和逻辑表达式 'a' < 'c'。使用转置运算符将其变为列向量，并使用 `reshape` 将其变为 2 x 2 矩阵。使用 `celldisp` 显示所有元素。

- 4. 创建一个存储短语的元胞数组，例如：

- exclaimcell = {'Bravo', 'Fantastic job'};

随机选择一个短语进行打印。

