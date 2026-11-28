Program 9-5 demonstrates the selection sort function in a complete program.

# Program 9-5

```
1 // This program uses the selection sort algorithm to sort
2 # an array in ascending order.
3 #include <iostream>
4 using namespace std;
5 
6 // Function prototypes
7 void selectionSort(int [], int);
8 void showArray(const int [], int);
9 
10 int main()
11 {
12 const int SIZE = 6;
13 
14 // Array of unsorted values
15 int values[SIZE] = { 5, 7, 2, 8, 9, 1 };
16 
17 // Display the values
18 cout << "The unsorted values are\n";
19 showArray(values, SIZE);
20 
21 // Sort the array
22 selectionSort(values, SIZE);
23 
24 // Display the values again
25 cout << "The sorted values are\n";
26 showArray(values, SIZE);
27 
28 return 0;
29 }
30 ************************************************************************
31 * selectionSort *
32 * This function performs an ascending-order selection sort *
33 * on array. The parameter size holds the number of elements *
34 * in the array. *
35 ************************************************************************/
36 void selectionSort(int array[], int size)
37 {
38 int startScan, minIndex, minValue;
39
```