The logical and comparison operators follow the same schema. However, their return values are a valarray of Boolean values:

```
valarray<bool> logical-op (const valarray& val1, const valarray& va2)
valarray<bool> logical-op (const valarray& va, const T& value)
valarray<bool> logical-op (const T& value, const valarray& va)
```

+   - These operators return a new valarray with the same number of elements as va, va1, or va2. The new valarray contains the result of computing logical-op for each value pair.
+   - If only one operand is passed as a single value, that operand is combined with each element of va.

logical-op may be any of the following:

+   - operator ==
+   - operator !=
+   - operator <
+   - operator <=
+   - operator >
+   - operator >=
+   - operator &&
+   - operator ||

+   - If va1 and va2 have different numbers of elements, the result is undefined.

Similarly, computed assignment operators are defined for valarrays:

```
valarray& valarray::assign-op (const valarray& va)
valarray& valarray::assign-op (const T& value)
```

+   - Both forms call for each element in *this assign-op with the corresponding element of va or value, respectively, as the second operand.
+   - They return a reference to the modified valarray.

assign-op may be any of the following:

+   - operator +=
+   - operator -=
+   - operator *=
+   - operator /=
+   - operator %=
+   - operator &=
+   - operator |=
+   - operator ^=
+   - operator <<=
+   - operator >>=

+   - If *this and va2 have different numbers of elements, the result is undefined.

+   - References and pointers to modified elements stay valid as long as the valarray exists, and no function is called that modifies the size of the valarray.