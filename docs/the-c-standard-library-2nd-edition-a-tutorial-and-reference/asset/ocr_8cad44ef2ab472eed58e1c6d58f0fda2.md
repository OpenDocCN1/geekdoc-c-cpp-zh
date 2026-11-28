# 11.9 Sorting Algorithms

The STL provides several algorithms to sort elements of a range. In addition to full sorting, the STL provides variants of partial sorting. If their result is enough, you should prefer them because they usually have better performance.

Because (forward) lists and associative and unordered containers provide no random-access iterators, you can't use these containers (as a destination) for sorting algorithms. Instead, you might use associative containers to have elements sorted automatically. Note, however, that sorting all elements once is usually faster than keeping them always sorted (see Section 7.12, page 394, for details).

# 11.9.1 Sorting All Elements

```
void
sort (RandomAccessIterator beg, RandomAccessIterator end)

void
sort (RandomAccessIterator beg, RandomAccessIterator end, BinaryPredicate op)

void
stable_sort (RandomAccessIterator beg, RandomAccessIterator end)

void
stable_sort (RandomAccessIterator beg, RandomAccessIterator end,
             BinaryPredicate op)
```

+   - The first forms of sort() and stable_sort() sort all elements in the range [beg,end) with operator <.
+   - The second forms of sort() and stable_sort() sort all elements by using the binary predicate op(elem1, elem2) as the sorting criterion. It should return true if elem1 is “less than” elem2.
+   - Note that op has to define a strict weak ordering for the values (see Section 7.7, page 314, for details).
+   - Note that op should not change its state during a function call. See Section 10.1.4, page 483, for details.
+   - The difference between sort() and stable_sort() is that stable_sort() guarantees that the order of equal elements remains stable.
+   - You can't call these algorithms for lists or forward lists, because both do not provide random-access iterators. However, they provide a special member function to sort elements: sort() (see Section 8.8.1, page 422).
+   - sort() guarantees a good performance (n-log-n) on average. However, if avoiding worst-case performance is important, you should use partial_sort() or stable_sort(). See the discussion about sorting algorithms in Section 11.2.2, page 511.