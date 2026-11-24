Notice that this algorithm works even if the list is empty. When the list is empty, length is 0 and the body of the While loop is not entered. Thus item is stored into data[0], and length is incremented to 1. Does the algorithm work if item is the smallest? The largest? Let's see: if item is the smallest, the loop is executed length times, and index is -1. Thus item is stored into position 0, where it belongs. If item is the largest, the loop body is not entered. The value of index is still length-1, so item is stored into data[length], where it belongs.

Are you surprised that the general case also takes care of the special cases? This situation does not happen all the time, but it occurs often enough that it is good programming practice to start with the general case. If we begin with the special cases, we usually generate a correct solution, but we may not realize that we don't need to handle the special cases separately. So begin with the general case, then treat as special cases only those situations that the general case does not handle correctly.

This algorithm is the basis for another general-purpose sorting algorithm—an insertion sort, in which values are inserted one at a time into a list that was originally empty. The insertion sort is often used when input data must be sorted; each value is put into its proper place as it is read. We use this technique in the Problem-Solving Case Study at the end of this chapter.

# Sequential Search

When we search for an item in an unsorted list, we won't discover that the item is missing until we reach the end of the list. If the list is already sorted, we know that an item is missing when we pass the place where it should be in the list. For example, suppose a list contains these values:

+   7
+   11
+   13
+   76
+   98
+   102

If we are looking for 12, we need only compare 12 with 7, 11, and 13 to know that 12 is not in the list.

If the search item is greater than the current list component, we move on to the next component. If the item is equal to the current component, we have found what we are looking for. If the item is less than the current component, then we know that it is not in the list. In either of the last two cases, we stop looking. We can retrain this process algorithmically with the following code, in which found is set to true if the search item was found:

```
// Sequential search in a sorted list
index = 0;
while (index < length && item > data[index])
index++;
found = (index < length && item == data[index]);
```