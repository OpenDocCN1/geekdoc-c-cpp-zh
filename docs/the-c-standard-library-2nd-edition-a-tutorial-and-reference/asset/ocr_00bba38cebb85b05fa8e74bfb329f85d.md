```
cout << "first two elements with second value twice the "
     << "first have pos. "
     << distance(coll.begin(),pos) + 1
     << endl;
}
```

The first call of adjacent_find() searches for equal values. The second form uses doubled() to find the first element for which the successor has the double value. The program has the following output:

```
coll: 1 2 3 4 5 5 0
first two elements with equal value have position 5
first two elements with second value twice the first have pos. 3
```

# 11.5.4 Comparing Ranges

# Testing Equality

```
bool
equal (InputIterator1 beg, InputIterator1 end,
       InputIterator2 cmpBeg)
```

```
bool
equal (InputIterator1 beg, InputIterator1 end,
       InputIterator2 cmpBeg,
       BinaryPredicate op)
```

+   - The first form returns whether the elements in the range [beg,end) are equal to the elements in the range starting with cmpBeg.
+   - The second form returns whether each call of the binary predicate
+     op(elem,cmpElem)
+     with the corresponding elements in the range [beg,end) and in the range starting with cmpBeg
+     yields true.
+   - Note that op should not change its state during a function call. See Section 10.1.4, page 483, for details.
+   - op should not modify the passed arguments.
+   - The caller must ensure that the range starting with cmpBeg contains enough elements.
+   - To determine the details of any differences, you should use the mismatch() algorithm (see page 546).
+   - To determine whether two sequences contain the same elements in different order, algorithm
+     is_permutation() is provided since C++11 (see page 544).
+   - Complexity: linear (at most, numElems comparisons or calls of op()), respectively).