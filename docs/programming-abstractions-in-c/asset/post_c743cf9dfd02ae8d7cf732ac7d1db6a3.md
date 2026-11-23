
### FIGURE 10-3 Implementation of the merge sort algorithm

```
/*
 * Function: sort
 *
 * This function sorts the elements of the vector into increasing order
 * using the merge sort algorithm, which consists of the following steps:
 *
 * 1. Divide the vector into two halves.
 * 2. Sort each of these smaller vectors recursively.
 * 3. Merge the two vectors back into the original one.
 */

void sort(Vector<int> & vec) {
    int n = vec.size();
    if (n <= 1) return;
    Vector<int> v1;
    Vector<int> v2;
    for (int i = 0; i < n; i++) {
        if (i < n / 2) {
            v1.add(vec[i]);
        } else {
            v2.add(vec[i]);
        }
    }
    sort(v1);
    sort(v2);
    vec.clear();
    merge(vec, v1, v2);
}

/*
 * Function: merge
 *
 * This function merges two sorted vectors, v1 and v2, into the vector
 * vec, which should be empty before this operation. Because the input
 * vectors are sorted, the implementation can always select the first
 * unused element in one of the input vectors to fill the next position.
 */

void merge(Vector<int> & vec, Vector<int> & v1, Vector<int> & v2) {
    int n1 = v1.size();
    int n2 = v2.size();
    int p1 = 0;
    int p2 = 0;
    while (p1 < n1 && p2 < n2) {
        if (v1[p1] < v2[p2]) {
            vec.add(v1[p1++]);
        } else {
            vec.add(v2[p2++]);
        }
    }
    while (p1 < n1) vec.add(v1[p1++]);
    while (p2 < n2) vec.add(v2[p2++]);
}
```

## The computational complexity of merge sort

You now have an implementation of the sort function based on the strategy of divide-and-conquer. How efficient is it? You can measure its efficiency by sorting vectors of numbers and timing the result, but it is helpful to start by thinking about the algorithm in terms of its computational complexity.

When you call the merge sort implementation of sort on a list of N numbers, the running time can be divided into two components:

- 1. The amount of time required to execute the operations at the current level of the recursive decomposition
- 2. The time required to execute the recursive calls

At the top level of the recursive decomposition, the cost of performing the nonrecursive operations is proportional to N. The loop to fill the subsidiary vectors accounts for N cycles, and the call to merge has the effect of refilling the original N positions in the vector. If you add these operations and ignore the constant factor, you discover that the complexity of any single call to sort—not counting the recursive calls within it—requires O(N) operations.

But what about the cost of the recursive operations? To sort a vector of size N, you must recursively sort two vectors of size N / 2. Each of these operations requires some amount of time. If you apply the same logic, you quickly determine that sorting each of these smaller vectors requires time proportional to N / 2 at that level, plus whatever time is required by its own recursive calls. The same process then continues until you reach the simple case in which the vectors consist of a single element or no elements at all.

The total time required to solve the problem is the sum of the time required at each level of the recursive decomposition. In general, the decomposition has the structure shown in Figure 10-4. As you move down through the recursive hierarchy, the vectors get smaller, but more numerous. The amount of work done at each level, however, is always directly proportional to N. Determining the total amount of work is therefore a question of finding out how many levels there will be.

At each level of the hierarchy, the value of N is divided by 2. The total number of levels is therefore equal to the number of times you can divide N by 2 before you get down to 1. Rephrasing this problem in mathematical terms, you need to find a value of k such that

```
N = 2^k
```

### FIGURE 10-4 Recursive decomposition of merge sort

Sorting a vector of size N
[N operations]
requires sorting two vectors of size N / 2
[2 x N/2 operations]
requires sorting four vectors of size N / 4
[4 x N/4 operations]
requires sorting eight vectors of size N / 8
[8 x N/8 operations]
and so on.

Solving the equation for k gives

$k = \log_2 N$

Because the number of levels is $\log_2 N$ and the amount of work done at each level is proportional to $N$, the total amount of work is proportional to $N \log_2 N$.

Unlike other scientific disciplines, in which logarithms are expressed in terms of powers of 10 (common logarithms) or the mathematical constant $e$ (natural logarithms), computer science tends to use **binary logarithms**, which are based on powers of 2. Logarithms computed using different bases differ only by a constant factor, and it is therefore traditional to omit the logarithmic base when you talk about computational complexity. Thus, the computational complexity of merge sort is usually written as

$O(N \log N)$

## Comparing $N^2$ and $N \log N$ performance

But how good is $O(N \log N)$? One way to assess the level of improvement is to look at empirical data to get a sense of how the running times of the selection and merge sort algorithms compare. That timing information appears in Figure 10-5.

### FIGURE 10-5 Empirical comparison of selection and merge sorts

| N | Selection sort | Merge sort |
|---|---|---|
| 10 | 0.0000024 sec | 0.0000128 sec |
| 50 | 0.0000448 sec | 0.0000887 sec |
| 100 | 0.000169 sec | 0.000196 sec |
| 500 | 0.00402 sec | 0.00110 sec |
| 1000 | 0.0159 sec | 0.00236 sec |
| 5000 | 0.395 sec | 0.0129 sec |
| 10,000 | 1.58 sec | 0.027 sec |
| 50,000 | 39.6 sec | 0.156 sec |
| 100,000 | 158.7 sec | 0.324 sec |

For 10 items, this implementation of merge sort is more than five times slower than selection sort. At 100 items, selection sort is still faster, but not by very much. By the time you get up to 100,000 items, merge sort is almost 500 times faster than selection sort. On my computer, the selection sort algorithm requires more than two and a half minutes to sort 100,000 items while merge sort completes the job in less than a half a second. For large vectors, merge sort clearly represents a significant improvement.

You can, however, get much the same information by comparing the computational complexity formulas for the two algorithms, as follows:

| N | N^2 | N log N |
|---|---|---|
| 10 | 100 | 33 |
| 100 | 10,000 | 664 |
| 1000 | 1,000,000 | 9965 |
| 10,000 | 100,000,000 | 132,877 |

The numbers in both columns grow as N becomes larger, but the N^2 column grows much faster than the N log N column. Sorting algorithms based on an N log N algorithm will therefore be useful over a much larger range of vector sizes.

## 10.4 Standard complexity classes

In programming, most algorithms fall into one of several common complexity classes. The most important complexity classes are shown in Figure 10-6, which gives the common name of the class along with the corresponding big-O expression and a representative algorithm in that class.

### FIGURE 10-6 Standard complexity classes

| Constant | O(1) | Returning the first element in a vector |
| Logarithmic | O(log N) | Binary search in a sorted vector |
| Linear | O(N) | Linear search in a vector |
| N log N | O(N log N) | Merge sort |
| Quadratic | O(N²) | Selection sort |
| Cubic | O(N³) | Conventional algorithms for matrix multiplication |
| Exponential | O(2^N) | Tower of Hanoi |

The classes in Figure 10-6 are presented in strictly increasing order of complexity. If you have a choice between one algorithm that requires O(log N) time and another that requires O(N) time, the first will always outperform the second as N grows large. For small values of N, terms that are discounted in the big-O calculation may allow a theoretically less efficient algorithm to do better against one that has a lower computational complexity. On the other hand, as N grows larger, there will always be a point at which the theoretical difference in efficiency becomes the deciding factor.

The differences in efficiency between these classes are in fact profound. You can begin to get a sense of how the different complexity functions stand in relation to one another by looking at the graph in Figure 10-7, which plots these complexity

### FIGURE 10-7 Growth characteristics of the standard complexity classes: linear plot

![](img/0b1a45d6f24e03accf8c3b950de16661_463_0.png)
