+   * All three return an iterator for the beginning of all elements (the position of the first element) of the bucket with index `bucketIdx`.
+   * If the bucket is empty, the calls are equivalent to `container::end(bucketIdx)` or `container::cend(bucketIdx)`, respectively.
+   * If `bucketIdx` is not a valid index in the range `[0, bucket_count())`, the effect is undefined.
+   * Provided by unordered set, unordered multiset, unordered map, unordered multimap.

```
```
local_iterator container::end (size_type bucketIdx)
const_local_iterator container::end (size_type bucketIdx) const
const_local_iterator container::end (size_type bucketIdx) const
```
```

+   * All three return an iterator for the end of all elements (the position after the last element) of the bucket with index `bucketIdx`.
+   * If the bucket is empty, the calls are equivalent to `container::begin(bucketIdx)` or `container::cbegin(bucketIdx)`, respectively.
+   * If `bucketIdx` is not a valid index in the range `[0, bucket_count())`, the effect is undefined.
+   * Provided by unordered set, unordered multiset, unordered map, unordered multimap.

# ### 8.10 Allocator Support

All STL containers can be used with a special memory model that is defined by an allocator object (see Chapter 19 for details). This section describes the members for allocator support.

# #### 8.10.1 Fundamental Allocator Members

```
```
container::allocator_type
```
```

+   * The type of the allocator.
+   * Provided by vector, deque, list, forward list, set, multiset, map, multimap, unordered set, unordered multiset, unordered map, unordered multimap, string.

```
```
allocator_type container::get_allocator () const
```
```

+   * Returns the memory model of the container.
+   * Provided by vector, deque, list, forward list, set, multiset, map, multimap, unordered set, unordered multiset, unordered map, unordered multimap, string.

# #### 8.10.2 Constructors with Optional Allocator Parameters

```
```
explicit container::container (const Alloc& alloc)
```
```

+   * Creates a new empty container that uses the memory model `alloc`.