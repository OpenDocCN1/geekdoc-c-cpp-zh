```
valarray& valarray::operator= (const T& value)
```

+   • Assigns value to each element of the valarray.
+   • The size of the valarray is not changed. Pointers and references to the elements remain valid.

In addition, you can assign values of the internal auxiliary classes slice_array, gslice_array, mask_array, and indirect_array. See pages 1142, 1144, 1145, and 1146, respectively, for details about these classes.

# Member Functions

Class valarray provides the following member functions.

```
size_t valarray::size () const
```

+   • Returns the current number of elements.

```
void valarray::resize (size_t num)
```

```
void valarray::resize (size_t num, T value)
```

+   • Both forms change the size of the valarray to num.
+   • If the size grows, the new elements are initialized by their default constructor or with value, respectively.
+   • Both forms invalidate all pointers and references to elements of the valarray.
+   • These functions are provided only to enable the creation of arrays of valarrays. After creating them with the default constructor, you should give them the correct size by calling this function.

```
T valarray::min () const
```

```
T valarray::max () const
```

+   • The first form returns the minimum value of all elements.
+   • The second form returns the maximum value of all elements.
+   • The elements are compared with operator < or >, respectively. Thus, these operators must be provided for the element type.
+   • If the valarray contains no elements, the return value is undefined.

```
T valarray::sum () const
```

+   • Returns the sum of all elements.
+   • The elements are processed by operator +=. Thus, this operator has to be provided for the element type.
+   • If the valarray contains no elements, the return value is undefined.

```
valarray valarray::shift (int num) const
```

+   • Returns a new valarray in which all elements are shifted by num positions.
+   • The returned valarray has the same number of elements.
+   • Elements of positions that were shifted are initialized by their default constructor.