search item is consistently found in the array. (N/2 is the average number of comparisons. The maximum number of comparisons is always N.)

When the linear search fails to locate an item, it must make a comparison with every element in the array. As the number of failed search attempts increases, so does the average number of comparisons. When it can be avoided the linear search should not be used on large arrays if speed is important.

# The Binary Search

![](bbox=[0.05, 0.43, 0.14, 0.52])

# Performing a Binary Search

The binary search is a clever algorithm that is much more efficient than the linear search. Its only requirement is that the values in the array be in order. Instead of testing the array’s first element, the binary search starts by testing the middle element. If that element happens to contain the desired value, then the search is over. Otherwise, the value in the middle element is either greater than or less than the value being searched for. If it is greater than the desired value then the value being searched for must be stored in the first half of the array. (If it is less than the desired value then it must be stored in the second half of the array.) Again, if it is in the list will be found somewhere in the last half of the array. In either case, half of the array’s elements have been eliminated from further searching.

If the desired value wasn’t found in the middle element, the procedure is repeated for the half of the array that potentially contains the value. For instance, if the last half of the array is to be searched, the algorithm immediately tests its