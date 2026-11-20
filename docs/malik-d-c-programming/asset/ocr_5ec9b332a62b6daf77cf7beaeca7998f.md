Suppose a list L of length n is to be sorted using bubble sort. Consider the function bubbleSort as given in this chapter. This function contains nested for loops. Because L is of length n, the outer loop executes n - 1 times. For each iteration of the outer loop, the inner loop executes a certain number of times. Let us consider the first iteration of the outer loop. During the first iteration of the outer loop, the number of iterations of the inner loop is n - 1. So there are n - 1 comparisons. Similarly, during the second iteration of the outer loop, the number of iterations of the inner loop is n - 2, and so on. Thus, the total number of comparisons is:

$(n - 1) + (n - 2) + \cdots + 2 + 1 = \frac{n(n-1)}{2} = \frac{1}{2}n^2 - \frac{1}{2}n = O(n^2)$.

In the worst case, the body of the if statement always executes. So in the worst case, the number of assignments is:

$3\frac{(n-1)}{2} = \frac{3}{2}n^2 - \frac{3}{2}n = O(n^2)$.

If the list is already sorted, which is the best case, the number of assignments is 0. It can be shown that, on average, bubble sort makes about $\frac{n(n-1)}{4}$ item assignments. However, the number of comparisons for the bubble sort, as given in this chapter, is always $\frac{n(n-1)}{2}$.

Therefore, to sort a list of size 1000, bubble sort makes about 500,000 key comparisons and about 250,000 item assignments. The next section presents the selection sort algorithm that reduces the number of item assignments.

> Exercise 9 at the end of this chapter gives a version of the bubble sort algorithm in which the number of comparisons in the best case is O(n).

# Bubble Sort Algorithm and the class unorderedArrayListType

The class unorderedArrayListType, designed in Chapter 13, does not contain any sorting algorithm. Now that you know how to implement the bubble sort algorithm, you can learn how to use it in the class unorderedArrayListType.

To use the binary search algorithm within the class unorderedArrayListType, we add the function binary search to this class and call the functions bubbleSort with the appropriate parameters. (Note that we have also added the function to use the binary search algorithm.)

```
template <class elemType>
class unorderedArrayListType: public arrayListType<elemType>
```