

| 表达式 | 值 |
|---|---|
| oldValues[0] | 10（oldValues 中第 0 个元素的内容） |
| oldValues[1] | 100（oldValues 中第 1 个元素的内容） |
| oldValues[2] | 200（oldValues 中第 2 个元素的内容） |
| oldValues[3] | 300（oldValues 中第 3 个元素的内容） |
| newValues | 8012（newValues 的内存地址） |
| oldValues | 8024（oldValues 的内存地址） |

因为没有方括号和下标的数组名代表数组的起始内存地址，下面的语句

```
newValues = oldValues;
```

会被 C++ 解释为

```
8012 = 8024;
```

该语句无法工作，因为你不能更改数组的起始内存地址。

## 打印数组的内容

假设我们有以下数组定义：

```
const int SIZE = 5;
int array[SIZE] = {10, 20, 30, 40, 50};
```

你现在知道，数组名被视为数组的起始内存地址。这解释了为什么不能使用以下语句来显示数组的内容：

```
cout << array << endl; //Wrong!
```

当此语句执行时，cout 将显示数组的内存地址，而不是数组的内容。你必须使用循环来显示数组中每个元素的内容，如下所示。

```
for (int count = 0; count < SIZE; count++)
    cout << array[count] << endl;
```

## 对数值数组中的值求和

要对数组中的值求和，必须使用带有累加器变量的循环。循环将每个数组元素的值加到累加器中。例如，假设程序中出现以下语句，并且值已存储在 units 数组中：

```
const int NUM_UNITS = 24;
int units[NUM_UNITS];
```

以下循环将数组中每个元素的值加到 total 变量中。代码执行完毕后，total 将包含 units 数组元素的总和。

```
int total = 0; // Initialize accumulator
for (int count = 0; count < NUM_UNITS; count++)
    total += units[count];
```

> 注意：代码段中的第一条语句将 total 设置为 0。回顾第 5 章，累加器变量在用于保持运行总计之前必须设置为 0，否则总和将不正确。

## 获取数值数组中值的平均值

计算数组中所有值的平均值的第一步是对值求和。第二步是用总和除以数组中的元素个数。假设程序中出现以下语句，并且值已存储在 scores 数组中。

```
const int NUM_SCORES = 10;
double scores[NUM_SCORES];
```

以下代码计算 scores 数组中值的平均值。代码完成后，平均值将存储在 average 变量中。

```
double total = 0; // Initialize accumulator
double average; // Will hold the average
for (int count = 0; count < NUM_SCORES; count++)
    total += scores[count];
average = total / NUM_SCORES;
```

请注意，最后一条语句（用 total 除以 numScores）不在循环内。该语句应仅在循环完成其迭代后执行一次。

## 查找数值数组中的最高值和最低值

查找数组中最高值和最低值的算法非常相似。首先，让我们看看查找数组中最高值的代码。假设程序中存在以下代码，并且值已存储在数组中。

```
const int SIZE = 50;
int numbers[SIZE];
```

查找数组中最高值的代码如下。

```
int count;
int highest;

highest = numbers[0];
for (count = 1; count < SIZE; count++)
{
    if (numbers[count] > highest)
        highest = numbers[count];
}
```

首先，我们将第一个数组元素的值复制到变量 highest 中。然后，循环将从下标 1 开始的所有其余数组元素与 highest 中的值进行比较。每次在数组中找到大于 highest 的值时，就会将该值复制到 highest。当循环结束时，highest 将包含数组中的最高值。

以下代码查找数组中的最低值。如你所见，它与查找最高值的代码几乎相同。

```
int count;
int lowest;

lowest = numbers[0];
for (count = 1; count < SIZE; count++)
{
    if (numbers[count] < lowest)
        lowest = numbers[count];
}
```

当循环结束时，lowest 将包含数组中的最低值。

## 部分填充的数组

有时你需要将一系列项目存储在数组中，但不知道项目的数量。因此，你不知道数组所需的确切元素数量。一种解决方案是使数组足够大，以容纳可能的最大项目数量。然而，这可能会导致另一个问题。如果存储在数组中的实际项目数少于元素数量，则数组将仅部分填充。处理部分填充的数组时，你只能处理包含有效数据项的元素。

部分填充的数组通常与一个伴随的整数变量一起使用，该变量保存存储在数组中的项目数量。例如，假设程序使用以下代码创建一个包含 100 个元素的数组，以及一个名为 count 的 int 变量，用于保存存储在数组中的项目数量：

```
const int SIZE = 100;
int array[SIZE];
int count = 0;
```

每次向数组添加项目时，都必须递增 count。以下代码演示了这一点

```
int number;
cout << "Enter a number or -1 to quit: ";
cin >> number;
while (number != -1 && count < SIZE)
{
    count++;
    array[count - 1] = number;
    cout << "Enter a number or -1 to quit: ";
    cin >> number;
}
```

这个由哨兵控制的循环的每次迭代都允许用户输入要存储在数组中的数字，或输入 -1 以退出。count 变量被递增，然后用于计算数组中下一个可用元素的下标。当用户输入 -1，或 count 超过 99 时，循环停止。以下代码显示数组中的所有有效项目。

```
for (int index = 0; index < count; index++)
    cout << array[index] << endl;
```

请注意，此代码使用 count 来确定要使用的最大数组下标。

程序 7-11 展示了如何使用此技术从文件中读取未知数量的项目到数组中。该程序从文件 numbers.txt 读取值。

## 程序 7-11

```
1 // This program reads data from a file into an array.
2 #include <iostream>
3 #include <fstream>
4 using namespace std;
5 
6 int main()
7 {
8 const int ARRAY_SIZE = 100; // Array size
9 int numbers[ARRAY_SIZE]; // Array with 100 elements
10 int count = 0; // Loop counter variable
11 ifstream inputFile; // Input file stream object
12 
13 inputFile.open("numbers.txt"); // Open the file.
14 
15 // Read the numbers from the file into the array.
16 // After this loop executes, the count variable will hold
17 // the number of values that were stored in the array.
18 while (count < ARRAY_SIZE && inputFile >> numbers[count])
19 count++;
20 
21 // Close the file.
22 inputFile.close();
23 
24 // Display the numbers read.
25 cout << "The numbers are: ";
26 for (int index = 0; index < count; index++)
27 cout << numbers[index] << " ";
28 cout << endl;
29 return 0;
30 }
```

## 程序输出

数字为：47 89 65 36 12 25 17 8 62 10 87 62

请仔细查看从第 18 行开始的 while 循环。只要 count 小于 ARRAY_SIZE 且未遇到文件末尾，它就会重复。while 循环测试表达式的第一部分 count < ARRAY_SIZE 防止循环在数组边界之外写入。回顾第 4 章，&& 运算符执行短路求值，因此 while 循环测试表达式的第二部分 inputFile >> numbers[count] 仅在 count 小于 ARRAY_SIZE 时才会执行。

## 比较数组

我们已经指出，不能简单地将一个数组赋值给另一个数组。必须将第一个数组的每个元素赋值给第二个数组的一个元素。此外，不能使用 == 运算符与两个数组的名称来确定数组是否相等。例如，以下代码看起来在比较两个数组，但实际上并没有。

```
int firstArray[] = { 5, 10, 15, 20, 25 };
int secondArray[] = { 5, 10, 15, 20, 25 };
if (firstArray == secondArray) // This is a mistake.
   cout << "The arrays are the same.\n";
else
   cout << "The arrays are not the same.\n";
```

当将 == 运算符与数组名一起使用时，运算符比较的是数组的起始内存地址，而不是数组的内容。此代码中的两个数组名显然具有不同的内存地址。因此，表达式 firstArray == secondArray 的结果为 false，代码报告数组不相同。

要比较两个数组的内容，必须比较两个数组的元素。例如，请查看以下代码。

```
const int SIZE = 5;
int firstArray[ SIZE ] = { 5, 10, 15, 20, 25 };
int secondArray[ SIZE ] = { 5, 10, 15, 20, 25 };
bool arraysEqual = true; // Flag variable
int count = 0; // Loop counter variable

// Determine whether the elements contain the same data.
while (arraysEqual && count < SIZE)
{
   if (firstArray[ count ] != secondArray[ count ])
      arraysEqual = false;
   count++;
}

if (arraysEqual)
   cout << "The arrays are equal.\n";
else
   cout << "The arrays are not equal.\n";
```

此代码确定 firstArray 和 secondArray 是否包含相同的值。一个名为 arraysEqual 的 bool 变量（初始化为 true）用于指示数组是否相等。另一个变量 count（初始化为 0）用作循环计数器变量。

