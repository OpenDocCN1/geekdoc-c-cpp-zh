```
iterator container::emplace (const_iterator pos, args)
```

+   - Inserts a new element initialized by args at the position of iterator pos.
+   - Returns the position of the new element.
+   - For vectors, this operation invalidates iterators and references to other elements if reallocation happens (the new number of elements exceeds the previous capacity).
+   - For deques, this operation invalidates iterators and references to other elements.
+   - T is the type of the container elements.
+   - For vectors and deques, if the copy operations (copy constructor and assignment operator) of the elements don't throw, the function either succeeds or has no effect. For all other standard containers, the function either succeeds or has no effect.
+   - For associative containers, the same signature is possible, where pos is processed as first argument for the new element (see Section 8.7.1, page 412).
+   - The function either succeeds or has no effect, provided that for unordered containers the hash function does not throw.
+   - Available since C++11.
+   - Provided by vector, deque, list.

```
iterator container::emplace_hint (const_iterator pos, args)
```

+   - Inserts a new element initialized by args at the position of iterator pos.
+   - Returns the position of the new element.
+   - If the container does not allow duplicates (set, map, unordered set, unordered map) and already contains an element equal to (the key of) value, the call has no effect, and the return value is the position of the existing element.
+   - The position is used only as a hint, pointing to where the insert should start to search. If the new element is inserted at pos, the function has amortized constant complexity; otherwise, it has logarithmic complexity.
+   - T is the type of the container elements. Thus, for (unordered) maps and multimaps, it is a key/value pair.
+   - The function either succeeds or has no effect, provided that for unordered containers the hash function does not throw.
+   - Available since C++11.
+   - Provided by set, multiset, map, multimap, unordered set, unordered multiset, unordered map, unordered multimap.

```
void container::push_front (const T& value)
void container::push_front (T&& value)
```

+   - Insert value as the new first element.
+   - The first form copies value.
+   - The second form, which is available since C++11, moves value to the container, so the state of value is undefined afterward.
+   - T is the type of the container elements.