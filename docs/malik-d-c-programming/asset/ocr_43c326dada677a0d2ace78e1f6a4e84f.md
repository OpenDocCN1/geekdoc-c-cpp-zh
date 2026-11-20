Suppose list[0..n - 1] is a list of n elements, indexed 0 to n - 1. We want to rearrange, that is, sort, the elements of list in increasing order. The bubble sort algorithm works as follows.

In a series of n - 1 iterations, the successive elements list[index] and list[index + 1] of the list are compared. If list[index] is greater than list[index + 1], then the elements list[index] and list[index + 1] are swapped.

It follows that the smaller elements move toward the top, and the larger elements move toward the bottom.

In the first iteration, we consider the list[0..n - 1]. As you will see after the first iteration, the largest element of the list is moved to the last position, which is position n - 1, in the list. In the second iteration, we consider the list[0..n - 2]. After the second iteration, the second largest element in the list is moved to the position n - 2, which is second to the last position in the list. In the third iteration, we consider the list[0...n - 3], and so on. As you will see, after each iteration, the size of the unsorted portion of the list shrinks.

Consider the list[0..4] of five elements, as shown in Figure 18-6.

![](bbox=[0.2, 0.48, 0.9, 0.65])

FIGURE 18-6 List of five elements

# **Iteration 1:** Sort list[0...4]. Figure 18-7 shows how the elements of list get rearranged in the first iteration.

![](bbox=[0.2, 0.76, 0.9, 0.91])

FIGURE 18-7 Elements of list during the first iteration