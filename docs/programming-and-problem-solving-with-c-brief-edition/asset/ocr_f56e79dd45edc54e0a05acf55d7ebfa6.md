# Print Array

If more elements
Print the value of the first element
Print the array of n - 1 elements

The recursive case is to print the values in an array that is one element “smaller”; that is, the size of the array decreases by 1 with each recursive call. The base case is when the size of the array becomes 0—that is, when there are no more elements to print.

Our arguments must include the index of the first element (the one to be printed). How do we know when there are no more elements to print (that is, when the size of the array to be printed is 0)? We know we have printed the last element in the array when the index of the next element to be printed is beyond the index of the last element in the array. Therefore, the index of the last array element must be passed as an argument. We call the indexes first and last. When first is greater than last, we are finished. The name of the array is data.

```
void Print(const int data[], int first, int last)
// This function prints the values in data from data[first]
// through data[last]
{
    if (first <= last)
    {
        cout << data[first] << endl;
        Print(data, first + 1, last); // Recursive case
    }
    // Empty else-clause is the base case
}
```

Here is a code walk-through of the function call
Print(data, 0, 4):
using the pictured array:

| | data |
|---|---|
| [0] | 23 |
| [1] | 44 |
| [2] | 52 |
| [3] | 61 |
| [4] | 77 |

Call 1: first is 0 and last is 4. Because first is less than last, the value in data[first] (which is 23) is printed. Execution of this call pauses while the array from first + 1 through last is printed.

Call 2: first is 1 and last is 4. Because first is less than last, the value in data[first] (which is 44) is printed. Execution of this call pauses while the array from first + 1 through last is printed.

Call 3: first is 2 and last is 4. Because first is less than last, the value in data[first] (which is 52) is printed. Execution of this call pauses while the array from first + 1 through last is printed.