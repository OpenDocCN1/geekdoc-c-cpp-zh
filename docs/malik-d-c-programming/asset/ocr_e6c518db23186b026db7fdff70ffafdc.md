are in the list? (Recall that comparisons mean item comparisons, not index comparisons.) (1, 2)
i. 48 ii. 70 iii. 92 iv. 4

4. Consider the following list:
5, 12, 25, 32, 38, 46, 58, 62, 85, 90, 97, 105, 110
Using the binary search as described in this chapter, how many comparisons are required to find whether the following items are in the list? Show the values of first, last, and middle and the number of comparisons after each iteration of the loop. (3)
a. 32 b. 20 c. 105 d. 60

5. Suppose that L is a sorted list of 4096 elements. What is the maximum number of comparisons made by the binary search algorithm, given in this chapter, to determine if an item is in L? (3)

6. Each of the following expressions represents the number of operations for certain algorithms. What is the order of each of these expressions? (4)
a. n^2 + 6n + 4 b. 5n^2 + 2n + 8 c. (n^2 + 1) (3n + 5) d. 5(6n + 4)

7. Let L be a sorted list of size 1000. In the worst case, to determine whether an element x is in L, what is the minimum number of comparisons made by a comparison-based search algorithm? (5)

8. Sort the following list using the bubble sort algorithm as discussed in this chapter. Show the list after each iteration of the outer for loop. (7)
38, 60, 43, 5, 70, 58, 15, 10

9. a. The number of comparisons in the best case of a bubble sort algorithm, as given in this chapter, is O(n^2). Show that the following version of the bubble sort algorithm reduces the number of comparisons in the best case of the bubble sort algorithm to O(n). (6)

```
//list - list to be sorted
//elemType - type of the list elements
//length - length of the list
bool isSorted = false;
for (int iteration = 1; (iteration < length) && !isSorted;
iteration++)
{
    isSorted = true; //assume that the sublist is sorted
    for (int index = 0; index < length - iteration; index++)
    {
        if (list[index] > list[index + 1])
```