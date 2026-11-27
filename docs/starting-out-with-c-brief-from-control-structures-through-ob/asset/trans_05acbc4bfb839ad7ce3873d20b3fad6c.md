

## 程序 8-6（续）

```
29 // Array to hold the computed sales amounts
30 double sales[NUM_PRODS];
31
32 // Calculate each product's sales.
33 calcSales(units, prices, sales, NUM_PRODS);
34
35 // Sort the elements in the sales array in descending
36 // order and shuffle the ID numbers in the id array to
37 // keep them in parallel.
38 dualSort(id, sales, NUM_PRODS);
39
40 // Set the numeric output formatting.
41 cout << setprecision(2) << fixed << showpoint;
42 // Display the products and sales amounts.
43 showOrder(sales, id, NUM_PRODS);
44
45 // Display total units sold and total sales.
46 showTotals(sales, units, NUM_PRODS);
47
48 return 0;
49 }
50
51 /********************************************************************
52  * Definition of calcSales. Accepts units, prices, and sales *
53  * arrays as arguments. The size of these arrays is passed *
54  * into the num parameter. This Function calculates each *
55  * product's sales by multiplying its units sold by each unit's *
56  * price. The result is stored in the sales array. *
57  ********************************************************************/
58
59 void calcSales(int units[], double prices[], double sales[], int num)
60 {
61    for (int index = 0; index < num; index++)
62       sales[index] = units[index] * prices[index];
63 }
64
65 /********************************************************************
66  * Definition of function dualSort. Accepts id and sales arrays *
67  * as arguments. The size of these arrays is passed into size. *
68  * This function performs a descending order selection sort on *
69  * the sales array. The elements of the id array are exchanged *
70  * identically as those of the sales array. size is the number *
71  * of elements in each array. *
72  ********************************************************************/
73
74 void dualSort(int id[], double sales[], int size)
75 {
76    int startScan, maxIndex, tempid;
77    double maxValue;
78
79    for (startScan = 0; startScan < (size - 1); startScan++)
80    {
81        maxIndex = startScan;
82        maxValue = sales[startScan];
83        tempid = id[startScan];
84        for(int index = startScan + 1; index < size; index++)
85        {
86            if (sales[index] > maxValue)
87            {
88                maxValue = sales[index];
89                tempid = id[index];
90                maxIndex = index;
91            }
92        }
93        sales[maxIndex] = sales[startScan];
94        id[maxIndex] = id[startScan];
95        sales[startScan] = maxValue;
96        id[startScan] = tempid;
97    }
98 }
99
100 /****************************************************************************
101  * Definition of showOrder function. Accepts sales and id arrays *
102  * as arguments. The size of these arrays is passed into num. *
103  * The function first displays a heading, then the sorted list *
104  * of product numbers and sales. *
105  ****************************************************************************/
106
107 void showOrder(double sales[], int id[], int num)
108 {
109    cout << "Product Number\tSales\n";
110    cout << "--------------------------------\n";
111    for (int index = 0; index < num; index++)
112    {
113        cout << id[index] << "\t\t$";
114        cout << setw(8) << sales[index] << endl;
115    }
116    cout << endl;
117 }
118
119 /****************************************************************************
120  * Definition of showTotals function. Accepts sales and id arrays *
121  * as arguments. The size of these arrays is passed into num. *
122  * The Function first calculates the total units (of all *
123  * products) sold and the total sales. It then displays these *
124  * amounts. *
125  ****************************************************************************/
126
127 void showTotals(double sales[], int units[], int num)
128 {
129    int totalUnits = 0;
130    double totalSales = 0.0;
131
132    for (int index = 0; index < num; index++)
133    {
134        totalUnits += units[index];
135        totalSales += sales[index];
136    }
137    cout << "Total Units Sold: " << totalUnits << endl;
138    cout << "Total Sales: $" << totalSales << endl;
139 }
```

程序输出

| 产品编号 | 销售额 |
| :--- | :--- |
| 914 | $10903.90 |
| 918 | $ 9592.15 |
| 917 | $ 8712.30 |
| 919 | $ 8594.55 |
| 921 | $ 7355.40 |
| 915 | $ 6219.20 |
| 922 | $ 3593.40 |
| 916 | $ 2406.65 |
| 920 | $ 1450.15 |
| 已售出总单位数: | 3406 |
| 总销售额: | $58827.70 |

## 8.5 如果你打算继续学习计算机科学：对向量进行排序和搜索（续第 7.12 节）

概念：你在本章中学习的排序和搜索算法也可以应用于 STL 向量以及数组。

一旦你正确定义了 STL 向量并为其赋值，就可以使用本章介绍的算法对向量进行排序和搜索。必要时，只需将数组语法替换为向量语法即可。程序 8-7 说明了这一点，它是对程序 8-6 中案例研究的修改。

## 程序 8-7

```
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
void dualSort(vector<int> &, vector<double> &);
void showTotals(vector<double>, vector<int>);
int main()
{
    vector<int> id; // Product ID numbers
    vector<int> units; // Units sold
    vector<double> prices; // Product prices
    vector<double> sales; // To hold product sales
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
/********************************************************************
* Definition of initVectors. Accepts id, units, and prices *
* vectors as reference arguments. This function initializes each *
* vector to a set of starting values. *
********************************************************************/
```

## 程序 8-7（续）

```
50 void initVectors(vector<int> &id, vector<int> &units,
51 vector<double> &prices)
52 {
53 // Initialize the id vector with the ID numbers
54 // 914 through 922.
55 for (int value = 914; value <= 922; value++)
56 id.push_back(value);
57
58 // Initialize the units vector with data.
59 units.push_back(842);
60 units.push_back(416);
61 units.push_back(127);
62 units.push_back(514);
63 units.push_back(437);
64 units.push_back(269);
65 units.push_back(197);
66 units.push_back(492);
67 units.push_back(212);
68
69 // Initialize the prices vector.
70 prices.push_back(12.95);
71 prices.push_back(14.95);
72 prices.push_back(18.95);
73 prices.push_back(16.95);
74 prices.push_back(21.95);
75 prices.push_back(31.95);
76 prices.push_back(14.95);
77 prices.push_back(14.95);
78 prices.push_back(16.95);
79 }
80
81
82 //************************************************************
83 // Definition of calcSales. Accepts units, prices, and sales *
84 // vectors as arguments. The sales vector is passed into a *
85 // reference parameter. This function calculates each product's *
86 // sales by multiplying its units sold by each unit's price. The *
87 // result is stored in the sales vector. *
88 //************************************************************
89
90 void calcSales(vector<int> units, vector<double> prices,
91 vector<double> &sales)
92 {
93 for (int index = 0; index < units.size(); index++)
94 sales.push_back(units[index] * prices[index]);
95 }
```

