| ALGORITHM NAME | ALGORITHM SYNOPSIS | COMPLEXITY |
| :--- | :--- | :--- |
| `stable_partition()` | Sorts the sequence such that all elements for which a predicate returns `true` are before all elements for which it returns `false`, while preserving the original order of the elements within each partition. | Linear logarithmic |
| `partition_copy()` | Copies elements from one sequence to two different sequences. The target sequence is selected based on the result of a predicate, either `true` or `false`. | Linear |
| `partition_point()` | Returns an iterator such that all elements before this iterator return `true` for a predicate and all elements after this iterator return `false` for that predicate. | Logarithmic |

# Sorting Algorithms

The Standard Library provides several different sorting algorithms with varying performance guarantees.

| ALGORITHM NAME | ALGORITHM SYNOPSIS | COMPLEXITY |
| :--- | :--- | :--- |
| `is_sorted()`<br>`is_sorted_until()` | Checks if a sequence is sorted or which subsequence is sorted. | Linear |
| `nth_element()` | Relocates the `nth` element of the sequence such that the element in the position pointed to by `nth` is the element that would be in that position if the whole range were sorted, and it rearranges all elements such that all elements preceding the `nth` element are less than the new `nth` element, and the ones following it are greater than the new `nth` element. | Linear |
| `partial_sort()`<br>`partial_sort_copy()` | Partially sorts the sequence: the first `n` elements (specified by iterators) are sorted; the rest are not. They are sorted either in place or by copying them to a new sequence. | Linear logarithmic |
| `sort()`<br>`stable_sort()` | Sorts elements in place, either preserving the order of duplicate elements or not. | Linear logarithmic |