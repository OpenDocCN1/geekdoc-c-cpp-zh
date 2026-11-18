# 26.6.2.5 valarray subset operations

The member operator[] is overloaded to provide several ways to select sequences of elements from among those controlled by *this*. Each of these operations returns a subset of the array. The const-qualified versions return this subset as a new valarray object. The non-const versions return a class template object which has reference semantics to the original array, working in conjunction with various overloads of operator= and other assigning operators to allow selective replacement (slicing) of the controlled sequence. In each case the selected element(s) must exist.

```
```
valarray<T> operator[](slice slicearr) const;
```
```

Returns: An object of class valarray<T> containing those elements of the controlled sequence designated by slicearr. [ Example:

```
```
const valarray<char> v0("abcdefghijklmnop", 16);
// v0[slice(2, 5, 3)] returns valarray<char>("cfilo", 5)
```
```

-- end example --

```
```
slice_array<T> operator[](slice slicearr);
```
```

Returns: An object that holds references to elements of the controlled sequence selected by slicearr. [ Example:

```
```
valarray<char> v0("abcdefghijklmnop", 16);
valarray<char> v1("ABCDE", 5);
v0[slice(2, 5, 3)] = v1;
// v0 == valarray<char>("abdEeBgHcjKDmnEp", 16);
```
```

-- end example --

```
```
valarray<T> operator[](const gslice& gslicearr) const;
```
```

Returns: An object of class valarray<T> containing those elements of the controlled sequence designated by gslicearr. [ Example:

```
```
const valarray<char> v0("abcdefghijklmnop", 16);
const size_t lv[] = { 2, 3 };
const size_t dv[] = { 7, 2 };
const valarray<size_t> len(lv, 2), str(dv, 2);
// v0[gslice(3, len, str)] returns
// valarray<char>("dfhkmo", 6)
```
```

-- end example --

```
```
gslice_array<T> operator[](const gslice& gslicearr);
```
```

Returns: An object that holds references to elements of the controlled sequence selected by gslicearr. [ Example:

```
```
valarray<char> v0("abcdefghijklmnop", 16);
valarray<char> v1("ABCDE", 5);
const size_t lv[] = { 2, 3 };
const size_t dv[] = { 7, 2 };
const valarray<size_t> len(lv, 2), str(dv, 2);
v0[gslice(3, len, str)] = v1;
// v0 == valarray<char>("abAeEgBcjDlEnFp", 16)
```
```