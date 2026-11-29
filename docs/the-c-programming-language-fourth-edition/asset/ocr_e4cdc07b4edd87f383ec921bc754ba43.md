type (the type of the object representing the subset) depends on the argument type.

For **const** arguments, the result contains copies of elements. For non-**const** arguments, the result holds references to elements. Since C++ doesn't directly support arrays of references (e.g., we can't say **valarray<int&>** ), the implementation will somehow simulate this. This can be done efficiently. An exhaustive list, with examples (based on $iso.26.6.2.5.), is in order. In each case, the subscript describes the elements to be returned, and **v1** must be a **vallarray** with an appropriate length and element type:

+   • A slice of a const valarray:

```
```cpp
valarray<T> operator[](slice) const;// copy of elements
// ...
```
```

```
```cpp
const valarray<char> v0 {"abcdefghijklmnop",16};
valarray<char> v1 {v0[slice(2,5,3)]};
// {"cfilo",5}
```
```

ptg10564057

+   • A slice of a non-const valarray:

```
```cpp
slice_array<T> operator[](slice);
// references to elements
// ...
```
```

```
```cpp
valarray<char> v0 {"abcdefghijklmnop",16};
```
```