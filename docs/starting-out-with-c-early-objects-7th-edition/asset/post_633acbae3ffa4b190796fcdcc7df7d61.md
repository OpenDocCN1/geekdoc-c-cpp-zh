
INPUT: an integer array a[] of size n
SIZE OF INPUT: The number n of array entries
OUTPUT: An integer sum representing the total sum of the values stored in the array

Notice that the word INPUT used this way does not mean a set of data entered by the user, but rather means the form of the data used by the algorithm. Similarly, OUTPUT means the form of data displayed this way does not mean output displayed on the computer screen by a program. It means the result created by the algorithm that solves the problem. Because we have assumed all the array entries are of some fixed size, such as 32 or 64 bits, the number n of elements in the array is a good measure of input size.

Once a computational problem has been described, there can be many different algorithms designed to solve it. Some, of course, are better than others, as we will soon see. Here is one possible algorithm for solving the computational problem just described. Notice that it is expressed in pseudocode, rather than in C++ or any other particular programming language.

### Algorithm 1

```
1. sum = 0; //array index
2. i = 0;
3. While i < n do
4. sum = sum + a[i]
5. i = i + 1
6. End While
```

## Complexity of Algorithms

We can measure the complexity of an algorithm that solves a computational problem by determining the number of basic steps it requires for an input of size n. Let's count the number of steps required by Algorithm 1. The algorithm consists of two statements on lines 1 and 2 that are each executed once and two statements inside a loop on lines 4 and 5 that will execute once each time the loop iterates. Recall that because the statements on lines 1 and 2 perform basic operations, they take a constant number of steps and counted as one basic operation. Let's call this operation A. Also, because both statements in the loop execute in constant time, independently of the size of n, they are also basic operations. Since the loop body contains only basic operations, we can say that the time to execute a single iteration of the loop is also constant, and not dependent on the size of n. This allows us to count each loop iteration as a single basic operation. Let's call this operation B.

Operation A executes only one time, regardless of how big n is. Operation B executes once each time the loop iterates. Since the loop iterates n times, Operation B is executed n times. Thus, the total number of operations performed is 1 + n. When n = 10, for example, 11 operations are performed. When n = 1000, 1001 operations are performed. When n = 10,000, the number of operations performed is 10,001. Notice that as n becomes large, the 1 becomes insignificant and the number of operations performed is approximately n. We therefore say that the algorithm requires execution time proportional to n to process an input set of size n.

There is another way we could look at Algorithm 1 and determine how many operations it requires. The crucial operation in summing the values in an array is the addition of each value to the variable sum. This operation occurs once in line 4, and there are as many additions of array values as there are loop iterations.

Thus, we could get the same result by just counting the number of elements. It turns out that for most algorithms, it is sufficient to identify and count only one or two basic operations that are in some way crucial to the problem being solved. For example, in many array searching and sorting algorithms, it is sufficient to just count the number of comparisons between array elements.

The array-summing algorithm just considered is particularly simple to analyze because it performs the same amount of work for all input sets of a given size.

This is not the case with all algorithms. Consider the linear search algorithm introduced earlier in this chapter. It searches through an array of values looking for one that matches a search key. Let's call the key we are looking for X. The input to the search algorithm is the array of n values and the key value X. The output of the algorithm is the subscript of the array location where the value was located, or if it is not found, the determination that the loop control variable has become larger than the number of elements in the array argument. Formally, the problem can be stated like this:

- INPUT: An integer array a[] of size n, and an integer X
- SIZE OF INPUT: The number n of array entries
- OUTPUT: An integer k in the range 0 <= k <= n - 1 such that a[k] == X, or k = n

Algorithm 2, shown here, uses the linear search algorithm to solve the problem.

```
Algorithm 2:
1: k = 0
2: While k < n and a[k] != X do
3: k = k + 1
```

This algorithm starts at one end and searches sequentially through the array. The algorithm stops as soon as it finds the given item X or when no more items are left in the array. The algorithm may stop after making only one comparison (X is found in the first entry examined), or it may not stop until it has made n comparisons (X is found in the last place examined or is not in the array). In fact, the algorithm requires, on the average, approximately (n+1)/2 comparisons to find any value from 1 to n. In cases where an algorithm may perform different amounts of work for different inputs of the same size, it is common to measure the efficiency of the algorithm by the work done on an input of size n that requires the most work. This case is called the worst case of the algorithm by its worst-case complexity function.

## Worst Case Complexity of Algorithms

The worst-case complexity function f(n) of an algorithm is the number of steps it performs on an input of size n that requires the most work. It gives an indication of the longest time the algorithm will ever take to solve an instance of size n, and is a good measure of efficiency to use when we are looking for a performance guarantee.

Here we determine the worst-case complexity of binary search, which was introduced earlier in this chapter. This algorithm is used to locate an item X in an array sorted in ascending order. The worst case occurs when X is not found in the array. In this case, as we will see, the algorithm performs L + 1 steps, where L is the number of loop iterations.

Here is the binary search algorithm to search an array of n elements.

### Algorithm 3

```
1: first = 0
2: last = n - 1 // n - 1 is the subscript of the last element
3: found = false
4: position = -1
5: while first <= last
6:     middle = (first + last) / 2
7:     if x = middle then
8:         found = true
9:         position = middle
10:     else if x < middle then
11:         last = middle - 1
12:     else if x > middle then
13:         first = middle + 1
14:     end if
15: end while
16: // when the value matching x was found, position holds -1
17: // the value was not found.
```

The algorithm consists of some initialization of variables followed by a loop. The initialization requires constant time, and can therefore be considered to be one basic operation. Likewise, each iteration of the loop is a basic step because increasing the number of entries in the array does not increase the amount of time required by a single iteration of the loop. This shows that the running time of the binary search algorithm is L + 1. Now L is approximately equal to the integer part of logn, the logarithm of n to the base 2. To see this, notice that the size of the array to be searched is initially n, and each iteration reduces the size of the remaining portion of the array by half. Because binary search iteration performs at most two comparisons, binary search performs a total of 2 logn comparisons. We can summarize our findings as follows:

> In the worst case, binary search requires time proportional to logn.

Let's look at one more algorithm to determine its worst case complexity: The computational problem to be solved is to arrange a set of n integers into ascending order.

INPUT: An array a[] of n integers
SIZE OF INPUT: The number n of array entries
OUTPUT: The array a[] rearranged so that a[0] <= a[1] <= ... <= a[n-1]

The algorithm we will use is a modification of the selection sort algorithm introduced earlier in this chapter. This version scans for the largest element (instead of the smallest) and moves it to the end in each pass.

### Algorithm 4

```
for (k = n-1; k >= 1; k--)
j = 0; // Position of largest element to be sorted
Determine position j of largest value among a[0]...a[k]
swap a[j] with a[k]
end for
```

To analyze the complexity of this algorithm, let's begin by determining the number of array entry comparisons it makes when sorting an array of n entries. These comparisons occur in step 3. Step 3 is clearly not a basic step, as it requires time proportional to k, and k varies with each iteration of the loop. To better see what is going on, let's restate step 3 using operations that are basic.

INPUT: array a[0..k] of k + 1 entries
SIZE OF INPUT: number k + 1 of array entries

```
3.0. p = 0; // Position of largest value in unsorted part of the array
3.1. For k = 1 to n-1 do
3.2. For j = 1 to k do
3.3. If a[p] < a[j] Then
3.4. p = j
3.5. End For
3.6. End For
```
