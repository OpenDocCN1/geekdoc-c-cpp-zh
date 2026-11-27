Here is the starting line of the for loop:

```
for (int count = 0; count < (size - 1); count++)
```

The variable count holds the array subscript values. It starts at zero and is incremented as long as it is less than size - 1. The value of size is the number of elements in the array, and count stops just short of reaching this value because the following line compares each element with the one after it:

```
if (array[count] > array[count + 1])
```

When array[count] is the next-to-last element, it will be compared to the last element. If the for loop were allowed to increment count past size - 1, the last element in the array would be compared to a value outside the array.

Let's look at the if statement in its entirety:

```
if (array[count] > array[count + 1])
{
    temp = array[count];
    array[count] = array[count + 1];
    array[count + 1] = temp;
    swap = true;
}
```

If array[count] is greater than array[count + 1], the two elements must be exchanged. First, the contents of array[count] are copied into the variable temp. Then the contents of array[count + 1] is copied into array[count]. The exchange is made complete when the contents of temp (the previous contents of array[count]) are copied to array[count + 1]. Last, the swap flag variable is set to true. This indicates that an exchange has been made.

Program 8-4 demonstrates the bubble sort function in a complete program.

# Program 8-4

```
1 // This program uses the bubble sort algorithm to sort an
2 // array in ascending order.
3 #include <iostream>
4 using namespace std;
5
6 // Function prototypes
7 void sortArray(int [], int);
8 void showArray(int [], int);
9
10 int main()
11 {
12 // Array of unsorted values
13 int values[6] = {7, 2, 3, 8, 9, 1};
14
15 // Display the values.
16 cout << "The unsorted values are:\n";
17 showArray(values, 6);
18
19 // Sort the values.
20 sortArray(values, 6);
```