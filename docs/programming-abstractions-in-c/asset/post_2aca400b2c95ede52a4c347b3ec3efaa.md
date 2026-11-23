
But the right side of this inequality is simply \(N^2\), which means that

\(\frac{N^2 + N}{2} \le N^2\)

for all values of \(N \ge 1\), as required by the definition.

You can use a similar argument to show that any polynomial of degree \(k\), which can be expressed in general terms as

\(a_k N^k + a_{k-1} N^{k-1} + a_{k-2} N^{k-2} + \dots + a_2 N^2 + a_1 N + a_0\)

is \(O(N^k)\). To do so, your goal is to find constants \(C\) and \(N_0\) so that

\(a_k N^k + a_{k-1} N^{k-1} + a_{k-2} N^{k-2} + \dots + a_2 N^2 + a_1 N + a_0 \le C \times N^k\)

for all values of \(N \ge N_0\).

As in the preceding example, start by letting \(N_0\) be 1. For all values of \(N \ge 1\), each successive power of \(N\) is at least as large as its predecessor, so

\(N^k \ge N^{k-1} \ge N^{k-2} \ge \dots \ge N \ge 1\)

This property in turn implies that

\(a_k N^k + a_{k-1} N^{k-1} + a_{k-2} N^{k-2} + \dots + a_1 N + a_0\)
\(\le |a_k| N^k + |a_{k-1}| N^k + |a_{k-2}| N^k + \dots + |a_1| N^k + |a_0| N^k\)

where the vertical bars surrounding the coefficients on the right side of the equation indicate absolute value. By factoring out \(N^k\), you can simplify the right side of this inequality to

\((|a_k| + |a_{k-1}| + |a_{k-2}| + \dots + |a_1| + |a_0|) N^k\)

Thus, if you define the constant \(C\) to be

\(|a_k| + |a_{k-1}| + |a_{k-2}| + \dots + |a_1| + |a_0|\)

you have established that

\(a_k N^k + a_{k-1} N^{k-1} + a_{k-2} N^{k-2} + \dots + a_2 N^2 + a_1 N + a_0 \le C \times N^k\)

This result proves that the entire polynomial is \(O(N^k)\).

If all this mathematics scares you, try not to worry. It is much more important for you to understand what big-O means in practice than it is to follow all the steps in the formal derivation.

## 10.3 Recursion to the rescue

At this point, you know considerably more about complexity analysis than you did when you started the chapter. However, you are no closer to solving the practical problem of how to write a sorting algorithm that is more efficient for large vectors. The selection sort algorithm is clearly not up to the task, because the running time increases in proportion to the square of the input size. The same is true for most sorting algorithms that process the elements of the vector in a linear order. To develop a better sorting algorithm, you need to adopt a qualitatively different approach.

### The power of divide-and-conquer strategies

Oddly enough, the key to finding a better sorting strategy lies in recognizing that the quadratic behavior of algorithms like selection sort has a hidden virtue. The basic characteristic of quadratic complexity is that, as the size of a problem doubles, the running time increases by a factor of four. The reverse, however, is also true. If you divide the size of a quadratic problem by two, you decrease the running time by that same factor of four. This fact suggests that dividing a vector in half and then applying a recursive divide-and-conquer approach might reduce the required sorting time.

To make this idea more concrete, suppose you have a large vector that you need to sort. What happens if you divide the vector into two halves and then use the selection sort algorithm to sort each of those pieces? Because selection sort is quadratic, each of the smaller vectors requires one quarter of the original time. You need to sort both halves, of course, but the total time required to sort the two smaller vectors is still only half the time that would have been required to sort the original vector. If it turns out that sorting two halves of a vector simplifies the problem of sorting the complete vector, you will be able to reduce the total time substantially. More importantly, once you discover how to improve performance at one level, you can use the same algorithm recursively to sort each half.

To determine whether a divide-and-conquer strategy is applicable to the sorting problem, you need to answer the question of whether dividing a vector into two smaller vectors and then sorting each one helps to solve the general problem. As a way to gain some insight into this question, suppose that you start with a vector containing the following eight elements:

| vec | 56 | 25 | 37 | 58 | 95 | 19 | 73 | 30 |
|---|---|---|---|---|---|---|---|---|
| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |

If you divide this vector of eight elements into two vectors of length four and then sort each of those smaller vectors—remember that the recursive leap of faith means you can assume that the recursive calls work correctly—you get the following situation in which each of the smaller vectors is sorted:

| v1 | 25 | 37 | 56 | 58 |
|---|---|---|---|---|
| 0 | 1 | 2 | 3 |

| v2 | 19 | 30 | 73 | 95 |
|---|---|---|---|---|
| 0 | 1 | 2 | 3 |

How useful is this decomposition? Remember that your goal is to take the values out of these smaller vectors and put them back into the original vector in the correct order. How does having these smaller sorted vectors help you in accomplishing that goal?

### Merging two vectors

As it happens, reconstructing the complete vector from the smaller sorted vectors is a much simpler problem than sorting itself. The required technique, called *merging*, depends on the fact that the first element in the complete ordering must be either the first element in **v1** or the first element in **v2**, whichever is smaller. In this example, the first element you want in the new vector is the 19 in **v2**. If you add that element to an empty vector **vec** and, in effect, cross it out of **v2**, you get the following configuration:

![](img/0b1a45d6f24e03accf8c3b950de16661_457_0.png)

Once again, the next element can only be the first unused element in one of the two smaller vectors. You compare the 25 from **v1** against the 30 in **v2** and choose the former:

![](img/0b1a45d6f24e03accf8c3b950de16661_458_0.png)

You can easily continue this process of choosing the smaller value from v1 or v2 until you have reconstructed the entire vector.

### The merge sort algorithm

The merge operation, combined with recursive decomposition, gives rise to a new sorting algorithm called merge sort, which you can implement in a straightforward way. The basic idea of the algorithm can be outlined as follows:

- 1. Check to see if the vector is empty or has only one element. If so, it must already be sorted. This condition defines the simple case for the recursion.
- 2. Divide the vector into two smaller vectors, each of which is half the size.
- 3. Sort each of the smaller vectors recursively.
- 4. Clear the original vector so that it is again empty.
- 5. Merge the two sorted vectors back into the original one.

The code for the merge sort algorithm, shown in Figure 10-3, divides neatly into two functions: sort and merge. The code for sort follows directly from the outline of the algorithm. After checking for the special case, the algorithm divides the original vector into two smaller ones, v1 and v2. As soon as the code for sort has copied all of the elements into either v1 or v2, the rest of the function sorts these vectors recursively, clears the original vector, and then calls merge to reassemble the complete solution.

Most of the work is done by the merge function, which takes the destination vector, along with the smaller vectors v1 and v2. The indices p1 and p2 mark the progress through each of the subsidiary vectors. On each cycle of the loop, the function selects an element from v1 or v2—whichever is smaller—and adds that value to the end of vec. As soon as the elements in either of the two smaller vectors are exhausted, the function can simply copy the elements from the other vector without bothering to test them. In fact, because one of these vectors is already exhausted when the first while loop exits, the function can simply copy the rest of each vector to the destination. One of these vectors will be empty, and the corresponding while loop will therefore not be executed at all.
