

如果我们将第一个数组元素的值复制到名为 highest 的变量中。然后循环将所有剩余的数组元素逐一与 highest 进行比较。每次在数组中找到大于 highest 的值时，就将该值复制到 highest。当循环结束后，highest 将包含数组中的最大值。

以下代码查找数组中的最小值。如你所见，它与查找最大值的代码几乎相同。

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

当循环结束后，lowest 将包含数组中的最小值。

程序 8-10 用于创建月度销售报告，演示了在数组中查找总和、平均值、最大值和最小值的算法。它将查找最大值和最小值的算法合并到一个循环中。

用于填充数组的销售数据从 sales.dat 文件中读取，该文件包含以下值：

```
62458 81979 99745 59960 52676 56522
89928 78999 12469 43359 46679 94750
```

```
// This program uses an array to store monthly sales figures
// for a company's regional offices. It then finds and displays
// the total, average, highest, and lowest sales amounts.
//
#include <stdio.h>
#include <stdlib.h>
//#include <conio.h> // Needed to use files
#include <fstream>
using namespace std;

int main()
{
    const int NUM_OFFICES = 12;
    double sales[NUM_OFFICES]; // Array to hold the sales data
    int office; // Loop counter
    double totalSales = 0.0, // Accumulator initialized to zero
        averageSales, // Average sales
        highestSales, // Highest sales
        lowestSales; // Lowest sales

    // Open the data file
    dataIn.open("sales.dat");
    if (dataIn.fail())
        cout << "Error opening data file.\n";
    else
    {
        // Fill array with data from the file
        for (office = 0; office < NUM_OFFICES; office++)
            dataIn >> sales[office];
        dataIn.close();
    }

    // Sum all the array elements
    for (office = 0; office < NUM_OFFICES; office++)
        totalSales += sales[office];
    // Calculate average sales
    averageSales = totalSales / NUM_OFFICES;
    // Find highest and lowest sales amounts
    highestSales = lowestSales = sales[0];
    for (office = 1; office < NUM_OFFICES; office++)
    {
        if (sales[office] > highestSales)
            highestSales = sales[office];
        else if (sales[office] < lowestSales)
            lowestSales = sales[office];
    }
    // Display results
    cout << fixed << showpoint << setprecision(2);
    cout << "Total sales $" << setw(8) << totalSales << endl;
    cout << "Average sales $" << setw(8) << averageSales << endl;
    cout << "Highest sales $" << setw(8) << highestSales << endl;
    cout << "Lowest sales $" << setw(8) << lowestSales << endl;
    return 0;
}
```

| 项目 | 数值 |
|------|-------|
| 总销售额 | $999999.00 |
| 平均销售额 | $199999.80 |
| 最高销售额 | $314569.00 |
| 最低销售额 | $134578.00 |

## 部分填充的数组

有时你需要在数组中存储一系列项目，但不知道项目的数量。因此，你不知道数组所需的确切元素数量。一种解决方案是使数组足够大，以容纳可能的最大项目数量。然而，这可能会导致另一个问题。如果数组只部分填充，数组中的元素少于元素总数，数组将只部分填充。处理部分填充的数组时，你只能处理包含有效数据项的元素。

部分填充的数组通常与一个伴随的整数变量一起使用，该变量存储数组中项目的数量。例如，假设程序使用以下代码创建一个包含 100 个元素的数组，以及一个名为 numValues 的 int 变量，用于存储数组中项目的数量。请注意，numValues 初始化为零，因为数组中尚未存储任何值。

```
int[] numbers = new int[100];
int numValues = 0;
```

每次向数组中添加一个项目时，都必须递增 numValues。以下代码演示了这一点。

```
int number;
do {
    // Get a number from the user.
    System.out.print("Enter a number or -1 to quit: ");
    number = keyboard.nextInt();
    while (number != -1 && numValues < 100)
{
    // Store the number.
    numbers[numValues] = number;
    numValues++;
    // Get another number.
    System.out.print("Enter a number or -1 to quit: ");
    number = keyboard.nextInt();
}
```

这个由哨兵控制的循环的每次迭代都允许用户输入一个要存储在数组中的数字，或输入 -1 以退出。每次将值存储在数组中后，numValues 变量都会递增，以保存下一个可用存储位置的下标。当用户输入 -1，或当 numValues 超过 99 时，循环停止。以下代码显示数组中的所有有效项目。

```
for (int index = 0; index < numValues; index++)
    System.out.println(numbers[index]);
```

## 为什么使用数组？

程序 8-10 将一组数字存储在数组中，以便对数字求和并找到平均值、最大值和最小值。然而，这完全可以不使用数组来完成。销售数据可以逐个放入一个简单变量中，加到总和中，并在读取时与最大值和最小值进行比较。以下代码段说明了这一点：

```
declare variables:        // Input the data from the
totalSales = 0.0          // keyboard.
totalSales = highestSales = lowestSales = 0.0
for (count = 0; count < SIZE; count++)
{
    cin >> sales[count];
    if (sales[count] > highestSales)
        highestSales = sales[count];
    if (sales[count] < lowestSales)
        lowestSales = sales[count];
    totalSales += sales[count];
}
averageSales = totalSales / SIZE;
```

那么，为什么还要使用数组呢？有很多原因。最重要的原因之一是，一旦数据在数组中，就可以多次使用而无需再次输入。例如，假设要处理销售最高和最低的办事处的销售数据，并创建一份报告，说明哪些办事处的销售额低于平均水平。程序 8-10 修改了

程序 8-10 就是这样做的。请注意，它需要查看每个数据两次。首先，每个值都被输入到数组中。然后显示数组的平均值。然后必须再次检查每个数据值，以便将其与平均值进行比较，并显示低于平均值的值。

程序 8-11 也说明了部分填充数组的用法。它允许 sales 数组最多容纳 100 个值，但使用循环控制变量 count 并在从文件读取值时计算存储在其中的值的总和。数据从程序 8-10 使用的同一个 sales.dat 文件中读取。

```
1 // This program uses a partially-filled array to store monthly sales
2 // figures for a set of offices. It then finds and displays the total
3 // sales amount, the average sales amount, and a listing of the offices
4 // that had above-average sales. The data to fill the array is read
5 // in from a file and the number of data values read are counted.
6 // ****************************************************************
7 // Filename: clover.cpp
8 // Written in: J. R. Bachman
9 // Modified by: N. T. Nguyen
10 // Platform: g++ under Linux
11 // Compiler: g++
12 // ****************************************************************
13
14 int main()
15 {
16     const int SIZE = 20; // Maximum size of array
17     ifstream dataIn; // Input file stream variable
18     int count; // Loop counter
19     double sales[SIZE]; // Array to hold the sales data
20     double totalSales = 0.0, // Accumulator initialized to zero
21         average; // Average sales for all offices
22
23     // Open the data file.
24     dataIn.open("sales.dat");
25
26     // If there is an error opening the file, exit.
27     if (!dataIn)
28     {
29         cout << "Error opening the data file. \n\n";
30         system("pause");
31         return 1;
32     }
33
34     // Read values from the file and store them in the array,
35     // counting them as they are read in.
36     count = 0;
37     while (count < SIZE && dataIn >> sales[count])
38     {
39         totalSales += sales[count];
40         count++;
41     }
```

