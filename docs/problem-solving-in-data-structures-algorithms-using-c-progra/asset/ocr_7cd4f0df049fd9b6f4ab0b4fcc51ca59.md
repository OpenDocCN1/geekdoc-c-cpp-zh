```
```cpp
else if (arr[mid - 1] < arr[mid] && arr[mid] < arr[mid +
1])/increasing
{
    start = mid + 1;
}
else if (arr[mid - 1] > arr[mid] && arr[mid] > arr[mid +
1])/increasing
{
    end = mid - 1;
}
else
{
    break;
}
}
printf("error");
return 0;
}
```
```

```
```cpp
int BinarySearch(int arr[], int start, int end, int key, int isInc)
{
    int mid;
    if (end < start)
        return -1;
    mid = (start + end) / 2;
    if (key == arr[mid])
        return mid;
    if (isInc && key < arr[mid] ||
        !isInc && key > arr[mid])
    {
        return BinarySearch(arr, start, mid - 1, key, isInc);
    }
    else
    {
        return BinarySearch(arr, mid + 1, end, key, isInc);
    }
}
```
```