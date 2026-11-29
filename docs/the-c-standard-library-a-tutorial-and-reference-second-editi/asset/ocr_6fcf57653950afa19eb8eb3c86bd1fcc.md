# 8.9.2 Modifying Policy Functions

+   `void container::reserve (size_type num)`
+   
+   * Reserves internal memory for at least `num` elements.
+   * For vectors, this call can only increase the capacity. Thus, it has no effect if `num` is less than or equal to the actual capacity. To shrink the capacity of vectors, see `shrink_to_fit()` on page 428 and the example in Section 7.3.1, page 271.
+   * For unordered containers
+       * This call is equivalent to `rehash(ceil(num/max_load_factor()) ceil()` yields the round-up value.
+       * This operation invalidates iterators, changes ordering between elements, and changes the buckets the elements appear in. The operation does not invalidate pointers or references to elements.
+   * For strings, `num` is optional (default: 0), and the call is a nonbinding shrink request if `num` is less than the actual capacity.
+   * This operation might invalidate iterators and (for vectors and strings) references and pointers to elements. However, it is guaranteed that no reallocation takes place during insertions that happen after a call to `reserve()` until the time when an insertion would make the size greater than `num`. Thus, `reserve()` can increase speed and help to keep references, pointers, and iterators valid (see Section 7.3.1, page 271, for details).
+   * Throws `length_error` (see Section 4.3.1, page 43) if `num>max_size()` or an appropriate exception if the memory allocation fails.
+   * Available for unordered containers since C++11.
+   * Provided by vector, unordered set, unordered multiset, unordered map, unordered multimap, string.

+   `void container::shrink_to_fit ()`
+   
+   * Shrinks the internal memory to fit the exact number of elements.
+   * This call is a nonbinding request, which means that implementations can ignore this call to allow latitude for implementation-specific optimizations. Thus, it is not guaranteed that afterward `capacity() == size()` yields true.
+   * This operation might invalidate references, pointers, and iterators to elements.
+   * Available since C++11. To shrink the capacity of vectors before C++11, see Section 7.3.1, page 271, for an example.
+   * Provided by vector, deque, string.

+   `void container::rehash (size_type bnum)`
+   
+   * Changes the number of buckets of an unordered container to at least `bnum`.
+   * This operation invalidates iterators, changes ordering between elements, and changes the buckets the elements appear in. The operation does not invalidate pointers or references to elements.