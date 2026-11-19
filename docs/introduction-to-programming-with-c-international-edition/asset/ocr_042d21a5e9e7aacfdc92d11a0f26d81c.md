```
cout << "Maximum between \\"ABC,\\" and \\"ABD\\" is "
<< maxValue("ABC", "ABD") << endl;

return 0;
}
```

# 12.7 Suppose you define the maxValue function as follows:

```
template<typename T1, typename T2>
T1 maxValue(T1 value1, T2 value2)
{
if (value1 > value2)
return value1;
else
return value2;
}
```

What would be the return value from invoking maxValue(1, 2.5), maxValue(1.4, 2.5), and maxValue(1.5, 2)?

# 12.3 Example: A Generic Sort

This section defines a generic sort function.

Listing 7.11. SelectionSort.cpp, gives a function to sort an array of double values. Here is a copy of the function:

```
void selectionSort(double list[], int listSize)
{
for (int i = 0; i < listSize; i++)
{
// Find the minimum in the list[i..listSize-1]
double currentMin = list[i];
int currentMinIndex = i;

for (int j = i + 1; j < listSize; j++)
{
if (currentMin > list[j])
{
currentMin = list[j];
currentMinIndex = j;
}
}

// Swap list[i] with list[currentMinIndex] if necessary
if (currentMinIndex != i)
{
list[currentMinIndex] = list[i];
list[i] = currentMin;
}
}
}
```

It is easy to modify this function to write new overloaded functions for sorting an array of int values, char values, string values, and so on. All you need to do is to replace the word double by int, char, or string in two places (lines 1 and 6).

Instead of writing several overloaded sort functions, you can define just one template function that works for any type. Listing 12.3 defines a generic function for sorting an array of elements.