The two “halves” meet at splitPoint, the index of the last item that is less than or equal to splitVal. Note that we don’t know the value of splitPoint until the splitting process is complete. We can then swap splitVal [data[first]] with the value at data[split].

| smaller data | | | larger data | | | |
|---|---|---|---|---|---|---|---|
| 6 | 8 | 9 | 10 | 14 | 20 | 60 | 11 |
| [first] | | | [splitPoint] | | | | [last] |

Our recursive calls to QuickSort use this index (splitPoint) to reduce the size of the problem in the general case.

QuickSort(first, splitPoint-1) sorts the left “half” of the data; Quicksort(splitPoint+1, last) sorts the right “half” of the data. (Note that the “halves” are not necessarily the same size.) splitVal is already in its correct position in data[splitPoint].

What is the base case? When the segment being examined has only one item, we do not need to go on. So “there is more than one item in data[first]..data[last]” translates into “if (first < last)”. We can now code the function QuickSort.

```
template<class ItemType>
void QuickSort(ItemType data[], int first, int last)
// Pre: ComparedTo has been defined on ItemType
// Post: data are sorted
{
   if (first < last)
   {
      int splitPoint;
      Split(data, first, last, splitPoint);
      // data[first]..data[splitPoint-1] <= splitVal
      // data[splitPoint] = splitVal
      // data[splitPoint+1]..data[last] > splitVal
      QuickSort(data, first, splitPoint-1);
      QuickSort(data, splitPoint+1, last);
   }
}
```

Now we must find a way to get all of the elements that are equal to or less than splitVal on one side of splitVal and all of the elements that are greater than splitVal on the other side. We do so by moving a pair of the indexes toward the middle of the data, looking for items that are on the wrong side of the split point. When we find pairs that are on the wrong side, we swap them and continue working our way into the middle of the data.

FIGURE 18.7A shows the initial state of the array to be sorted. We start out by moving first to the right, toward the middle, comparing data[first] to splitVal. If data[first] is less or equal to splitVal, we keep incrementing first; otherwise, we leave first where it is and begin moving last toward the middle. (See FIGURE 18.7b).