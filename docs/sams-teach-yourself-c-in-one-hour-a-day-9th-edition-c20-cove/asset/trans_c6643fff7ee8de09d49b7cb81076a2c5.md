
以索引 0 处的元素作为起点，然后通过添加计算出的偏移量 *N*sizeof(element) 跳过 N 个元素，以到达包含第 (N + 1) 个元素的地址。C++ 编译器不会检查索引是否在数组的定义边界内。你可以尝试获取仅包含 10 个元素的数组中索引 1001 处的元素，但这样做会使你的程序的安全性和稳定性面临风险。确保数组不会越界访问的责任完全在于程序员。

### 警告

> 访问数组越界会导致不可预测的行为。在许多情况下，这会导致程序崩溃。应不惜一切代价避免数组越界访问。

### 输入

### 清单 4.1 声明整型数组并访问其元素

```
0: #include <iostream>
1:
2: using namespace std;
3:
4: int main ()
5: {
6:   int myNumbers[5] = {34, 56, -21, 5002, 365};
7:
8:   cout << "First element at index 0: " << myNumbers [0] << endl;
9:   cout << "Second element at index 1: " << myNumbers [1] << endl;
10: cout << "Third element at index 2: " << myNumbers [2] << endl;
11: cout << "Fourth element at index 3: " << myNumbers [3] << endl;
12: cout << "Fifth element at index 4: " << myNumbers [4] << endl;
13:
14:   return 0;
15: }
```

### 输出

索引 0 处的第一个元素：34
索引 1 处的第二个元素：56
索引 2 处的第三个元素：-21
索引 3 处的第四个元素：5002
索引 4 处的第五个元素：365

### 分析

第 6 行声明了一个包含五个整数的数组，并为每个元素指定了初始值。随后的行只是使用 cout 和带有适当索引的数组变量 myNumbers 来显示这些整数。

### 注意

> 为了让你熟悉用于访问数组中元素的基于零的索引概念，我们从清单 4.1 及以后的代码行开始编号，第一行编号为 Line 0。

## 修改数组中存储的数据

在清单 4.1 中，你没有将用户定义的数据输入到数组中。将整数赋值给该数组中元素的语法，与将整数值赋值给整型变量的语法非常相似。

例如，你可以这样将值 2016 赋给一个整数：

```
int thisYear;
thisYear = 2016;
```

将值 2016 赋给数组中的第四个元素，如下所示：

```
myNumbers[3] = 2016; // Assign 2016 to the fourth element
```

### 输入

### 清单 4.2 为数组中的元素赋值

```
0: #include <iostream>
1: using namespace std;
2: constexpr int Square(int number) { return number*number; }
3:
4: int main()
5: {
6:     const int ARRAY_LENGTH = 5;
7:
8:     // Array of 5 integers, initialized to 5 values
9:     int myNumbers[ARRAY_LENGTH] = {5, 10, 0, -101, 20};
10:
11:     // Using a constexpr for array of 5*5=25 integers
12:     int moreNumbers[Square(ARRAY_LENGTH)];
13: cout << "Enter index of the element to be changed: ";
14: int elementIndex = 0;
15: cin >> elementIndex;
16:
17: cout << "Enter new value: ";
18: int newValue = 0;
19: cin >> newValue;
20:
21: myNumbers[elementIndex] = newValue;
22: moreNumbers[elementIndex] = newValue;
23:
24: cout << "Element " << elementIndex << " in array myNumbers is: ";
25: cout << myNumbers[elementIndex] << endl;
26:
27: cout << "Element " << elementIndex << " in array moreNumbers is: ";
28: cout << moreNumbers[elementIndex] << endl;
29:
30: return 0;
31:
32: }
```

### 输出

要更改的元素索引：3
新值：101
数组 myNumbers 中索引 3 处的元素是：101
数组 moreNumbers 中索引 3 处的元素是：101

### 分析

数组的长度需要是一个常量整数。因此，可以在第 9 行使用的常量 `ARRAY_LENGTH` 或第 12 行使用的常量表达式 `Square()` 中指定它。因此，数组 `myNumbers` 被声明为长度为 5 的元素，数组 `moreNumbers` 被声明为长度为 25 的元素。第 14-20 行要求用户输入要修改的数组元素的索引以及要存储在该索引处的新值。第 22 和 23 行演示了在给定索引的情况下如何修改数组中的特定元素。第 26-29 行演示了在给定索引的情况下如何访问数组中的元素。请注意，修改索引 3 处的元素实际上修改了数组中的第四个元素，因为索引是基于零的实体。你需要习惯这一点。

### 注意

许多初学者 C++ 程序员会将五个整数的数组中的第五个值赋给索引 5。这超出了数组的边界，因为编译后的代码尝试访问数组中的第六个元素，而该元素超出了数组的定义边界。

这种错误称为栅栏柱错误。之所以这样命名，是因为建造栅栏所需的柱子数量始终比栅栏的段数多一个。

### 警告

清单 4.2 中缺少一些根本性的东西：它没有检查用户输入的索引是否在数组的边界内。程序实际上应该验证 elementIndex 是否在 myNumbers 数组的 0 到 4 之间，以及在 moreNumbers 数组的 0 到 24 之间，并拒绝所有其他输入。缺少此检查会允许用户潜在地访问数组边界之外的值。此类输入可能会导致应用程序——在最坏的情况下，甚至系统——崩溃。

第 6 课“控制程序流程”中将解释如何执行此类检查。

## 使用循环访问数组元素

按串行顺序使用数组及其元素时，应使用循环来访问它们（换句话说，进行迭代）。请参阅第 6 课，特别是清单 6.10，以快速了解如何使用 for 循环高效地插入或访问数组中的元素。

| 应做 | 避免 |
| :--- | :--- |
| 请记住，数组中的第一个元素在索引 0 处访问。 | 切勿在包含 N 个元素的数组中使用索引 N 访问第 N 个元素。请使用索引 (N - 1)。 |
| 始终确保在数组的定义边界内使用数组。 | |

## 多维数组

迄今为止我们看到的数组就像书架上的书一样。较长的书架可以放更多书，较短的书架放的书较少。书架的长度是定义书架容量的唯一维度，因此它是一维的。那么，如果我们使用数组来建模一组太阳能电池板，如图 4.3 所示，会怎样呢？与书架不同，太阳能电池板在两个维度上扩展：长度和宽度。

![](img/bfe1e10d2bf69f8a8d1489d0304183e2_88_0.png)

图 4.3 屋顶上的一组太阳能电池板。

如图 4.3 所示，六块太阳能电池板按两行三列的二维排列放置。从一个角度来看，你可以将此排列视为一个包含三个元素的数组，每个元素本身又是一个包含三块面板的数组——换句话说，是一个数组的数组。你可以使用 C++ 来建模二维数组，但不局限于仅两个维度。根据你的需求和应用程序的性质，你还可以在内存中建模多维数组。

### 声明和初始化多维数组

C++ 允许你通过指定要在每个维度中保留的元素数量来声明多维数组。因此，表示图 4.3 中太阳能电池板的二维整型数组为

```
int solarPanels[2][3];
```

请注意，在图 4.3 中，太阳能阵列中的六块面板每块都分配了从 0 到 5 的 ID。如果按相同顺序初始化整型数组，它将如下所示：

```
int solarPanels[2][3] = {{0, 1, 2}, {3, 4, 5}};
```

如你所见，使用的初始化语法实际上类似于初始化两个一维数组的语法。包含三行三列的数组将如下所示：

```
int threeRowsThreeColumns[3][3] = {{-501, 206, 2016}, {989, 101, 206}, {3
