# Program 8-7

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