
```cpp
namespace std {
template<class T> class valarray {
public:
    typedef T value_type;
```

```
// 26.6.2.2 construct/destroy:
valarray();
explicit valarray(size_t);
valarray(const T&, size_t);
valarray(T*, size_t);
valarray(const valarray&);
valarray(valarray&&) noexcept;
valarray(const slice_array&);
valarray(const gslice_array&);
valarray(const mask_array&);
valarray(const indirect_array&);
valarray(initializer_list<T>);
~valarray();
```

```
// 26.6.2.3 assignment:
valarray<T>& operator=(const valarray<T>&);
valarray<T>& operator=(valarray<T>&&) noexcept;
valarray<T>& operator=(initializer_list<T>);
valarray<T>& operator=(const T&);
valarray<T>& operator=(const slice_array<T>&);
valarray<T>& operator=(const gslice_array<T>&);
valarray<T>& operator=(const mask_array<T>&);
valarray<T>& operator=(const indirect_array<T>&);
```

```
// 26.6.2.4 element access:
const T& operator[](size_t) const;
T& operator[](size_t);
```

```
// 26.6.2.5 subset operations:
valarray<T> operator[](slice) const;
slice_array<T> operator[](slice);
valarray<T> operator[](const gslice&) const;
gslice_array<T> operator[](const gslice&);
valarray<T> operator[](const valarray<bool>) const;
mask_array<T> operator[](const valarray<bool>);
valarray<T> operator[](const valarray<size_t>) const;
indirect_array<T> operator[](const valarray<size_t>);
```

```
// 26.6.2.6 unary operators:
valarray<T> operator+() const;
valarray<T> operator-() const;
valarray<T> operator~() const;
valarray<bool> operator!() const;
```

```
// 26.6.2.7 computed assignment:
valarray<T>& operator*=(const T&);
valarray<T>& operator/=(const T&);
valarray<T>& operator%=(const T&);
valarray<T>& operator+=(const T&);
valarray<T>& operator-=(const T&);
```

## 26.6.2.1

```cpp
valarray<T>& operator&=(const T&);
valarray<T>& operator|=(const T&);
valarray<T>& operator^=(const T&);
valarray<T>& operator<<=(const T&);
valarray<T>& operator>>=(const T&);

valarray<T> operator*(const valarray<T>&);
valarray<T> operator/(const valarray<T>&);
valarray<T> operator%(const valarray<T>&);
valarray<T> operator+=(const valarray<T>&);
valarray<T> operator-=(const valarray<T>&);
valarray<T> operator*=(const valarray<T>&);
valarray<T> operator/=(const valarray<T>&);
valarray<T> operator%=(const valarray<T>&);
valarray<T> operator&(const valarray<T>&);
valarray<T> operator|(const valarray<T>&);
valarray<T> operator^(const valarray<T>&);
valarray<T> operator<<(const valarray<T>&);
valarray<T> operator>>(const valarray<T>&);
```

```
// 26.6.2.8 member functions:
void swap(valarray&) noexcept;

size_t size() const;

T sum() const;
T min() const;
T max() const;

valarray<T> shift(int) const;
valarray<T> cshift(int) const;
valarray<T> apply(T func(T)) const;
valarray<T> apply(T func(const T&)) const;
void resize(size_t sz, T c = T());

};
```

- 1 The class template valarray<T> is a one-dimensional smart array, with elements numbered sequentially from zero. It is a representation of the mathematical concept of an ordered set of values. The illusion of higher dimensionality may be produced by the familiar idiom of computed indices, together with the powerful subsetting capabilities provided by the generalized subscript operators.281

- 2 An implementation is permitted to qualify any of the functions declared in <valarray> as inline.

281) The intent is to specify an array template that has the minimum functionality necessary to address aliasing ambiguities and the proliferation of temporaries. Thus, the valarray template is neither a matrix class nor a field class. However, it is a very useful building block for designing such classes.
282) For convenience, such objects are referred to as "arrays" throughout the remainder of 26.6.
283) This default constructor is essential, since arrays of valarray may be useful. After initialization, the length of an empty array can be increased with the resize member function.

## 26.6.2.2 valarray constructors [valarray.cons]

```
valarray();
```

- 1 Effects: Constructs an object of class valarray<T>282 which has zero length.283

```
explicit valarray(size_t);
```

The array created by this constructor has a length equal to the value of the argument. The elements of the array are value-initialized (8.5).

`valarray(const T&, size_t);`

The array created by this constructor has a length equal to the second argument. The elements of the array are initialized with the value of the first argument.

`valarray(const T*, size_t);`

The array created by this constructor has a length equal to the second argument n. The values of the elements of the array is initialized with the first n values pointed to by the first argument.284 If the value of the second argument is greater than the number of values pointed to by the first argument, the behavior is undefined.

`valarray(const valarray<T>&);`

The array created by this constructor has the same length as the argument array. The elements are initialized with the values of the corresponding elements of the argument array.285

`valarray(valarray<T>&& v) noexcept;`

The array created by this constructor has the same length as the argument array. The elements are initialized with the values of the corresponding elements of the argument array.

Complexity: Constant.

`valarray(initializer_list<T> il);`

Effects: Same as valarray(il.begin(), il.size()).

`valarray(const slice_array<T>&);`
`valarray(const gslice_array<T>&);`
`valarray(const mask_array<T>&);`
`valarray(const indirect_array<T>&);`

These conversion constructors convert one of the four reference templates to a valarray.

`~valarray();`

The destructor is applied to every element of *this; an implementation may return all allocated memory.

284) This constructor is the preferred method for converting a C array to a valarray object.
285) This copy constructor constructs a distinct array rather than an alias. Implementations in which arrays share storage are permitted, but they shall implement a copy-on-reference mechanism to ensure that arrays are conceptually distinct.

## 26.6.2.3 valarray assignment [valarray.assign]

```
valarray<T>& operator=(const valarray<T>& v);
```

Each element of the *this array is assigned the value of the corresponding element of the argument array. If the length of v is not equal to the length of *this , resizes *this to make the two arrays the same length, as if by calling resize(v.size()), before performing the assignment.

Postcondition: size() == v.size().

```
valarray<T>& operator=(valarray<T>&& v) noexcept;
```

Effects: *this obtains the value of v. If the length of v is not equal to the length of *this, resizes *this to make the two arrays the same length, as if by calling resize(v.size()), before performing the assignment.
Complexity: Constant.

```
valarray<T>& operator=(initializer_list<T> il);
```

Effects: *this = valarray(il).
Returns: *this.

```
valarray<T>& operator=(const T&);
```

The scalar assignment operator causes each element of the *this array to be assigned the value of the argument.

```
valarray<T>& operator=(const slice_array<T>&);
valarray<T>& operator=(const gslice_array<T>&);
valarray<T>& operator=(const mask_array<T>&);
valarray<T>& operator=(const indirect_array<T>&);
```

Requires: The length of the array to which the argument refers equals size().

These operators allow the results of a generalized subscripting operation to be assigned directly to a valarray.

If the value of an element in the left-hand side of a valarray assignment operator depends on the value of another element in that left-hand side, the resulting behavior is undefined.

## 26.6.2.4 valarray element access [valarray.access]

```
const T& operator[](size_t) const;
T& operator[](size_t);
```

- 1. The subscript operator returns a reference to the corresponding element of the array.
- 2. Thus, the expression (a[i] = q, a[i]) == q evaluates as true for any non-constant valarray<T> a, any T q, and for any size_t i such that the value of i is less than the length of a.
- 3. The expression &a[i+j] == &a[i] + j evaluates as true for all size_t i and size_t j such that i+j is less than the length of the array a.
- 4. Likewise, the expression &a[i] != &b[j] evaluates as true for any two arrays a and b and for any size_t i and size_t j such that i is less than the length of a and j is less than the length of b. This property indicates an absence of aliasing and may be used to advantage by optimizing compilers.286)
- 5. The reference returned by the subscript operator for an array is guaranteed to be valid until the member function resize(size_t, T) (26.6.2.8) is called for that array or until the lifetime of that array ends, whichever happens first.
- 6. If the subscript operator is invoked with a size_t argument whose value is not less than the length of the array, the behavior is undefined.

286) Compilers may take advantage of inlining, constant propagation, loop fusion, tracking of pointers obtained from operator new, and other techniques to generate efficient valarrays.
