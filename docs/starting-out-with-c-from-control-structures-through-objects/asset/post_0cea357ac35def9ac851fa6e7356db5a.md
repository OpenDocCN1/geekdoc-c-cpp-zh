
together. To sort the data in an array, the programmer must use an appropriate sorting algorithm. A sorting algorithm is a technique for scanning through an array and rearranging its contents in some specific order. This section will introduce two simple sorting algorithms: the bubble sort and the selection sort.

## The Bubble Sort

The bubble sort is an easy way to arrange data in ascending or descending order. If an array is sorted in ascending order, it means the values in the array are stored from lowest to highest. If the values are sorted in descending order, they are stored from highest to lowest. Let's see how the bubble sort is used in arranging the following array's elements in ascending order:

| 7 | 2 | 3 | 8 | 9 | 1 |
|---|---|---|---|---|---|
| Element 0 | Element 1 | Element 2 | Element 3 | Element 4 | Element 5 |

The bubble sort starts by comparing the first two elements in the array. If element 0 is greater than element 1, they are exchanged. After the exchange, the array shown above would appear as:

| 2 | 7 | 3 | 8 | 9 | 1 |
|---|---|---|---|---|---|
| Element 0 | Element 1 | Element 2 | Element 3 | Element 4 | Element 5 |

This method is repeated with elements 1 and 2. If element 1 is greater than element 2, they are exchanged. The array above would then appear as:

| 2 | 3 | 7 | 8 | 9 | 1 |
|---|---|---|---|---|---|
| Element 0 | Element 1 | Element 2 | Element 3 | Element 4 | Element 5 |

Next, elements 2 and 3 are compared. In this array, these two elements are already in the proper order (element 2 is less than element 3), so no exchange takes place.

As the cycle continues, elements 3 and 4 are compared. Once again, no exchange is necessary because they are already in the proper order.

When elements 4 and 5 are compared, however, an exchange must take place because element 4 is greater than element 5. The array now appears as:

| 2 | 3 | 7 | 8 | 1 | 9 |
|---|---|---|---|---|---|
| Element 0 | Element 1 | Element 2 | Element 3 | Element 4 | Element 5 |

At this point, the entire array has been scanned, but its contents aren't quite in the right order yet. So, the sort starts over again with elements 0 and 1. Because those two are in the proper order, no exchange takes place. Elements 1 and 2 are compared next, but once again, no exchange takes place. This continues until elements 3 and 4 are compared. Because element 3 is greater than element 4, they are exchanged. The array now appears as

| 2 | 3 | 7 | 1 | 8 | 9 |
|---|---|---|---|---|---|
| Element 0 | Element 1 | Element 2 | Element 3 | Element 4 | Element 5 |

By now you should see how the sort will eventually cause the elements to appear in the correct order. The sort repeatedly passes through the array until no exchanges are made. Ultimately, the array will appear as

| 1 | 2 | 3 | 7 | 8 | 9 |
|---|---|---|---|---|---|
| Element 0 | Element 1 | Element 2 | Element 3 | Element 4 | Element 5 |

Here is the bubble sort in pseudocode:

```
Do
    Set swap flag to false.
    For count is set to each subscript in array from 0 through the
        next-to-last subscript
        If array[count] is greater than array[count + 1]
            Swap the contents of array[count] and array[count + 1].
            Set swap flag to true.
        End If.
    End For.
While any elements have been swapped.
```

The C++ code below implements the bubble sort as a function. The parameter array is an integer array to be sorted. size contains the number of elements in array.

```
void sortArray(int array[], int size)
{
    bool swap;
    int temp;

    do
    {
        swap = false;
        for (int count = 0; count < (size - 1); count++)
        {
            if (array[count] > array[count + 1])
            {
                temp = array[count];
                array[count] = array[count + 1];
                array[count + 1] = temp;
                swap = true;
            }
        }
    } while (swap);
}
```

Inside the function is a for loop nested inside a do-while loop. The for loop sequences through the entire array, comparing each element with its neighbor, and swapping them if necessary. Anytime two elements are exchanged, the flag variable swap is set to true.

The for loop must be executed repeatedly until it can sequence through the entire array without making any exchanges. This is why it is nested inside a do-while loop. The do-while loop sets swap to false, and then executes the for loop. If swap is set to true after the for loop has finished, the do-while loop repeats.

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

If array[count] is greater than array[count + 1], the two elements must be exchanged. First, the contents of array[count] are copied into the variable temp. Then the contents of array[count + 1] is copied into array[count]. The exchange is complete when the contents of temp (the previous contents of array[count]) are copied to array[count + 1]. Last, the swap flag variable is set to true. This indicates that an exchange has been made.

Program 8-4 demonstrates the bubble sort function in a complete program.

## Program 8-4

```
1 // This program uses the bubble sort algorithm to sort an
2 // array in ascending order.
3
4 #include <iostream>
5 using namespace std;
6
7 // Function prototypes
8 void sortArray(int [], int);
9 void showArray(const int [], int);
10
11 int main()
12 {
13     // Array of unsorted values
14     int values[6] = {7, 2, 3, 8, 9, 1};
15
16     // Display the values.
17     cout << "The unsorted values are:\n";
18     showArray(values, 6);
19
20     // Sort the values.
21     sortArray(values, 6);
22
23     // Display them again.
24
25     cout << "The sorted values are: \n";
26     showArray(values, 6);
27
28     return 0;
29 }
30
31 //****************************************************************
32 // Definition of function sortArray
33 // This function performs an ascending order bubble sort on
34 // array. size is the number of elements in the array.
35 //****************************************************************
36
37 void sortArray(int array[], int size)
38 {
39     bool swap;
40     int temp;
41
42     do
43     {
44         swap = false;
45         for (int count = 0; count < (size - 1); count++)
46         {
47             if (array[count] > array[count + 1])
48             {
49                 temp = array[count];
50                 array[count] = array[count + 1];
51                 array[count + 1] = temp;
52                 swap = true;
53             }
54         }
55     } while (swap);
56 }
57
58 //****************************************************************
59 // Definition of function showArray.
60 // This function displays the contents of array. size is the
61 // number of elements.
62 //****************************************************************
63
64 void showArray(const int array[], int size)
65 {
66     for (int count = 0; count < size; count++)
67         cout << array[count] << " ";
68     cout << endl;
69 }
```

### Program Output

The unsorted values are:
7 2 3 8 9 1
The sorted values are:
1 2 3 7 8 9

## The Selection Sort

The bubble sort is inefficient for large arrays because items only move by one element at a time. The selection sort, however, usually performs fewer exchanges because it moves items immediately to their final position in the array. It works like this: The smallest value in the array is located and moved to element 0. Then the next smallest value is located and moved to element 1. This process continues until all of the elements have been placed in their proper order.

Let's see how the selection sort works when arranging the elements of the following array:

| 5 | 7 | 2 | 8 | 9 | 1 |
|---|---|---|---|---|---|
| Element 0 | Element 1 | Element 2 | Element 3 | Element 4 | Element 5 |

The selection sort scans the array, starting at element 0, and locates the element with the smallest value. The contents of this element are then swapped with the contents of element 0. In this example, the 1 stored in element 5 is swapped with the 5 stored in element 0. After the exchange, the array would appear as

| 1 | 7 | 2 | 8 | 9 | 5 |
|---|---|---|---|---|---|
| Element 0 | Element 1 | Element 2 | Element 3 | Element 4 | Element 5 |

The algorithm then repeats the process, but because element 0 already contains the smallest value in the array, it can be left out of the procedure. This time, the algorithm begins the scan at element 1. In this example, the contents of element 2 are exchanged with those of element 1. The array would then appear as

| 1 | 2 | 7 | 8 | 9 | 5 |
|---|---|---|---|---|---|
| Element 0 | Element 1 | Element 2 | Element 3 | Element 4 | Element 5 |

Once again the process is repeated, but this time the scan begins at element 2. The algorithm will find that element 5 contains the next smallest values. This element's contents are exchanged with those of element 2, causing the array to appear as

| 1 | 2 | 5 | 8 | 9 | 7 |
|---|---|---|---|---|---|
| Element 0 | Element 1 | Element 2 | Element 3 | Element 4 | Element 5 |

Next, the scanning begins at element 3. Its contents are exchanged with those of element 5, causing the array to appear as

| 1 | 2 | 5 | 7 | 9 | 8 |
|---|---|---|---|---|---|
| Element 0 | Element 1 | Element 2 | Element 3 | Element 4 | Element 5 |

At this point there are only two elements left to sort. The algorithm finds that the value in element 5 is smaller than that of element 4, so the two are swapped. This puts the array in its final arrangement:

| 1 | 2 | 5 | 7 | 8 | 9 |
|---|---|---|---|---|---|
| Element 0 | Element 1 | Element 2 | Element 3 | Element 4 | Element 5 |
