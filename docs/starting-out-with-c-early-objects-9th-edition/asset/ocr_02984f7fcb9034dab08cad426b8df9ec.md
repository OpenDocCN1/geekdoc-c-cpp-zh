# Program 9-5 (continued)

```
10 int main()
11 {
12     const int SIZE = 6;
13
14     // Array of unsorted values
15     int values[SIZE] = {5, 7, 2, 8, 9, 1};
16
17     // Display the values
18     cout << "The unsorted values are\n";
19     showArray(values, SIZE);
20
21     // Sort the array
22     selectionSort(values, SIZE);
23
24     // Display the values again
25     cout << "The sorted values are\n";
26     showArray(values, SIZE);
27
28     return 0;
29 }
30 /********************************************************************
31 *                     selectionSort                     *
32 * This function performs an ascending-order selection sort          *
33 * on array. The parameter size holds the number of elements         *
34 * in the array.                                                     *
35 ********************************************************************/
36 void selectionSort(int array[], int size)
37 {
38     int startScan, minIndex, minValue;
39
40     for (startScan = 0; startScan < (size - 1); startScan++)
41     {
42         minIndex = startScan;
43         minValue = array[startScan];
44         for(int index = startScan + 1; index < size; index++)
45         {
46             if (array[index] < minValue)
47             {
48                 minValue = array[index];
49                 minIndex = index;
50             }
51         }
52         array[minIndex] = array[startScan];
53         array[startScan] = minValue;
54     }
55 }
56 /********************************************************************
57 *                     showArray                     *
58 * This function displays the contents of array. The                 *
59 * parameter size holds the number of elements in the array.         *
60 ********************************************************************/
61
```