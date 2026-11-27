worst case complexity: The computational problem to be solved is to arrange a set of n integers into ascending order.

```
INPUT: An array a[] of n integers
SIZE OF INPUT: The number n of array entries
OUTPUT: The array a[ ] rearranged so that a[0] <= a[1] <= ... <= a[n-1]
```

The algorithm we will use is a modification of the selection sort algorithm introduced earlier in this chapter. This version scans for the largest element (instead of the smallest) and moves it to the end in each pass.

# Algorithm 4

```
for (k = n-1; k >= 1; k--)
j = 0; // Position of largest element to be sorted
Determine position j of largest value among a[0]...a[k]
swap a[j] with a[k]
end for
```

To analyze the complexity of this algorithm, let's begin by determining the number of array entry comparisons it makes when sorting an array of n entries. These comparisons occur in step 3. Step 3 is clearly not a basic step, as it requires time proportional to k, and k varies with each iteration of the loop. To better see what is going on, let's restate step 3 using operations that are basic.

```
INPUT: array a[0..k] of k + 1 entries
SIZE OF INPUT: number k + 1 of array entries
```

```
3.0. p = 0; // Position of largest value in unsorted part of the array
3.1. For k = 1 to n-1 do
3.2. For j = 1 to k do
3.3. If a[p] < a[j] Then
3.4. p = j
3.5. End For
3.6. End For
```