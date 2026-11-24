+   6. In a selection sort, what is accomplished by the inner loop each time it executes?
+   7. If the GetLength operation associated with a sorted list returns 43, and we then call the Delete operation for the list, passing it a value that matches the 21st item in the list:
+   a. What is the index of the component that is deleted?
+   b. What is the index of the component that takes its place?
+   c. What does the Length operation return after the deletion?
+   d. How many components in the list change their positions as a result of the deletion?
+   8. On average, a sequential search of a sorted list takes the same number of iterations as searching an unsorted list. True or false?
+   9. We should use a binary search for large sorted lists, but a sequential search is more efficient when a list has few components. True or false?
+   10. What is the log (base 2) of 32?
+   11. Why don't we need a separate sorting operation in a sorted list ADT?
+   12. A sorted list contains 16 elements, and the binary search operation is called with a value that matches the 12th value in the list. How many iterations does it take for the binary search to find this match?
+   13. Is the class Entry, as defined in this chapter, mutable?
+   14. Is OurSortedList class mutable?

# Programming Warm-Up Exercises

+   1. Write a C++ Boolean function named Deleted that has three parameters: someItem (of type ItemType as used in this chapter), oldList, and newList (both of type List as defined in this chapter). The function returns true if someItem is found in oldList, but is not present in newList.
+   2. The List type in this chapter allows us to store only one copy of an item in the list. Sometimes it is useful to have a list in which an item can appear any number of times. Change the implementation of the Insert function so that it adds an item to the list any time it is inserted.
+   3. What is wrong with the following code segment, and what must be changed in type List to make it work correctly?
+   List inVals;
+   for (int count = 1; count <= 150; count++)
+   {
+   cin >> inVal;
+   inVals.Insert(inVal);
+   }
+   4. We would like to add a DeleteAll function to the List type from Exercise 2 that deletes all occurrences of an item from a list. Write the code that must be added to the specification file for the type to enable us to add this function.
+   5. Write the implementation of the DeleteAll function as described in Exercise 4.
+   6. We would like to add a Replace function to the List type in this chapter that takes two parameters, oldItem and newItem of ItemType. The function finds oldItem in the list, deletes it, and inserts newItem in its place. The list is unchanged if oldItem is not present in the list. Write the code that must be added to the specification file for the type to enable us to add this function.