```
v0[valarray<bool>(vb, 6)] = v1;
// v0 == valarray<char>("abABcGhjklmop", 16)
_end example]
```

valarray operator[] (const valarray<size_t>& indarr) const;
8 Returns: A valarray containing those elements of the controlled sequence designated by indarr.
[Example:
const valarray<char> v0("abcdefghijklmop", 16);
const size_t vi[] = { 7, 5, 2, 3, 8 };
// v0[valarray<size_t>{vi, 5}] returns
// valarray<char>("hfcid", 5)
_end example]

indirect_array<T> operator[] (const valarray<size_t>& indarr);
9 Returns: An object that holds references to elements of the controlled sequence selected by indarr.
[Example:
valarray<char> v0("abcdefghijklmop", 16);
valarray<char> v1("ABCDE", 5);
const size_t vi[] = { 7, 5, 2, 3, 8 };
v0[valarray<size_t>{vi, 5}] = v1;
// v0 == valarray<char>("abABcDEfgHjklmop", 16)
_end example]

# 29.7.2.6 valarray unary operators [valarray.unary]

```
valarray operator+() const;
valarray operator-() const;
valarray operator~() const;
valarray<bool> operator!() const;
```

+   1 Requires: Each of these operators may only be instantiated for a type T to which the indicated operator can be applied and for which the indicated operator returns a value which is of type T (bool for operator!()) or which may be unambiguously implicitly converted to type T (bool for operator!()).

+   2 Returns: A valarray whose length is size(). Each element of the returned array is initialized with the result of applying the indicated operator to the corresponding element of the array.

# 29.7.2.7 valarray compound assignment [valarray.cassign]

```
valarray& operator+= (const valarray& v);
valarray& operator-= (const valarray& v);
valarray& operator*= (const valarray& v);
valarray& operator/= (const valarray& v);
valarray& operator%= (const valarray& v);
valarray& operator&= (const valarray& v);
valarray& operator|= (const valarray& v);
valarray& operator^= (const valarray& v);
valarray& operator<<= (const valarray& v);
valarray& operator>>= (const valarray& v);
```

+   1 Requires: size() == v.size(). Each of these operators may only be instantiated for a type T if the indicated operator can be applied to two operands of type T. The value of an element in the left-hand side of a valarray compound assignment operator does not depend on the value of another element in that left hand side.