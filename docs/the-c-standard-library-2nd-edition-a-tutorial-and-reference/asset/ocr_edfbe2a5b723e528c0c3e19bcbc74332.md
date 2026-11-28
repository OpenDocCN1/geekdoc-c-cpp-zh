+   - The direction of the shifting depends on the sign of num:
+     - If num is positive, it shifts to the left/front. Thus, elements get a smaller index.
+     - If num is negative, it shifts to the right/back. Thus, elements get a higher index.

```
valarray valarray ::cshift (int num) const
```

+   - Returns a new valarray in which all elements are shifted cyclically by num positions.
+   - The returned valarray has the same number of elements.
+   - The direction of the shifting depends on the sign of num:
+     - If num is positive, it shifts to the left/front. Thus, elements get a smaller index or are inserted at the back.
+     - If num is negative, it shifts to the right/back. Thus, elements get a higher index or are inserted at the front.

```
valarray valarray ::apply (T op(T)) const
valarray valarray ::apply (T op(const T&)) const
```

+   - Both forms return a new valarray with all elements processed by op().
+   - The returned valarray has the same number of elements.
+   - For each element of *this, it calls op(elem) and initializes the corresponding element in the new returned valarray by its result.

# Element Access

```
Tk& valarray ::operator [] (size_t idx)
const Tk& valarray ::operator [] (size_t idx) const
```

+   - Both forms return the valarray element that has index idx (the first element has index 0).
+   - The nonconstant version returns a reference. So, you can modify the element that is specified and returned by this operator. The reference is guaranteed to be valid as long as the valarray exists, and no function is called that modifies the size of the valarray.
+   - Before C++11, the return type of the second form was just T.

```
iterator begin (valarray& va)
const_iterator begin (const valarray& va)
```

+   - Both forms return a random-access iterator for the beginning of the valarray (the position of the first element).
+   - The name of the iterator type is undefined.
+   - If the container is empty, the calls are equivalent to valarray::end().
+   - Available since C++11.