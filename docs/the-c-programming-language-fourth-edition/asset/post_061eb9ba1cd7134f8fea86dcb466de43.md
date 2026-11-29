
In the two-argument constructors, the value comes before the number of elements. This differs from the convention for standard containers (§31.3.2).

The number of elements of an argument valarray to a copy constructor determines the size of the resulting valarray.

Most programs need data from tables or input. In addition to initializer lists, this is supported by a constructor that copies elements from a built-in array. For example:

```cpp
void f(const int* p, int n)
{
    const double vd[] = {0,1,2,3,4};
    const int vi[] = {0,1,2,3,4};
    valarray<double> v1{vd,4};
    // 4 elements: 0,1,2,3
    valarray<double> v2{vi,4};
    // type error: vi is not pointer to double
    valarray<double> v3{vd,8};
    // undefined: too few elements in initializer
    valarray<int> v4{p,n};
    // p had better point to at least n ints
}
```

The valarray and its auxiliary facilities were designed for high-speed computing. This is reflected in a few constraints on users and by a few liberties granted to implementers. Basically, an implementer of valarray is allowed to use just about every optimization technique you can think of. The valarray operations are assumed to be free of side effects (except on their explicit arguments, of course), valarrays are assumed to be alias free, and the introduction of auxiliary types and the elimination of temporaries is allowed as long as the basic semantics are maintained. There is no range checking. The elements of a valarray must have the default copy semantics (§8.2.6).

Assignment can be with another valarray, a scalar, or a subset of a valarray:

### valarray<T> Assignments (§iso.26.6.2.3)

- `va2=va`
  Copy assignment: va2.size() becomes va.size()
- `va2=move(va)`
  Move assignment: va becomes empty
- `va=t`
  Scalar assignment: each element of va is a copy of t
- `va={args}`
  Assignment from the initializer_list {args}; the number of elements of va becomes {args}.size()
- `va=a`
  Assignment from a; a.size() must equal va.size(); a can be a slice_array, gslice_array, mask_array, or indirect_array
- `va@=va2`
  v[i]@=va2[i] for each element of va; @ can be /, %, +, -, ^, &, |, <<, or >>
- `va@=t`
  v[i]@=t for each element of va; @ can be /, %, +, -, ^, &, |, <<, or >>

A valarray can be assigned to another of the same size. As one would expect, v1=v2 copies every element of v2 into its corresponding position in v1. If valarrays have different sizes, the result of assignment is undefined.

In addition to this conventional assignment, it is possible to assign a scalar to a valarray. For example, v=7 assigns 7 to every element of the valarray v. This may be surprising to some programmers and is best understood as an occasionally useful degenerate case of the operator assignment operations. For example:

```cpp
valarray<int> v {1,2,3,4,5,6,7,8};

v *= 2;
// v=={2,4,6,8,10,12,14,16}

v = 7;
// v=={7,7,7,7,7,7,7,7}
```

## 40.5.2 Subscripting

Subscripting can be used to select an element of a valarray or a subset of its elements:

### valarray<T> Subscripting (§iso.26.6.2.4, §iso.26.6.2.5)

- `t=va[i]`
  Subscripting: t is a reference to the ith element of va; no range checking
- `a2=va[x]`
  Subset: x is a slice, a gslice, valarray<bool>, or a valarray<size_t>

Each operator[] returns a subset of the elements from a valarray. The return type (the type of the object representing the subset) depends on the argument type. For **const** arguments, the result contains copies of elements. For non-**const** arguments, the result holds references to elements. Since C++ doesn't directly support arrays of references (e.g., we can't say **valarray<int&>**), the implementation will somehow simulate this. This can be done efficiently. An exhaustive list, with examples (based on §iso.26.6.2.5.), is in order. In each case, the subscript describes the elements to be returned, and **v1** must be a **valarray** with an appropriate length and element type:

- A slice of a const valarray:

```cpp
valarray<T> operator[](slice) const;// copy of elements
// ...
const valarray<char> v0 {"abcdefghijklmnop",16};
valarray<char> v1 {v0[slice(2,5,3)]};
// {"cfilo",5}
```

- A slice of a non-const valarray:

```cpp
slice_array<T> operator[](slice);
// references to elements
// ...
valarray<char> v0 {"abcdefghijklmnop",16};
valarray<char> v1 {"ABCDE",5};
v0[slice(2,5,3)] = v1;
// v0=={"abAdeBghCjkDmnEp",16}
```

- A gslice of a const valarray:

```cpp
valarray<T> operator[](const gslice&) const; // copies of elements
// ...
const valarray<char> v0 {"abcdefghijklmnop",16};
const valarray<size_t> len {2,3};
const valarray<size_t> str {7,2};
valarray<char> v1 {v0[gslice(3,len,str)]};
// v1=={"dfhkmo",6}
```

- A gslice of a non-const valarray:

```cpp
gslice_array<T> operator[](const gslice&);
// references to elements
// ...
valarray<char> v0 {"abcdefghijklmnop",16};
valarray<char> v1 {"ABCDE",5};
const valarray<size_t> len {2,3};
const valarray<size_t> str {7,2};
v0[gslice(3,len,str)] = v1;
// v0=={"abcAcBgCijDlEnFp",16}
```

- A valarray<bool> (a mask) of a const valarray:

```cpp
valarray<T> operator[](const valarray<bool>&) const;
// copies of elements
// ...
const valarray<char> v0 {"abcdefghijklmnop",16};
const bool vb[] {false, false, true, true, false, true};
valarray<char> v1 {v0[valarray<bool>(vb, 6)]};
// v1=={"cdf",3}
```

- A valarray<bool> (a mask) of a non-const valarray:

```cpp
mask_array<T> operator[](const valarray<bool>&);
// references to elements
// ...
valarray<char> v0 {"abcdefghijklmnop", 16};
valarray<char> v1 {"ABC",3};
const bool vb[] {false, false, true, true, false, true};
v0[valarray<bool>(vb,6)] = v1;
// v0=={"abABcGhijklmnop",16}
```

- A valarray<size_t> (a set of indices) of a const valarray:

```cpp
valarray<T> operator[](const valarray<size_t>&) const; // copies of elements
// ...
const valarray<char> v0 {"abcdefghijklmnop",16};
const size_t vi[] {7, 5, 2, 3, 8};
valarray<char> v1 {v0[valarray<size_t>(vi,5)]};
// v1=={"hfcdi",5}
```

- A valarray<size_t> (a set of indices) of a non-const valarray:

```cpp
indirect_array<T> operator[](const valarray<size_t>&); // references to elements
// ...
valarray<char> v0 {"abcdefghijklmnop",16};
valarray<char> v1 {"ABCDE",5};
const size_t vi[] { 7, 5, 2, 3, 8};
v0[valarray<size_t>{vi,5}] = v1; // v0=={"abCDeBgAEjklmnop",16}
```

Note that subscripting with a mask (a valarray<bool>) yields a mask_array, and subscripting with a set of indices (a valarray<size_t>) yields an indirect_array.

## 40.5.3 Operations

The purpose of valarray is to support computation, so a host of basic numerical operations are directly supported:

### valarray<T> Member Operations (§iso.26.6.2.8)

- `va.swap(va2)`
  Exchange elements of va and va2; noexcept;
- `n=va.size()`
  n is the number of elements of va
- `t=va.sum()`
  t is the sum of elements of va computed using +=
- `t=va.min()`
  t is the smallest element of va found using <
- `t=va.max()`
  t is the largest element of va found using <
- `va2=va.shift(n)`
  Linear right shift of elements
- `va2=va.cshift(n)`
  Circular right shift of elements
- `va2=va.apply(f)`
  Apply f: the value of each element va2[i] is va[f(i)]
- `va.resize(n,t)`
  Make va a valarray with n elements with the value t
- `va.resize(n)`
  Make va a valarray with n elements; default initialized elements

There is no range checking: the effect of using a function that tries to access an element of an empty valarray is undefined. Note that resize() does not retain any old values.

### valarray<T> Operations (§iso.26.6.2.6, §iso.26.6.2.7)

v or v2, but not both, can be a scalar; for arithmetic operations, the result is a valarray<T>

- `swap(va,va2)`
  va.swap(va2)
- `va3=va@va2`
  Perform @ on elements of va and va2, yielding va3; @ can be +, -, *, /, %, &, |, ^, <<, >>, &&, ||
- `vb=v@v2`
  Perform @ on elements of v and v2, yielding a valarray<bool>; @ can be ==, !=, <, <=, >, >=
- `v2=@(v)`
  Perform @() on elements of v, yielding v2; @ can be abs, acos, asin, atan, cos, cosh, exp, log, log10
- `v3=atan2(v,v2)`
