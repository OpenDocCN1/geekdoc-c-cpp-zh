```
End For.
Display totalUnits with appropriate heading.
Display totalSales with appropriate heading.
Here is the function's actual C++ code:
void showTotals(const double sales[], const int units[], int num)
{
 int totalUnits = 0;
 double totalSales = 0.0;
 for (int index = 0; index < num; index++)
 {
 totalUnits += units[index];
 totalSales += sales[index];
 }
 cout << "Total Units Sold " << totalUnits << endl;
 cout << "Total Sales: $" << totalSales << endl;
}
```

# The Entire Program

Program 8-6 shows the entire program's source code.

# Program 8-6

```
// This program produces a sales report for DLC, Inc.
// #include <iostream>
// #include <iomanip>
// using namespace std;
//
// // Function prototypes
// void calcSales(const int [], const double [], double [], int);
// void showOrder(const double [], const int [], int);
// void dualSort(int [], double [], int);
// void showTotals(const double [], const int [], int);
//
// // NUM_PRODS is the number of products produced.
// const int NUM_PRODS = 9;
//
// int main()
// {
// // Array with product ID numbers
// int id[NUM_PRODS] = {914, 915, 916, 917, 918, 919, 920,
// 921, 922};
//
// // Array with number of units sold for each product
// int units[NUM_PRODS] = {842, 416, 127, 514, 437, 269, 97,
// 492, 212};
//
// // Array with product prices
// double prices[NUM_PRODS] = {12.95, 14.95, 18.95, 16.95, 21.95,
// 31.95, 14.95, 14.95, 16.95};
```