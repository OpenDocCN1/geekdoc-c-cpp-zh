See page 620 for another example. It demonstrates how the various algorithms that are provided to combine sorted sequences differ.

# Processing the Union of Two Sorted Sets

```
OutputIterator
set_union (InputIterator source1Beg, InputIterator source1End,
           InputIterator source2Beg, InputIterator source2End,
           OutputIterator destBeg)
```

```
OutputIterator
set_union (InputIterator source1Beg, InputIterator source1End,
           InputIterator source2Beg, InputIterator source2End,
           OutputIterator destBeg, BinaryPredicate op)
```

+   - Both forms merge the elements of the sorted source ranges [source1Beg, source1End) and [source2Beg, source2End) so that the destination range starting with destBeg contains all elements that are in the first source range, in the second source range, or in both. For example,
+     1 2 2 4 6 7 7 9
+     and
+     2 2 2 3 6 6 8 9
+     results in
+     1 2 2 2 3 4 6 6 7 7 8 9
+   - All elements in the destination range are in sorted order.
+   - Elements that are in both ranges are in the union range only once. However, duplicates are possible if elements occur more than once in one of the source ranges. The number of occurrences of equal elements in the destination range is the maximum of the number of their occurrences in both source ranges.
+   - Both forms return the position after the last copied element in the destination range (the first element that is not overwritten).
+   - op is an optional binary predicate to be used as the sorting criterion:
+     op(elem1, elem2)
+   - The source ranges are not modified.
+   - The caller has to ensure that the ranges are sorted according to the sorting criterion on entry.
+   - The caller must ensure that the destination range is big enough or that insert iterators are used.
+   - The destination range should not overlap the source ranges.
+   - To obtain all elements of both source ranges without removing elements that are in both, use merge() (see page 614).
+   - Complexity: linear (at most, 2*(numElems1+numElems2) - 1 comparisons).

See page 620 for an example of the use of set_union(). This example also demonstrates how it differs from other algorithms that combine elements of two sorted sequences.