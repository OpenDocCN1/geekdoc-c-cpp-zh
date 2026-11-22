```
164     totalUnits += units[index];
165     totalSales += sales[index];
166   }
167   cout << "Total Units Sold: " << totalUnits << endl;
168   cout << "Total Sales:    $" << totalSales << endl;
169 }
```

# Program Output

| Product Number | Sales |
|---|---|
| 914 | $10903.90 |
| 918 | $ 9592.15 |
| 917 | $ 8712.30 |
| 919 | $ 8594.55 |
| 921 | $ 7355.40 |
| 915 | $ 6219.20 |
| 922 | $ 3593.40 |
| 916 | $ 2406.65 |
| 920 | $ 1450.15 |
| Total Units Sold: | 3406 |
| Total Sales: | $58827.70 |

There are some differences between this program and Program 6. First, the initVectors function was added. In Program 6, this was not necessary because the id, units, and prices arrays had initialization lists. vectors do not accept initialization lists, so this function stores the necessary initial values in the id, units, and prices vectors.

Now, look at the function header for initVectors:

```
void initVectors(vector<int>& id, vector<int>& units,
vector<double>& prices)
```

Notice that the vector parameters are references (as indicated by the & that precedes the parameter name). This brings up an important difference between vectors and arrays: By default, vectors are passed by value, whereas arrays are only passed by reference. If you want to change a value in a vector argument, it must be passed into a reference parameter. Reference vector parameters are also used in the calcSales and dualSort functions.

Also, notice that each time a value is added to a vector, the push_back member function is called. This is because the [] operator cannot be used to store a new element in a vector. It can only be used to store a value in an existing element or read a value from an existing element.

The code in this function appears cumbersome because it calls each vector's push_back member function once for each value that is to be stored in the vector. This code can be simplified by storing the vector initialization values in arrays and then using loops to call the push_back member function, storing the values in the arrays in the vectors. The following code shows an alternative initVectors function that takes this approach.

```
void initVectors(vector<int>& id, vector<int>& units,
vector<double>& prices)
{
    const int NUM_PRODS = 9;
    int count;
```