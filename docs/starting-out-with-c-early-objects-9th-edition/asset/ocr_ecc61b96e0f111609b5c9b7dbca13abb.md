# Program 14-8 (continued)

```
32 //********************************************************************
33 // quickSort uses the QuickSort algorithm to *
34 // sort arr from arr[start] through arr[end]. *
35 //********************************************************************
36
37 void quickSort(int arr[], int start, int end)
38 {
39   if (start < end)
40   {
41     // Partition the array and get the pivot point
42     int p = partition(arr, start, end);
43
44     // Sort the portion before the pivot point
45     quickSort(arr, start, p - 1);
46
47     // Sort the portion after the pivot point
48     quickSort(arr, p + 1, end);
49   }
50 }
51
52 //********************************************************************
53 // partition rearranges the entries in the array arr from *
54 // start to end so all values greater than or equal to the *
55 // pivot are on the right of the pivot and all values less *
56 // than are on the left of the pivot. *
57 //********************************************************************
58
59 int partition(int arr[], int start, int end)
60 {
61   // The pivot element is taken to be the element at
62   // the start of the subrange to be partitioned
63   int pivotValue = arr[start];
64   int pivotPosition = start;
65
66   // Rearrange the rest of the array elements to
67   // partition the subrange from start to end
68   for (int pos = start + 1; pos <= end; pos++)
69   {
70     if (arr[pos] < pivotValue)
71     {
72       // arr[scan] is the "current" item.
73       // Swap the current item with the item to the
74       // right of the pivot element
75       swap(arr[pivotPosition + 1], arr[pos]);
76       // Swap the current item with the pivot element
77       swap(arr[pivotPosition], arr[pivotPosition + 1]);
78       // Adjust the pivot position so it stays with the
79       // pivot element
80       pivotPosition++;
81     }
82   }
83
84   return pivotPosition;
85 }
```

# Program Output

```
17 53 9 2 30 1 82 64 26 5
1 2 5 9 17 26 30 53 64 82
```