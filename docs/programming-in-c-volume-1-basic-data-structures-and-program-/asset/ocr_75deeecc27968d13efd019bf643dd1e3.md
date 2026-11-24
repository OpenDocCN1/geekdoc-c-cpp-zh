| Top level pseudo code description | First refinement | Second refinement |
| :--- | :--- | :--- |
| Input a series of positive integers, computer their sum. “~1~” is used to mark the end of all input | Input a number
If the input number is not “~-1~”
1. Add the input number to existing sum
2. Continue inputting data
Output result | Input a number x;
let sum = 0
While (x not equal to -1)
sum = sum + x;
Input x;
Output sum |

Figure 2.12: Computing sum of scores.

The input of this problem is x. The required functionality is to add x to sum, whereas x is not the ending mark. The output is sum.

The actual code of these two problems can be easily written after learning the syntax of C in chapter “Program Statements.”

# Example 2.3 Sorting poker cards

When playing poker, we want the cards to be sorted in order after we have drawn all cards. We may sort our cards as follows. Suppose we draw a 9 followed by a 3. As 3 is smaller than 9, we put it in front of 9. We then draw a 4 and put it behind 3 because 4 is larger. We then draw a 2 and put it in front of 3 and so on.

This kind of sorting is called straight insertion sort in classic sorting algorithms. The basic idea is that it is to split the list to be sorted into two lists: one is the sorting list and the other is the list to be sorted. We then insert every single element from the list to be sorted into the sorted list until there is nothing left. Figure 2.13 gives an example of straight insertion sort. In step 3 of this example, the sorted list from step 2 contains 3 and 9 and the element to be inserted is 4. Because 4 is between 3 and 9, the new sorted list should be “3, 4, 9”. There are eight elements in total, so we need seven such operations.

| Step | Sorted list |
| :--- | :--- |
| 1 | 9 |
| 2 | 3 9 |
| 3 | 3 4 9 |
| 4 | 2 3 4 9 |
| 5 | 2 3 4 6 9 |
| 6 | 2 3 4 6 7 9 |
| 7 | 1 2 3 4 6 7 9 |
| 8 | 1 2 3 4 5 6 7 9 |

| List to be sorted |
| :--- |
| 9 3 4 2 6 7 5 1 |
| 3 4 2 6 7 5 1 |
| 4 2 6 7 5 1 |
| 2 6 7 5 1 |
| 6 7 5 1 |
| 7 5 1 |
| 5 1 |
| 1 |

Figure 2.13: Straight insertion sort.

When we start sorting, we may consider the first element as the first sorted list. Note that the implementation operates on the original memory space of the number list. In other words, we do not need temporary space for the lists. Instead, it suffices to use extra space of only one element.