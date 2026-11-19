
## 7.2 数组基础

数组用于存储相同类型的多个值。数组中的元素可以通过索引访问。

数组用于存储一组数据，但通常将数组视为同一类型变量的集合更有用。不必声明 number0、number1、... 和 number99 等单独变量，而是声明一个名为 numbers 的数组，并使用 numbers[0]、numbers[1]、... 和 numbers[99] 来表示单个变量。本节介绍如何声明数组以及如何使用索引访问数组元素。

### 7.2.1 声明数组

要声明数组，需要使用以下语法指定其元素类型和大小：

```
elementType arrayName[SIZE];
```

elementType 可以是任何数据类型，数组中所有元素将具有相同的数据类型。SIZE（称为数组大小说明符）必须是一个计算结果为大于零的常量整数的表达式。例如，以下语句声明一个包含 10 个 double 元素的数组：

```
double myList[10];
```

编译器为数组 myList 分配 10 个 double 元素的空间。声明数组时，其元素会被赋予任意值。要赋值，我们使用以下语法：

```
arrayName[index] = value;
```

例如，以下代码初始化数组：

```
myList[0] = 5.6;
myList[1] = 4.5;
myList[2] = 3.3;
myList[3] = 13.2;
myList[4] = 4.0;
myList[5] = 34.33;
myList[6] = 34.0;
myList[7] = 45.45;
myList[8] = 99.993;
myList[9] = 111.23;
```

数组如图 7.1 所示。

> **注意**
> 在标准 C++ 中，用于声明数组的数组大小必须是常量表达式。例如，以下代码是非法的：
> ```
> int size = 4;
> double myList[size]; // Wrong
> ```
> 但如果 SIZE 是常量，则没问题，如下所示：
> ```
> const int SIZE = 4;
> double myList[SIZE]; // Correct
> ```

一起声明

**提示**
如果数组具有相同的元素类型，可以一起声明，如下所示：
elementType arrayName1[size1], arrayName2[size2], ..., arrayNameN[sizeN];
数组之间用逗号分隔。例如，
double list1[10], list2[25];

数组索引
从 0 开始

### 7.2.2 访问数组元素

数组元素通过整数索引访问。数组索引从 0 开始；也就是说，它们从 0 运行到 arraySize-1。第一个元素的索引为 0，第二个元素的索引为 1，依此类推。在图 7.1 的示例中，myList 包含 10 个 double 值，索引范围为 0 到 9。

数组中的每个元素使用以下语法表示：

```
arrayName[index];
```

例如，myList[9] 表示数组 myList 中的最后一个元素。请注意，大小说明符在声明数组时用于指示元素的数量。数组索引用于访问数组中的特定元素。

数组中的每个元素，通过其索引访问时，可以像普通变量一样使用。例如，以下代码将 myList[0] 和 myList[1] 中的值相加并赋给 myList[2]。

```
myList[2] = myList[0] + myList[1];
```

以下代码将 myList[0] 增加 1：

```
myList[0]++;
```

以下代码调用 max 函数以返回 myList[1] 和 myList[2] 之间较大的数：

```
cout << max(myList[1], myList[2]) << endl;
```

以下循环将 0 赋给 myList[0]，将 1 赋给 myList[1]，...，将 9 赋给 myList[9]：

```
for (int i = 0; i < 10; i++)
{
    myList[i] = i;
}
```

**警告**
使用超出边界的索引访问数组元素（例如 myList[-1] 和 myList[10]）会导致越界错误。越界是一个严重错误。不幸的是，C++ 编译器不会报告它。请小心确保数组索引在范围内。

越界错误

### 7.2.3 数组初始化器

C++ 有一种简写表示法，称为数组初始化器，它在单个语句中声明并初始化数组，使用以下语法：
数组初始化器

```
elementType arrayName[arraySize] = {value0, value1, ..., valuek};
```

例如，

```
double myList[4] = {1.9, 2.9, 3.4, 3.5};
```

此语句声明并初始化包含四个元素的数组 myList，使其等同于以下所示的语句：

```
double myList[4];
myList[0] = 1.9;
myList[1] = 2.9;
myList[2] = 3.4;
myList[3] = 3.5;
```

**警告**
使用数组初始化器时，必须在一个语句中声明并初始化数组。拆分它会导致语法错误。因此，下一条语句是错误的：

double myList[4];
myList = {1.9, 2.9, 3.4, 3.5};

**注意**
C++ 允许在使用初始化器声明和创建数组时省略数组大小。例如，以下声明是正确的：

double myList[] = {1.9, 2.9, 3.4, 3.5};

编译器会自动计算数组中有多少个元素。
隐式大小

**注意**
C++ 允许初始化数组的一部分，例如，以下语句将值 1.9 和 2.9 分配给数组的前两个元素。其他两个元素将被设置为零。

double myList[4] = {1.9, 2.9};

请注意，如果声明了数组但未初始化，则其所有元素都将包含“垃圾值”，这与所有其他局部变量一样。
部分初始化

### 7.2.4 处理数组

处理数组元素时，您通常会使用 for 循环，原因如下：

- 数组中的所有元素都是相同类型。它们使用循环以相同的方式均匀处理。
- 由于数组的大小是已知的，因此使用 for 循环很自然。

假设数组声明如下：

```
const int ARRAY_SIZE = 10;
double myList[ARRAY_SIZE];
```

以下是处理数组的 10 个示例：

- 1. 使用输入值初始化数组：以下循环使用用户输入值初始化数组 myList：
  
  ```
  cout << "Enter " << ARRAY_SIZE << " values: ";
  for (int i = 0; i < ARRAY_SIZE; i++)
     cin >> myList[i];
  ```

- 2. 使用随机值初始化数组：以下循环使用 0 到 99 之间的随机值初始化数组 myList：
  
  ```
  for (int i = 0; i < ARRAY_SIZE; i++)
  {
     myList[i] = rand() % 100;
  }
  ```

- 3. 打印数组：要打印数组，必须打印其中的每个元素，使用类似以下的循环：
  
  ```
  for (int i = 0; i < ARRAY_SIZE; i++)
     cout << myList[i] << " ";
  ```

- 4. 复制数组：假设您有两个数组 list 和 myList。您可以使用类似以下的语法将 myList 复制到 list 吗？
  
  ```
  list = myList;
  ```
  
  在 C++ 中不允许这样做。您必须按如下方式将一个数组中的单个元素复制到另一个数组：
  
  ```
  for (int i = 0; i < ARRAY_SIZE; i++)
  {
     list[i] = myList[i];
  }
  ```

- 5. 求和所有元素：使用名为 total 的变量存储总和。最初，total 为 0。使用类似以下的循环将数组中的每个元素添加到 total：
  
  ```
  double total = 0;
  for (int i = 0; i < ARRAY_SIZE; i++)
  {
     total += myList[i];
  }
  ```

- 6. 查找最大元素：使用名为 max 的变量存储最大元素。最初，max 是 myList[0]。要查找数组 myList 中的最大元素，请将其中的每个元素与 max 进行比较，如果元素大于 max，则更新 max。

```
double max = myList[0];
for (int i = 1; i < ARRAY_SIZE; i++)
{
    if (myList[i] > max) max = myList[i];
}
```

- 7. 查找最大元素的最小索引：通常需要定位数组中的最大元素。如果数组中有多个具有相同最大值的元素，请找到此类元素的最小索引。假设数组 myList 为 {1, 5, 3, 4, 5}。因此，最大元素是 5，5 的最小索引是 1。使用名为 max 的变量存储最大元素，使用名为 indexOfMax 的变量表示最大元素的索引。最初 max 是 myList[0]，indexOfMax 是 0。将 myList 中的每个元素与 max 进行比较。如果元素大于 max，则更新 max 和 indexOfMax。

```
double max = myList[0];
int indexOfMax = 0;
for (int i = 1; i < ARRAY_SIZE; i++)
{
    if (myList[i] > max)
    {
        max = myList[i];
        indexOfMax = i;
    }
}
```

如果将 (myList[j] > max) 替换为 (myList[j] >= max)，会有什么后果？

- 8. 随机洗牌：在许多应用程序中，您需要随机重新排序数组中的元素。这称为洗牌。要实现此目的，对于每个元素 myList[i]，随机生成一个索引 j 并交换 myList[i] 与 myList[j]，如下所示：

```
srand(time(0));
for (int i = ARRAY_SIZE - 1; i > 0; i--)
{
    // Generate an index j randomly with 0 <= j <= i
    int j = rand() % (i + 1);
    // Swap myList[i] with myList[j]
    double temp = myList[i];
    myList[i] = myList[j];
    myList[j] = temp;
}
```

![](img/a3e51f581794c1a71fc8822a36605679_295_0.png)

- 9. 移动元素：有时您需要将元素向左或向右移动。例如，您可以将元素向左移动一位，并用第一个元素填充最后一个元素：

```
double temp = myList[0]; // Retain the first element
// Shift elements left
for (int i = 1; i < ARRAY_SIZE; i++)
{
    myList[i - 1] = myList[i];
}
// Move the first element to fill in the last position
myList[ARRAY_SIZE - 1] = temp;
```

![](img/a3e51f581794c1a71fc8822a36605679_295_1.png)
