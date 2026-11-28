+   • Arrays can't internally just swap pointers. Thus, `swap()` has linear complexity, and iterators and references refer to the same container but different elements afterward.

+   • For associative containers, the function may throw only if copying or assigning the comparison criterion may throw. For unordered containers, the function may throw only if the equivalence predicate or the hash function object may throw. For all other containers, the function does not throw.

+   • Complexity: constant, in general. For arrays it is linear.

+   • Due to its complexity, you should always prefer `swap()` over a copy assignment when you no longer need the assigned object (see Section 7.1.2, page 258).

+   • Provided by array, vector, deque, list, forward list, set, multiset, map, multimap, unordered set, unordered multiset, unordered map, unordered multimap, string.

# 8.5 Direct Element Access

```
reference `container`::`at` (`size_type` `idx`)
const_reference `container`::`at` (`size_type` `idx`) const
```

+   • Return the element with the index `idx` (the first element has index 0).

+   • Passing an invalid index (less than 0 or equal to `size()` or greater than `size()`) throws an `out_of_range` exception.

+   • The returned reference may get invalidated due to later modifications or reallocations.

+   • If you are sure that the index is valid, you can use operator [], which is faster.

+   • Provided by array, vector, deque, string.

```
T& `map`::`operator at` (const `key_type&` `key`)
const T& `map`::`operator at` (const `key_type&` `key`) const
```

+   • Return the corresponding value to `key` in a map.

+   • Throw an `out_of_range` exception if no element with a key equal to `key` exists.

+   • Available since C++11.

+   • Provided by map, unordered map.

```
reference `container`::`operator []` (`size_type` `idx`)
const_reference `container`::`operator []` (`size_type` `idx`) const
```

+   • Both return the element with the index `idx` (the first element has index 0).

+   • Passing an invalid index (less than 0 or equal to `size()` or greater than `size()`) results in undefined behavior. Thus, the caller must ensure that the index is valid; otherwise, `at()` should be used.

+   • The returned reference may get invalidated due to later modifications or reallocations.

+   • Provided by array, vector, deque, string.