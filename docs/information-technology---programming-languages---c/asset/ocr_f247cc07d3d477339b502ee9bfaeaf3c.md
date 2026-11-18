```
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

§ 26.6.2.1