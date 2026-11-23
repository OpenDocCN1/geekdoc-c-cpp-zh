```
//Swap when a parent is greater then a child. it will give min heap.
int compare(int parentVal, int childVal)
{
    return (parentVal < childVal);
}
```

```
int main()
{
    int a[10] = { 4, 5, 3, 2, 6, 7, 11, 8, 9, 10 };
    heapSort(a, sizeof(a) / sizeof(int));
}
```

| Data structure | Array |
|---|---|
| Worst Case Time Complexity | **O(nlogn)** |
| Best Case Time Complexity | **O(nlogn)** |
| Average Time Complexity | **O(nlogn)** |
| Space Complexity | **O(1)** |

Note: Heap-Sort is not a Stable sort and do not require any extra space for sorting a list.