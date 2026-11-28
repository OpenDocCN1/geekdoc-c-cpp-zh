```
container::~container ()
```

+   - The destructor.
+   - Removes all elements and frees the memory.
+   - Calls the destructor for every element.
+   - Provided by array, vector, deque, list, forward list, set, multiset, map, multimap, unordered set, unordered multiset, unordered map, unordered multimap, string.

# ## 8.3 Nonmodifying Operations

# ### 8.3.1 Size Operations

```
bool container::empty () const
```

+   - Returns whether the container is empty (contains no elements).
+   - It is equivalent to begin()==end() but may be faster.
+   - Complexity: constant.
+   - Provided by array, vector, deque, list, forward list, set, multiset, map, multimap, unordered set, unordered multiset, unordered map, unordered multimap, string.

```
size_type container::size () const
```

+   - Returns the current number of elements.
+   - To check whether the container is empty (contains no elements), you should use empty(), which may be faster.
+   - Complexity: constant.
+   - Provided by array, vector, deque, list, forward list, set, multiset, map, multimap, unordered set, unordered multiset, unordered map, unordered multimap, string.

```
size_type container::max_size () const
```

+   - Returns the maximum number of elements a container may contain.
+   - This is a technical value that may depend on the memory model of the container. In particular, because vectors usually use one memory segment, this value may be less for them than for other containers.
+   - Complexity: constant.
+   - Provided by array, vector, deque, list, forward list, set, multiset, map, multimap, unordered set, unordered multiset, unordered map, unordered multimap, string.