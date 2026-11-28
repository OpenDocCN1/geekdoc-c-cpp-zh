+   • Both forms are equivalent to `insert(begin() ,value)`.
+   • For deques, this operation invalidates iterators to other elements. References to other elements remain valid.
+   • This function either succeeds or has no effect.¹
+   • Provided by deque, list, forward list.

```
void container::emplace_front(args)
```

+   • Inserts a new first element, which is initialized by the argument list `args`.
+   • Thus, for the element type there must be a callable constructor for `args`.
+   • For deques, this operation invalidates iterators to other elements. References to other elements remain valid.
+   • This function either succeeds or has no effect.
+   • Available since C++11.
+   • Provided by deque, list, forward list.

```
void container::push_back(const T& value)
void container::push_back(T&& value)
```

+   • Append `value` as the new last element.
+   • The first form copies `value`.
+   • The second form, which is available since C++11, moves `value` to the container, so the state of `value` is undefined afterward.
+   • `T` is the type of the container elements.
+   • Both forms are equivalent to `insert(end(),value)`.
+   • For vectors, this operation invalidates iterators and references to other elements if reallocation happens (the new number of elements exceeds the previous capacity).
+   • For deques, this operation invalidates iterators to other elements. References to other elements remain valid.
+   • For strings, `value` is passed by value.
+   • For vectors and deques, this function either succeeds or has no effect, provided that the copy/move constructor does not throw. For lists, this function either succeeds or has no effect.
+   • Provided by vector, deque, list, string.

```
void container::emplace_back(args)
```

+   • Appends a new last element, which is initialized by the argument list `args`.
+   • Thus, for the element type, there must be a callable constructor for `args`.
+   • For vectors, this operation invalidates iterators and references to other elements if reallocation happens (the new number of elements exceeds the previous capacity).

> ¹ For forward lists, the standard currently does not say this, which likely is a defect.