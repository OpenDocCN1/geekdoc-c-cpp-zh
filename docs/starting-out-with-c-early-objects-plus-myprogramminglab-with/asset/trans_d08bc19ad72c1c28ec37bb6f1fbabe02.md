

## 程序 8-10（续）

```cpp
// Display results
cout << fixed << showpoint << setprecision(2);
cout << "Total sales $" << setw(9) << totalSales << endl;
cout << "Average sales $" << setw(9) << averageSales << endl;
cout << "Highest sales $" << setw(9) << highestSales << endl;
cout << "Lowest sales $" << setw(9) << lowestSales << endl;
}
return 0;
}
```

## 程序输出

```
Total sales $899689.00
Average sales $ 74974.08
Highest sales $124569.00
Lowest sales $ 35678.00
```

## 部分填充的数组

有时你需要将一系列项目存储在数组中，但你不知道项目的数量。因此，你不知道数组所需的确切元素数量。一种解决方案是使数组足够大，以容纳可能的最大项目数量。然而，这可能导致另一个问题。如果存储在数组中的实际项目数少于元素数量，数组将仅部分填充。处理部分填充的数组时，你只能处理包含有效数据项的元素。

部分填充的数组通常与一个伴随的整数变量一起使用，该变量指示当前存储在数组中的项目数量。例如，假设一个程序使用下面所示的代码创建一个 100 元素的数组，以及一个名为 numValues 的 int 变量，用于保存存储在数组中的项目数量。请注意，numValues 被初始化为零，因为数组中尚未存储任何值。

```
const int SIZE = 100;
int array[SIZE];
int numValues = 0;
```

每次向数组添加一个项目时，都必须递增 numValues。以下代码演示了这一点。

```
int number;

cout << "Enter a number or -1 to quit: ";
cin >> number;
while (number != -1 && numValues < SIZE)
{
    array[numValues] = number;
    numValues++;
    cout << "Enter a number or -1 to quit: ";
    cin >> number;
}
```

这个由哨兵控制的循环的每次迭代都允许用户输入一个要存储在数组中的数字，或输入 -1 以退出。每次将值存储在数组中后，numValues 都会递增，以保存数组中下一个可用元素的下标。当用户输入 -1，或 numValues 超过 99 时，循环停止。以下代码显示数组中的所有有效项目。

```
for (int index = 0; index < numValues; index++)
{
    cout << array[index] << endl;
}
```

## 为什么使用数组？

程序 8-10 将一组数字存储在数组中，以便对数字求和并找到平均值、最大值和最小值。然而，这完全可以不使用数组来完成。销售数据本可以逐个放入一个简单变量中，加到总和中，并在读取时与最大值和最小值进行比较。以下代码段说明了这一点：

```
dataIn >> salesAmt; // Input the data from the first office
totalSales = highestSales = lowestSales = salesAmt;
for (office = 2; office <= numOffices; office++)
{
    dataIn >> salesAmt;
    totalSales += salesAmt;
    if (salesAmt > highestSales)
        highestSales = salesAmt;
    else if (salesAmt < lowestSales)
        lowestSales = salesAmt;
}
averageSales = totalSales / numOffices;
```

那为什么还要使用数组呢？原因有很多。最重要的是，一旦数据在数组中，就可以多次使用而无需再次输入。例如，假设我们不想找出最高和最低销售额，而是想创建一份报告，说明哪些办事处的销售额低于平均水平。程序 8-11 修改了程序 8-10 以实现此功能。请注意，它需要查看每个数据两次。首先，每个值都被输入并求和，以找到并显示平均值。然后，每个数据值都会被再次检查，以便将其与平均值进行比较，并显示任何低于平均值的值。程序 8-11 还说明了部分填充数组的用法。它允许 sales 数组最多容纳 20 个值，然后使用 while 循环的循环控制变量来计算从文件读取时实际存储在其中的值的数量。数据是从程序 8-10 使用的同一个 sales.dat 文件中读取的。

## 程序 8-11

```cpp
// This program uses a partially-filled array to store monthly sales
// figures for a set of offices. It then finds and displays the total
// sales amount, the average sales amount, and a listing of the offices
// with sales below the average. The data to fill the array is read
// in from a file and the number of data values are counted.
#include <iostream>
```

## 程序 8-11（续）

```cpp
7 #include <fstream>       // Needed to use files
8 #include <iomanip>
9 using namespace std;
10
11 int main()
12 {
13     const int SIZE = 20;
14     ifstream dataIn;      // Object to read file input
15     int numOffices,       // Number of data values read in
16         count;          // Loop counter
17     double sales[SIZE],   // Array to hold the sales data
18         totalSales = 0.0, // Accumulator initialized to zero
19         averageSales;     // Average sales for all offices
20
21     // Open the data file
22     dataIn.open("sales.dat");
23     if (!dataIn)
24         cout << "Error opening the data file.\n";
25     else
26     {   // Read values from the file and store them in the array,
27         // counting them and summing them as they are read in
28         count = 0;
29         while (count < SIZE && dataIn >> sales[count])
30         {   totalSales += sales[count];
31             count++;
32         }
33         numOffices = count;
34         dataIn.close();
35     }
36     // Calculate average sales
37     averageSales = totalSales / numOffices;
38
39     // Display total and average
40     cout << fixed << showpoint << setprecision(2);
41     cout << "The total sales are $";
42     cout << setw(9) << totalSales << endl;
43     cout << "The average sales are $";
44     cout << setw(9) << averageSales << endl;
45
46     // Display figures for offices performing below the average
47     cout << "The following offices have below-average "
48         << "sales figures.\n";
49     for (int office = 0; office < numOffices; office++)
50     {   if (sales[office] < averageSales)
51         cout << "Office " << setw(2) << (office + 1)
52             << ": $" << sales[office] << endl;
53     }
54
55     return 0;
56 }
```

## 程序 8-11（续）

```
Program Output

The total sales are $899689.00
The average sales are $ 74974.08

The following offices have below-average sales figures.
Office 1 $62458.00
Office 4 $53460.00
Office 5 $35678.00
Office 10 $43550.00
Office 11 $45679.00
```

让我们来看看程序 8-11 中的几个关键点。首先，看第 29 行。这一行控制 while 循环并读取数据。

```
while (count < SIZE && dataIn >> sales[count])
```

只要 count 小于数组的大小 **并且** 从文件中成功读取一个数据值（即，尚未遇到文件末尾），循环就会重复。while 循环测试表达式的第一部分 count < SIZE 防止循环在数组边界之外写入。测试表达式的第二部分在文件中没有更多数据可读时停止循环。回顾第 4 章，`&&` 运算符执行短路求值，因此 while 循环测试表达式的第二部分 dataIn >> sales[count] 仅在 count 小于 SIZE 时才会执行。第 17 行定义的 sales 数组有空间存储最多 20 个值，但由于数据文件仅包含 12 个值，while 循环在读取这 12 个项目后终止。

请注意，除了控制循环执行之外，循环控制变量 count 还起着两个作用。因为它被初始化为零，并且在第 31 行每次循环迭代时递增一次，所以它记录下一个读取的项目应存储在哪个数组位置，从而正确地允许 sales.dat 文件中的 12 个值存储在数组位置 0 到 11 中。它还记录读取了多少个值。在我们的示例运行中，当循环终止时，count 为 12，这等于读取的项目数量。

我们说过，当数据值需要被查看多次时，使用数组特别有帮助。程序 8-11 中正好发生了这种情况。第 30 行的语句将每个存储的数据添加到累积所有值的总数中。此总数稍后在第 37 行用于计算平均值。然后，在第 49 到 53 行的 `for` 循环内部，每个存储的数据项都会再次被检查，以将其与平均值进行比较，并在低于平均值时显示它。

随着你继续编程，你将遇到许多需要多次检查数据值的其他算法，你会发现有许多情况，数组是组织和存储数据的一种特别有用的方法。

## 处理字符串

字符串在内部存储为字符数组。它们与其他数组不同之处在于，元素可以被视为一组单个字符，也可以作为单个实体使用。以下示例代码定义了一个字符串对象，并将其作为单个实体处理，将其作为一个单元进行输入和显示。

