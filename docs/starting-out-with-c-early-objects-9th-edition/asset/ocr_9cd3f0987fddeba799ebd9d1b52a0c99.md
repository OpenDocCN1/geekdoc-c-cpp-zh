# Program 9-2 (continued)

```
int binarySearch(const int array[], int size, int value)
{
   int first = 0,             // First array element
       last = size - 1,       // Last array element
       middle,                // Midpoint of search
       position = -1;         // Position of search value
   bool found = false;        // Flag

   while (!found && first <= last)
   {
      middle = (first + last) / 2;   // Calculate midpoint
      if (array[middle] == value)    // If value is found at mid
      {
         found = true;
         position = middle;
      }
      else if (array[middle] > value) // If value is in lower half
         last = middle - 1;
      else                           // If value is in upper half
         first = middle + 1;
   }
   return position;
}
```

# Program Output with Example Input Shown in Bold

Enter the employee ID you wish to search for: 199[Enter]
ID 199 was found in element 4 of the array.

# The Efficiency of the Binary Search

Obviously, the binary search is much more efficient than the linear search. Every time it makes a comparison and fails to find the desired item, it eliminates half of the remaining portion of the array that must be searched. For example, consider an array with 20,000 elements. If the binary search fails to find an item on the first attempt, the number of elements that remains to be searched is 10,000. If the item is not found on the second attempt, the number of elements that remains to be searched is 5,000. This process continues until the binary search locates the desired value or determines that it is not in the array. With 20,000 elements in the array, this takes a maximum of 15 comparisons. (Compare this to the linear search, which would make an average of 10,000 comparisons!)

Powers of 2 are used to calculate the maximum number of comparisons the binary search will make on an array of any size. (A power of 2 is 2 raised to some integer exponent.) Simply find the smallest power of 2 that is greater than the number of elements in the array. That will tell you the maximum number of comparisons needed to find an element or to determine that it is not present. For example, a maximum of 16 comparisons will be made to find an item in an array of 50,000 elements (2^16 = 65,536), and a maximum of 20 comparisons will be made to find an item in an array of 1,000,000 elements (2^20 = 1,048,576).