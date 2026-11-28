# 10. List Sort

Modify the list class you created in the previous programming challenges by adding a member function that will sort the list into ascending order by the numeric value of the item stored in the node.

```
void sort( );
```

You should sort the list by moving pointers rather than by copying or swapping the contents of the nodes.

# 11. Generation of Subsets

Adopt the following strategy to construct the list of all subsets of the set of the integers 1, 2, ... n. Use an STL vector to represent a single subset of integers, and use an STL list of vectors to represent a list of subsets. Start with a list L0 of one empty vector; then L0 represents the list of all subsets of the empty set. Now suppose that you have created the list Lk-1 of all subsets of 1, 2, ..., k-1. To form the list Lk of all subsets of 1, 2, ... k create an empty list L, and then for each vector v in Lk-1, add both v and v + [k] to L. Finally, set Lk to L. (Here by v + [k] we mean the result of adding the integer k to the vector v.) Test your program for all values of n <= 4.

# 12. Recursive Generation of Subsets

Solve the problem of Programming Challenge 11 by using recursion. Do this by writing a recursive function that takes an integer parameter n and returns a list of all subsets of the set 1, 2 ..., n.

# 13. Running Back

Program 17-11 makes a person run from across the screen, starting near the left edge of the screen and ending near the right edge. Modify the program so that the person turns around and runs back to the starting point.