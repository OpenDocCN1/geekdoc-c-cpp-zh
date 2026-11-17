```
while (left <= right)
{
    int mid = left + (right - left) / 2;
    if (sortedArray[mid] == target)
    {
        return mid; // Found the target element
    }
    else if (sortedArray[mid] < target)
    {
        left = mid + 1; // Search the right half
    }
    else
    {
```