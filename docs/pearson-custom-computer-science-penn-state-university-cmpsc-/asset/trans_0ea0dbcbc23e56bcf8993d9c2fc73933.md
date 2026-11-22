

## 程序 6（续）

```cpp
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
```

> //********************************************************************
> // showOrder 函数的定义。接受 sales 和 id 数组 *
> // 作为参数。这些数组的大小通过 num 传入。 *
> // 函数首先显示标题，然后显示 *
> // 排序后的产品编号和销售额列表。 *
> //********************************************************************

```cpp
void showOrder(const double sales[], const int id[], int num)
{
   cout << "Product Number\tSales\n";
   cout << "_____________________________\n";
   for (int index = 0; index < num; index++)
   {
      cout << id[index] << "\t\t$";
      cout << setw(8) << sales[index] << endl;
   }
   cout << endl;
}
```

> //********************************************************************
> // showTotals 函数的定义。接受 sales 和 id 数组 *
> // 作为参数。这些数组的大小通过 num 传入。 *
> // 函数首先计算所有 *
> // 产品的总销售单位数和总销售额。然后显示这些 *
> // 金额。 *
> //********************************************************************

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
   cout << "Total Sales: $" << totalSales << endl;
}
```

## 程序输出

| 产品编号 | 销售额 |
| :--- | :--- |
| 914 | $10903.90 |
| 918 | $ 5992.15 |
| 917 | $ 8712.30 |
| 919 | $ 8594.55 |
| 921 | $ 7355.40 |
| 915 | $ 6219.20 |
| 922 | $ 3593.40 |
| 916 | $ 2406.65 |
| 920 | $ 1450.15 |
| 总销售单位数： | 3406 |
| 总销售额： | $58827.70 |

## 如果您打算继续学习计算机科学：对向量进行排序和搜索

> 概念：您在本章学习的排序和搜索算法也可以应用于 STL 向量，而不仅仅是数组。

一旦您正确定义了 STL 向量并用值填充了它，您就可以使用本章介绍的算法对向量进行排序和搜索。在必要时，只需用向量语法替换数组语法即可。程序 7 说明了这一点，它是程序 6 中案例研究的修改版。

## 程序 7

```cpp
// This program produces a sales report for DLC, Inc.
// This version of the program uses STL vectors instead of arrays.

#include <iostream>
#include <iomanip>
#include <vector>
using namespace std;

// Function prototypes
void initVectors(vector<int> &, vector<int> &, vector<double> &);
void calcSales(vector<int>, vector<double>, vector<double> &);
void showOrder(vector<double>, vector<int>);
(program continues)
```

## 程序 7（续）

```cpp
void dualSort(vector<int> &, vector<double> &);
void showTotals(vector<double>, vector<int>);

int main()
{
    vector<int> id;         // Product ID numbers
    vector<int> units;      // Units sold
    vector<double> prices;  // Product prices
    vector<double> sales;   // To hold product sales

    // Must provide an initialization routine.
    initVectors(id, units, prices);

    // Calculate each product's sales.
    calcSales(units, prices, sales);

    // Sort the elements in the sales array in descending
    // order and shuffle the ID numbers in the id array to
    // keep them in parallel.
    dualSort(id, sales);

    // Set the numeric output formatting.
    cout << fixed << showpoint << setprecision(2);

    // Display the products and sales amounts.
    showOrder(sales, id);

    // Display total units sold and total sales.
    showTotals(sales, units);
    return 0;
}

//******************************************************************
// initVectors 的定义。接受 id、units 和 prices *
// 向量作为引用参数。此函数将每个向量 *
// 初始化为一组起始值。 *
//******************************************************************
void initVectors(vector<int> &id, vector<int> &units,
                 vector<double> &prices)
{
    // Initialize the id vector with the ID numbers
    // 914 through 922.
    for (int value = 914; value <= 922; value++)
        id.push_back(value);

    // Initialize the units vector with data.
    units.push_back(842);
    units.push_back(416);
    units.push_back(127);
    units.push_back(514);
    units.push_back(437);
    units.push_back(269);
    units.push_back(97);
    units.push_back(492);
    units.push_back(212);

    // Initialize the prices vector.
    prices.push_back(12.95);
    prices.push_back(14.95);
    prices.push_back(18.95);
    prices.push_back(16.95);
    prices.push_back(21.95);
    prices.push_back(31.95);
    prices.push_back(14.95);
    prices.push_back(14.95);
    prices.push_back(16.95);
}

//****************************************************************
// calcSales 的定义。接受 units、prices 和 sales *
// 向量作为参数。sales 向量作为引用参数传入。此函数通过将 *
// 每个产品的销售单位数乘以每个单位的价格来计算每个产品的 *
// 销售额。结果存储在 sales 向量中。 *
//****************************************************************
void calcSales(vector<int> units, vector<double> prices,
               vector<double> &sales)
{
   for (int index = 0; index < units.size(); index++)
      sales.push_back(units[index] * prices[index]);
}

//****************************************************************
// dualSort 函数的定义。接受 id 和 sales 向量 *
// 作为引用参数。此函数对 sales 向量执行降序 *
// 选择排序。id 向量的元素以与 sales *
// 向量相同的方式交换。 *
//****************************************************************
void dualSort(vector<int> &id, vector<double> &sales)
{
   int startScan, maxIndex, tempid;
   double maxValue;

   int size = id.size();
   for (startScan = 0; startScan < (size - 1); startScan++)
   {
      maxValue = sales[startScan];
      tempid = id[startScan];
      for(int index = startScan + 1; index < size; index++)
      {
         if (sales[index] > maxValue)
         {
            maxValue = sales[index];
            tempid = id[index];
            maxIndex = index;
         }
      }
      sales[maxIndex] = sales[startScan];
      id[maxIndex] = id[startScan];
      sales[startScan] = maxValue;
      id[startScan] = tempid;
   }
}
```

## 程序 7（续）

//******************************************************************
// showOrder 函数的定义。接受 sales 和 id 向量 *
// 作为参数。函数首先显示标题，然后显示 *
// 排序后的产品编号和销售额列表。 *
//******************************************************************

```cpp
void showOrder(vector<double> sales, vector<int> id)
{
   cout << "Product Number\tSales\n";
   cout << "------------------------------\n";
   for (int index = 0; index < id.size(); index++)
   {
      cout << id[index] << " \t\t$";
      cout << setw(8) << sales[index] << endl;
   }
   cout << endl;
}
```

//******************************************************************
// showTotals 函数的定义。接受 sales 和 id 向量 *
// 作为参数。函数首先计算所有 *
// 产品的总销售单位数和总销售额。然后显示这些 *
// 金额。 *
//******************************************************************

```cpp
void showTotals(vector<double> sales, vector<int> units)
{
   int totalUnits = 0;
   double totalSales = 0.0;

   for (int index = 0; index < units.size(); index++)
   {
```

