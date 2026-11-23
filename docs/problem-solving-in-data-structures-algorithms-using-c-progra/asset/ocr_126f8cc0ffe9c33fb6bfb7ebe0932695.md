```
15.         lower++;
16.         }
17.         while (arr[upper] > pivot)
18.         {
19.             upper--;
20.         }
21.         if (lower < upper)
22.         {
23.             swap(arr,upper,lower);
24.         }
25.         }
26.         swap(arr, upper, start);//upper is the pivot position
27.         quickSortUtil (arr, start, upper - 1); //pivot -1 is the upper for
28.         left sub array.
29.         quickSortUtil (arr, upper + 1, stop); // pivot + 1 is the lower
30.         for right sub array.
    }
```

+   - The space required by Quick-Sort is very less, only O(nlogn) additional space is required.
+   - Quicksort is not a stable sorting technique, so it might change the occurrence of two similar elements in the list while sorting.

# Complexity Analysis:

| Worst Case Time Complexity | O(n²) |
| Best Case Time Complexity | O(nlogn) |
| Average Time Complexity | O(nlogn) |
| Space Complexity | O(nlogn) |
| Stable Sorting | No |