+   - For the second form, after this call, *c* is valid but has an unspecified value.
+   - Available since C++11.
+   - Provided by vector, deque, list, forward list, set, multiset, map, multimap, unordered set, unordered multiset, unordered map, unordered multimap, string.

```
container::container (size_type num, const T& value, const Allocator& alloc)
```

+   - Creates a container with *num* elements and hat uses the memory model *alloc*.
+   - The elements are created as copies of *value*.
+   - T is the type of the container elements. Note that for strings, *value* is passed by value.
+   - Provided by vector, deque, list, forward list, string.

```
container::container (InputIterator beg, InputIterator end,
                   const Allocator& alloc)
```

+   - Creates a container that is initialized by all elements of the range [*beg,end*) and uses the memory model *alloc*.
+   - This function is a member template (see Section 3.2, page 34). Thus, the elements of the source range may have any type convertible into the element type of the container.
+   - Provided by vector, deque, list, forward list, string.

```
container::container (InputIterator beg, InputIterator end,
                   const CompFunc& cmpPred, const Allocator& alloc)
```

+   - Creates a container that has the sorting criterion *cmpPred*, is initialized by all elements of the range [*beg,end*), and uses the memory model *alloc*.
+   - This function is a member template (see Section 3.2, page 34). Thus, the elements of the source range may have any type convertible into the element type of the container.
+   - The sorting criterion must define a *strict weak ordering* (see Section 7.7, page 314).
+   - Provided by set, multiset, map, multimap.

```
container::container (InputIterator beg, InputIterator end,
                   size_type bnum, const Hasher& hasher,
                   const KeyEqual& eqPred, const Allocator& alloc)
```

+   - Creates a container with at least *bnum* buckets, *hasher* used as hashing function, *eqPred* used as criterion to identify equal values, and *alloc* used as memory model, which is initialized by all elements of the range [*beg,end*).
+   - Provided by unordered set, unordered multiset, unordered map, unordered multimap.