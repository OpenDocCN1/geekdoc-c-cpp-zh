# Function main

Function main is very simple. It contains the variable definitions and calls the other functions. Here is the pseudocode for its executable statements:

```
Call calcSales.
Call dualSort.
Set display mode to fixed point output with two decimal places of
precision.
Call showOrder.
Call showTotals.
```

Here is its actual C++ code:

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
```

The named constant NUM_PRODS will be defined globally and initialized to the value 9.

The arrays id, units, and prices will already be initialized with data. (It will be left as an exercise for you to modify this program so the user may enter these values.)

# The calcSales Function

The calcSales function multiplies each product's units sold by its price. The resulting amount is stored in the sales array. Here is the function's pseudocode:

```
For index is set to each subscript in the arrays from 0 through the
last subscript.
    Set sales[index] to units[index] times prices[index].
End For.
```

And here is the function's actual C++ code:

```
void calcSales(const int units[], const double prices[],
                 double sales[], int num)
{
    for (int index = 0; index < num; index++)
        sales[index] = units[index] * prices[index];
}
```