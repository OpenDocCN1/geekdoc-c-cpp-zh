In other words, the expression specifies the following set of indices:
2 5 8 11

The stride may be negative. For example, the expression

```
std::slice(9,5,-2)
```

specifies the following indices:
9 7 5 3 1

To define the subset of a valarray, you simply use a slice as an argument of the subscript operator. For example, the following expression specifies the subset of the valarray vt that contains the elements with the indices 2, 5, 8, and 11:

```
va[std::slice(2,4,3)]
```

It's up to the caller to ensure that all these indices are valid.

If the subset qualified by a slice is a subset of a constant valarray, the subset is a new valarray. If the valarray is nonconstant, the subset has reference semantics to the original valarray. The auxiliary class slice_array is provided for this:

```
namespace std {
  class slice {
    template <typename T>
    class slice_array;

    template <typename T>
    class slice_array {
    public:
      // slice of a constant valarray returns a new valarray
      valarray<T> operator[] (slice) const;

      // slice of a variable valarray returns a slice_array
      slice_array<T> operator[] (slice);
      ...
    };
  };
}
```

For slice_arrays, the following operations are defined:

+   * Assign a single value to all elements.
+   * Assign another valarray (or valarray subset).
+   * Call any computed assignment operation, such as operators += and *=

For any other operation, you have to convert the subset to a valarray (see Section S.2.2, page 1121).

Note that the class slice_array<> has to be intended purely as an internal helper class for slices and should be transparent to the user. Thus, all constructors and the assignment operator of class slice_array<> are private.