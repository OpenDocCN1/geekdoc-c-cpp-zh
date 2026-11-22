

调用 calcSales。
调用 dualSort。
将显示模式设置为定点，精度为两位小数。
调用 showOrder。
调用 showTotals。

以下是其实际 C++ 代码：

```cpp
// Calculate each product's sales.
calcSales(units, prices, sales, NUM_PRODS);
// Sort the elements in the sales array in descending
// order and shuffle the ID numbers in the id array to
// keep them in parallel.
dualSort(id, sales, NUM_PRODS);
// Set the numeric output formatting.
cout << setprecision(2) << fixed << showpoint;
// Display the products and sales amounts.
showOrder(sales, id, NUM_PRODS);
// Display total units sold and total sales.
showTotals(sales, units, NUM_PRODS);
```

命名常量 NUM_PRODS 将在全局定义，并初始化为值 9。

数组 id、units 和 prices 将预先用数据初始化。（将修改此程序以允许用户输入这些值作为练习留给你。）

## calcSales 函数

calcSales 函数将每个产品的售出单位数乘以其价格。所得金额存储在 sales 数组中。以下是该函数的伪代码：

```
For index is set to each subscript in the arrays from 0 through the last subscript.
Set sales[index] to units[index] times prices[index].
End For.
```

以下是该函数的实际 C++ 代码：

```cpp
void calcSales(const int units[], const double prices[],
       double sales[], int num)
{
   for (int index = 0; index < num; index++)
      sales[index] = units[index] * prices[index];
}
```

## dualSort 函数

dualSort 函数是程序 5 中所示选择排序算法的修改版本。dualSort 函数接受两个数组作为参数：sales 数组和 id 数组。该函数实际上对 sales 数组执行选择排序。但是，当函数移动 sales 数组中的元素时，它也会移动 id 数组中对应的元素。这是为了确保 id 数组中的产品编号仍然具有与 sales 数组中的销售数据匹配的下标。

dualSort 函数还有一个不同之处：它按降序对数组进行排序。

以下是 dualSort 函数的伪代码：

```
For startScan variable is set to each subscript in array from 0 through
the next-to-last subscript
    Set index variable to startScan.
    Set maxIndex variable to startScan.
    Set tempId variable to id[startScan].
    Set maxValue variable to sales[startScan].
    For index variable is set to each subscript in array from
        (startScan + 1) through the last subscript
        If sales[index] is greater than maxValue
            Set maxValue to sales[index].
            Set tempId to id[index].
            Set maxIndex to index.
        End If.
    End For.
    Set sales[maxIndex] to sales[startScan].
    Set id[maxIndex] = id[startScan].
    Set sales[startScan] to maxValue.
    Set id[startScan] = tempId.
End For.
```

以下是 dualSort 函数的实际 C++ 代码：

```cpp
void dualSort(int id[], double sales[], int size)
{
    int startScan, maxIndex, tempId;
    double maxValue;

    for (startScan = 0; startScan < (size - 1); startScan++)
    {
        maxIndex = startScan;
        maxValue = sales[startScan];
        tempId = id[startScan];
        for(int index = startScan + 1; index < size; index++)
        {
            if (sales[index] > maxValue)
            {
                maxValue = sales[index];
                tempId = id[index];
                maxIndex = index;
            }
        }
        sales[maxIndex] = sales[startScan];
        id[maxIndex] = id[startScan];
        sales[startScan] = maxValue;
        id[startScan] = tempId;
    }
}
```

注意：一旦调用 dualSort 函数，id 和 sales 数组将不再与 units 和 prices 数组同步。由于此程序在此点之后不再将 units 和 prices 与 id 和 sales 一起使用，因此在最终输出中不会注意到这一点。但是，以这种方式排序导致并行数组不同步绝不是良好的编程实践。将修改程序以使所有数组保持同步并在程序的最终输出中使用作为练习留给你。

## showOrder 函数

showOrder 函数显示标题和产品编号及其销售金额的排序列表。它接受 id 和 sales 数组作为参数。以下是其伪代码：

```
Display heading.
For index variable is set to each subscript of the arrays from 0
through the last subscript
    Display id[index].
    Display sales[index].
End For.
```

以下是该函数的实际 C++ 代码：

```cpp
void showOrder(const double sales[], const int id[], int num)
{
    cout << "Product Number\tSales\n";
    cout << "-------------------------\n";
    for (int index = 0; index < num; index++)
    {
        cout << id[index] << "\t\t$";
        cout << setw(8) << sales[index] << endl;
    }
    cout << endl;
}
```

## showTotals 函数

showTotals 函数显示所有产品售出的总单位数和该期间的总销售额。它接受 units 和 sales 数组作为参数。以下是其伪代码：

```
Set totalUnits variable to 0.
Set totalSales variable to 0.0.
For index variable is set to each subscript in the arrays from 0
through the last subscript
    Add units[index] to totalUnits.
    Add sales[index] to totalSales.
End For.
Display totalUnits with appropriate heading.
Display totalSales with appropriate heading.
```

以下是该函数的实际 C++ 代码：

```cpp
void showTotals(const double sales[], const int units[], int num)
{
   int totalUnits = 0;
   double totalSales = 0.0;
   for (int index = 0; index < num; index++)
   {
      totalUnits += units[index];
      totalSales += sales[index];
   }
   cout << "Total Units Sold: " << totalUnits << endl;
   cout << "Total Sales:     $" << totalSales << endl;
}
```

## 整个程序

程序 6 显示整个程序的源代码。

## 程序 6

```cpp
// This program produces a sales report for DLC, Inc.
#include <iostream>
#include <iomanip>
using namespace std;

// Function prototypes
void calcSales(const int [], const double [], double [], int);
void showOrder(const double [], const int [], int);
void dualSort(int [], double [], int);
void showTotals(const double [], const int [], int);

// NUM_PRODS is the number of products produced.
const int NUM_PRODS = 9;

int main()
{
   // Array with product ID numbers
   int id[NUM_PRODS] = {914, 915, 916, 917, 918, 919, 920,
                        921, 922};

   // Array with number of units sold for each product
   int units[NUM_PRODS] = {842, 416, 127, 514, 437, 269, 97,
                           492, 212};

   // Array with product prices
   double prices[NUM_PRODS] = {12.95, 14.95, 18.95, 16.95, 21.95,
                               31.95, 14.95, 14.95, 16.95};

   // Array to hold the computed sales amounts
   double sales[NUM_PRODS];
```

## 搜索和排序数组

```
// Calculate each product's sales.
calcSales(units, prices, sales, NUM_PRODS);

// Sort the elements in the sales array in descending
// order and shuffle the ID numbers in the id array to
// keep them in parallel.
dualSort(id, sales, NUM_PRODS);

// Set the numeric output formatting.
cout << setprecision(2) << fixed << showpoint;

// Display the products and sales amounts.
showOrder(sales, id, NUM_PRODS);

// Display total units sold and total sales.
showTotals(sales, units, NUM_PRODS);
return 0;
}
```

```
//********************************************************
// Definition of calcSales. Accepts units, prices, and sales *
// arrays as arguments. The size of these arrays is passed *
// into the num parameter. This function calculates each *
// product's sales by multiplying its units sold by each unit's *
// price. The result is stored in the sales array. *
//********************************************************
```

```cpp
void calcSales(const int units[], const double prices[], double sales[], int num)
{
   for (int index = 0; index < num; index++)
      sales[index] = units[index] * prices[index];
}
```

```
//********************************************************
// Definition of function dualSort. Accepts id and sales arrays *
// as arguments. The size of these arrays is passed into size. *
// This function performs a descending order selection sort on *
// the sales array. The elements of the id array are exchanged *
// identically as those of the sales array. size is the number *
// of elements in each array. *
//********************************************************
```

```cpp
void dualSort(int id[], double sales[], int size)
{
   int startScan, maxIndex, tempId;
   double maxValue;

   for (startScan = 0; startScan < (size - 1); startScan++)
   {
      maxIndex = startScan;
      maxValue = sales[startScan];
      tempId = id[startScan];
```

