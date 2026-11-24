![](bbox=[0.28, 0.06, 0.74, 0.31])

The components of hiTemp are one-dimensional arrays of type WeekType.

# FIGURE 11.15 A One-Dimensional Array of One-Dimensional Arrays

```
```cpp
for (week = 0; week < 52; week++)
    cout << setw(6) << week
         << setw(9) << Maximum(hiTemp[week]) << endl;
```
```

# 11.8 Multidimensional Arrays

C++ does not place a limit on the number of dimensions that an array can have. We can generalize our definition of an array to cover all cases. You might have guessed from the syntax templates that you can have as many dimensions as you want. How many should you have in a particular case? Use as many as there are features that describe the components in the array. Consider, for example, a chain of department stores. Monthly sales figures must be kept for each item by store. Three important pieces of information about each item are identified: the month in which it was sold, the store from which it was purchased, and the item number. We can define an array type to summarize this data as follows:

```
```cpp
const int NUM_ITEMS = 100;
const int NUM_STORES = 10;
typedef int SalesType[NUM_STORES][12][NUM_ITEMS];

SalesType sales; // Array of sales figures
int item;
int store;
int month;
int numberSold;
int currentMonth;
```
```

Array A collection of components, all of the same type, ordered on N dimensions (N >= 1). Each component is accessed by N indices, each of which represents the component's position within that dimension.