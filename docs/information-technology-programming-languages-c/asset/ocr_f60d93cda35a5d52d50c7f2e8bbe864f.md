The slice class represents a BLAS-like slice from an array. Such a slice is specified by a starting index, a length, and a stride.[280]

# 29.7.4.2 slice constructors [cons.slice]

```
slice();
slice(size_t start, size_t length, size_t stride);
slice(const slice&);
```

The default constructor is equivalent to slice(0, 0, 0). A default constructor is provided only to permit the declaration of arrays of slices. The constructor with arguments for a slice takes a start, length, and stride parameter.

[Example: slice(3, 8, 2) constructs a slice which selects elements 3, 5, 7, ... 17 from an array. — end example]

# 29.7.4.3 slice access functions [slice.access]

```
size_t start() const;
size_t size() const;
size_t stride() const;
```

Returns: The start, length, or stride specified by a slice object.

Complexity: Constant time.

# 29.7.5 Class template slice_array [template.slice.array]

# 29.7.5.1 Class template slice_array overview [template.slice.array.overview]

```
namespace std {
 template <class T> class slice_array {
 public:
 using value_type = T;
 void operator=(const valarray<T>&) const;
 void operator*=(const valarray<T>&) const;
 void operator/=(const valarray<T>&) const;
 void operator%=(const valarray<T>&) const;
 void operator+=(const valarray<T>&) const;
 void operator-=(const valarray<T>&) const;
 void operator&=(const valarray<T>&) const;
 void operator|=(const valarray<T>&) const;
 void operator^=(const valarray<T>&) const;
 void operator<<=(const valarray<T>&) const;
 void operator>>=(const valarray<T>&) const;
 slice_array(const slice_array&);
 ~slice_array();
 const slice_array& operator=(const slice_array&) const;
 void operator[](const T&) const;
 slice_array() = delete; // as implied by declaring copy constructor above
 };
}
```