```
{
    elemType temp = list[index];
    list[index] = list[index + 1];
    list[index + 1] = temp;
    isSorted = false;
}
}
```

b. Using the algorithm given in part (a), find the number of iterations that are needed to sort the following list: (6) 65, 14, 52, 43, 75, 25, 80, 90, 95

10. Sort the following list using the bubble sort algorithm as discussed in this chapter. Show the list after each iteration of the outer for loop. (7) 46, 58, 16, 25, 83, 98, 8, 70, 5, 62

11. Assume the following list of keys: 2, 5, 18, 32, 4, 16, 28

The first four keys are in order. To move 4 to its proper position using the insertion sort algorithm as described in this chapter, exactly how many key comparisons are executed? (9)

12. Assume the following list of keys: 12, 38, 45, 50, 55, 5, 30

The first five keys are in order. To move 5 to its proper position using the insertion sort algorithm as described in this chapter, exactly how many key comparisons are executed? (9)

13. Assume the following list of keys: 90, 12, 2, 80, 55, 11, 17, 15, 58, 98, 36

This list is to be sorted using the insertion sort algorithm as described in this chapter for array-based lists. Show the resulting list after seven passes of the sorting phase—that is, after seven iterations of the for loop. (9)

14. Recall the insertion sort algorithm (contiguous version) as discussed in this chapter. Assume the following list of keys: 30, 20, 35, 27, 96, 82, 56, 60, 48, 75, 5, 80

Exactly how many key comparisons are executed to sort this list using the insertion sort algorithm? (9)

15. Suppose that L is a list of 10,000 elements. Find the average number of comparisons made by bubble sort, selection sort, and insertion sort to sort L. (7, 8, 9)

16. Let L be a list of 1024 distinct elements. Suppose L is sorted using a comparison-based algorithm. In the worst case, what is the minimum number of key comparisons to sort L? (10)