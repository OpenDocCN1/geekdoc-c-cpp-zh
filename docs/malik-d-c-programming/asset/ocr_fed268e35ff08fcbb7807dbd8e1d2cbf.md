Table 18-9 summarizes the behavior of the bubble sort, selection sort, and insertion sort algorithms.

# TABLE 18-9 Average Case Behavior of the Bubble Sort, Selection Sort, and Insertion Sort Algorithms for a List of Length n

| Algorithm | Number of Comparisons | Number of Swaps |
|---|---|---|
| Bubble sort | \(\frac{n(n-1)}{2} = O(n^2)\) | \(\frac{n(n-1)}{4} = O(n^2)\) |
| Selection sort | \(\frac{n(n-1)}{2} = O(n^2)\) | \(3(n-1) = O(n)\) |
| Insertion sort | \(\frac{1}{4}n^2 + O(n) = O(n^2)\) | \(\frac{1}{4}n^2 + O(n) = O(n^2)\) |

# Lower Bound on Comparison-Based Sort Algorithms

In the previous sections, we discussed the selection and insertion sort algorithms and noted that the average-case behavior of these algorithms is \(O(n^2)\). Both of these algorithms are comparison based; that is, the lists are sorted by comparing their respective keys. Before discussing any additional sorting algorithms, let us discuss the best-case scenario for comparison-based sorting algorithms.

We can trace the execution of a comparison-based algorithm by using a graph called a comparison tree. Let L be a list of n distinct elements, where n > 0. For any j and k, where \(1 \le j \le n\) and \(1 \le k \le n\), either L[j] < L[k] or L[j] > L[k]. Because each comparison of the keys has two outcomes, the comparison tree is a binary tree. While drawing this figure, we draw each comparison as a circle called a node. The node is labeled as j,k representing the comparison of L[j] with L[k]. If L[j] < L[k], follow the left branch; otherwise, follow the right branch. Figure 18-18 shows the comparison tree for a list of length 3. (In Figure 18-18, the rectangle, called a leaf, represents the final ordering of the nodes.)