| Name | Effect | Page |
| :--- | :--- | :--- |
| reverse() | Reverses the order of the elements | 583 |
| reverse_copy() | Copies the elements while reversing their order | 583 |
| rotate() | Rotates the order of the elements | 584 |
| rotate_copy() | Copies the elements while rotating their order | 585 |
| next_permutation() | Permutes the order of the elements | 587 |
| prev_permutation() | Permutes the order of the elements | 587 |
| shuffle() | Brings the elements into a random order (since C++11) | 589 |
| random_shuffle() | Brings the elements into a random order | 589 |
| partition() | Changes the order of the elements so that elements that match a criterion are at the front | 592 |
| stable_partition() | Same as partition() but preserves the relative order of matching and nonmatching elements | 592 |
| partition_copy() | Copies the elements while changing the order so that elements that match a criterion are at the front | 594 |

# Table 11.5. Mutating Algorithms

simple mutating operations. In fact, these algorithms usually have worse than linear complexity1 and require random-access iterators (for the destination). Table 11.6 lists the sorting algorithms. Table 11.7 lists the corresponding algorithms that allow checking whether a sequence is (partially) sorted.

Time often is critical for sorting algorithms. Therefore, the C++ standard library provides more than one sorting algorithm. The algorithms use different ways of sorting, and some algorithms don't sort all elements. For example, nth_element() stops when the nth element of the sequence is correct according to the sorting criterion. For the other elements, it guarantees only that the previous elements have a lesser or equal value and that the following elements have a greater or equal value. To sort all elements of a sequence, you should consider the following algorithms:

+   * `sort()`, based historically on `quicksort`. Thus, this algorithm guarantees a good runtime (n * log(n) complexity) on average but may have a very bad runtime (quadratic complexity) in the worst case:
+     ```
+     // sort all elements
+     // - best n*log(n) complexity on average
+     // - n*n complexity in worst case
+     sort (coll.begin(), coll.end());
+     ```
+     If avoiding the worst-case behavior is important, you should use another algorithm, such as `partial_sort()` or `stable_sort()`.

+   * `partial_sort()`, based historically on `heapsort`. Thus, it guarantees n * log(n) complexity in any case. However, in most circumstances, heapsort is slower than quicksort by a factor of two to five. So, if `sort()` is implemented as quicksort and `partial_sort()` is implemented

1 See Section 2.2, page 10, for an introduction to and a discussion of complexity.