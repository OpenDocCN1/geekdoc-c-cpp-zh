+   - For vectors and deques, if the copy/move operations (constructor and assignment operator) of the elements don't throw, the function either succeeds or has no effect. For lists, the function either succeeds or has no effect.
+   - Before C++11, type iterator was used instead of const_iterator and the return type was void.
+   - Provided by vector, deque, list, string.

```
void container::insert (InputIterator beg, InputIterator end)
```

+   - Inserts copies of all elements of the range [beg,end) into the associative container.
+   - This function is a member template (see Section 3.2, page 34). Thus, the elements of the source range may have any type convertible into the element type of the container.
+   - For all containers, references to existing elements remain valid. For associative containers, all iterators to existing elements remain valid. For unordered containers, iterators to existing elements remain valid (for unordered containers, iterators to existing elements remain valid if rehashing is forced (if the number of resulting elements is equal to or greater than the bucket count times the maximum load factor)).
+   - The function either succeeds or has no effect, provided that for unordered containers the hash function does not throw.
+   - Provided by set, multiset, map, multimap, unordered set, unordered multiset, unordered map, unordered multimap.

```
iterator container::insert (const_iterator pos,
InputIterator beg, InputIterator end)
```

+   - Inserts copies of all elements of the range [beg,end) at the position of iterator pos.
+   - Returns the position of the first inserted element or pos if beg==end (before C++11, nothing was returned).
+   - This function is a member template (see Section 3.2, page 34). Thus, the elements of the source range may have any type convertible into the element type of the container.
+   - For vectors, this operation invalidates iterators and references to other elements if reallocation happens (the new number of elements exceeds the previous capacity).
+   - For vectors and deques, this operation might invalidate iterators and references to other elements.
+   - For lists, the function either succeeds or has no effect.
+   - Before C++11, type iterator was used instead of const_iterator and the return type was void.
+   - Provided by vector, deque, list, string.

# 8.7.3 Removing Elements

```
size_type container::erase (const T& value)
```

+   - Removes all elements equivalent to value from an associative or unordered container.
+   - Returns the number of removed elements.