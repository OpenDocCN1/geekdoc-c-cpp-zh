# 8.9 Container Policy Interfaces

# 8.9.1 Nonmodifying Policy Functions

```
size_type container::capacity() const
```

+   - Returns the number of elements the container may contain without reallocation.
+   - Provided by vector, string.

```
value_compare container::value_comp() const
```

+   - Returns the object that is used as the comparison criterion of associative containers for values as a whole.
+   - For sets and multisets, it is equivalent to key_comp().
+   - For maps and multimaps, it is an auxiliary class for a comparison criterion that compares only the key part of the key/value pair.
+   - Provided by set, multiset, map, multimap.

```
key_compare container::key_comp() const
```

+   - Returns the comparison criterion of associative containers.
+   - Provided by set, multiset, map, multimap.

```
key_equal container::key_eq() const
```

+   - Returns the equivalence criterion of unordered containers.
+   - Provided by unordered set, unordered multiset, unordered map, unordered multimap.

```
hasher container::hash_function() const
```

+   - Returns the hash function of unordered containers.
+   - Provided by unordered set, unordered multiset, unordered map, unordered multimap.

```
float container::load_factor() const
```

+   - Returns the current average number of elements per bucket of an unordered container.
+   - Provided by unordered set, unordered multiset, unordered map, unordered multimap.

```
float container::max_load_factor() const
```

+   - Returns the maximum load factor of an unordered container. The container automatically re-hashes (increases the number of buckets as necessary) to keep its load factor below or equal to this number.
+   - Note that the default is 1.0, which usually should be modified (see Section 7.9.2, page 362).
+   - Provided by unordered set, unordered multiset, unordered map, unordered multimap.