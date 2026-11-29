Unlike the previous example of rotate() (see Section 11.8.2, page 584), here a set is used instead of a vector. This has two consequences:

+   1. You must use advance() (see Section 9.3.1, page 441) or next() (see Section 9.3.2, page 443) to change the value of the iterator, because bidirectional iterators do not provide operator +.
+   2. You should use the find_if() member function instead of the find() algorithm, because the former has better performance.

The program has the following output:

```
1 2 3 4 5 6 7 8 9
2 3 4 5 6 7 8 9 1
8 9 1 2 3 4 5 6 7
4 5 6 7 8 9 1 2 3
```

# 11.8.3 Permuting Elements

```
bool
next_permutation (BidirectionalIterator beg, BidirectionalIterator end)
bool
next_permutation (BidirectionalIterator beg, BidirectionalIterator end,
                  BinaryPredicate op)
bool
prev_permutation (BidirectionalIterator beg, BidirectionalIterator end)
bool
prev_permutation (BidirectionalIterator beg, BidirectionalIterator end,
                  BinaryPredicate op)
```

+   * next_permutation() changes the order of the elements in [beg,end) according to the next permutation.
+   * prev_permutation() changes the order of the elements in [beg,end) according to the previous permutation.
+   * The first forms compare the elements by using operator <.
+   * The second forms compare the elements by using the binary predicate op(elem1,elem2) which should return true if elem1 is "less than" elem2.
+   * Both algorithms return false if the elements got the "normal" (lexicographical) order: that is, ascending order for next_permutation() and descending order for prev_permutation(). So, to run through all permutations, you have to sort all elements (ascending or descending) and start a loop that calls next_permutation() or prev_permutation() as long as these algorithms return true.3 See Section 11.5.4, page 548, for an explanation of lexicographical sorting.
+   * Complexity: linear (at most, numElems/2 swaps).