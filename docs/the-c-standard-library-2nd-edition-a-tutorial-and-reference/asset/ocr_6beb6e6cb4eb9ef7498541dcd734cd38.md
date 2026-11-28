```
cout << "5 could get position "
         << distance(coll.cbegin(), range.first) + 1
         << " up to "
         << distance(coll.cbegin(), range.second) + 1
         << " without breaking the sorting" << endl;
}
```

The program has the following output:

```
1 2 3 4 5 6 7 8 9 9
5 could get position 9 up to 11 without breaking the sorting
```

# 11.10.2 Merging Elements

The following algorithms merge elements of two ranges. The algorithms process the sum, the union, the intersection, and so on.

# Processing the Sum of Two Sorted Sets

```
OutputIterator
merge (InputIterator source1Beg, InputIterator source1End,
       InputIterator source2Beg, InputIterator source2End,
       OutputIterator destBeg)
```

OutputIterator

```
merge (InputIterator source1Beg, InputIterator source1End,
       InputIterator source2Beg, InputIterator source2End,
       OutputIterator destBeg, BinaryPredicate op)
```

+   • Both forms merge the elements of the sorted source ranges [source1Beg,source1End) and [source2Beg,source2End) so that the destination range starting with destBeg contains all elements that are in the first source range plus those that are in the second source range. For example, calling merge() for
+   1 2 2 4 6 7 7 9
+   and
+   2 2 2 3 6 6 8 9
+   results in
+   1 2 2 2 2 2 3 4 6 6 6 7 7 8 9 9

+   • All elements in the destination range are in sorted order.

+   • Both forms return the position after the last copied element in the destination range (the first element that is not overwritten).

+   • op is an optional binary predicate to be used as the sorting criterion:
+   op (elem1, elem2)

+   • The source ranges are not modified.