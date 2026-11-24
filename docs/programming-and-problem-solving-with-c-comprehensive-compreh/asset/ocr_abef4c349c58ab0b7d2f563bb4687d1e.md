it?

```
while (index < length && item != data[index])
```

+   5. The following statements are supposed to swap two values in an array, but they are in the wrong order. Rearrange them into the proper order.

```
data[value2] = temp;
data[value1] = data[value2];
temp = data[value1];
```

+   6. In a selection sort, what is accomplished by the inner loop each time it executes?

+   7. If the **GetLength** operation associated with a sorted list returns 43, and we then call the **Delete** operation for the list, passing it a value that matches the 21st item in the list. What is the index of the component that is deleted?
+   a. What is the index of the component that takes its place?
+   b. What does the **Length** operation return after the deletion?
+   c. How many components in the list change their positions as a result of the deletion?

+   8. On average, a sequential search of a sorted list takes the same number of operations as searching an unsorted list. True or false?

+   9. We should use a binary search for large sorted lists, but a sequential search is more efficient when a list has few components. True or false?

+   10. What is the log (base 2) of 32?

+   11. Why don't we need a separate sorting operation in a sorted list ADT?

+   12. A sorted list contains 16 elements, and the binary search operation is called with a value that matches the 12th value in the list. How many iterations does it take for the binary search to find this match?

+   13. Is the class Entry, as defined in this chapter, mutable?

+   14. Is our SortedList class mutable?

# Programming Warm-Up Exercises

+   1. Write a C++ Boolean function named **Deleted** that has three parameters: **someItem** (of type **ItemType** as used in this chapter), **oldList**, and **newList** (both of type **List** as defined in this chapter). The function returns **true** if **someItem** is found in **oldList**, but is not present in **newlist**.