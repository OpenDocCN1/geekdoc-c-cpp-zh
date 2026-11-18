```
Returns: !x.

template <class T, class D>
  bool operator!=(const unique_ptr<T, D>& x, nullptr_t) noexcept;
template <class T, class D>
  bool operator!=(nullptr_t, const unique_ptr<T, D>& x) noexcept;
```

```
Returns: (bool)x.

template <class T, class D>
  bool operator<(const unique_ptr<T, D>& x, nullptr_t);
template <class T, class D>
  bool operator<(nullptr_t, const unique_ptr<T, D>& x);
```

Requires: The specialization less<unique_ptr<T, D>>:pointer> shall be a function object type (20.8) that induces a strict weak ordering (25.4) on the pointer values.

```
Returns: The first template function returns less<unique_ptr<T, D>>:pointer>()(x.get(), nullptr). The second template function returns less<unique_ptr<T, D>>:pointer>()(nullptr, x.get()).

template <class T, class D>
  bool operator<(const unique_ptr<T, D>& x, nullptr_t);
template <class T, class D>
  bool operator<(nullptr_t, const unique_ptr<T, D>& x);
```

```
Returns: The first template function returns nullptr < x. The second template function returns x < nullptr.

template <class T, class D>
  bool operator>(const unique_ptr<T, D>& x, nullptr_t);
template <class T, class D>
  bool operator>(nullptr_t, const unique_ptr<T, D>& x);
```

```
Returns: The first template function returns !(nullptr < x). The second template function returns !(x < nullptr).

template <class T, class D>
  bool operator>=(const unique_ptr<T, D>& x, nullptr_t);
template <class T, class D>
  bool operator>=(nullptr_t, const unique_ptr<T, D>& x);
```

Returns: The first template function returns !(x < nullptr). The second template function returns !(nullptr < x).

# 20.7.2 Shared-ownership pointers

# 20.7.2.1 Class bad_weak_ptr

```
namespace std {
  class bad_weak_ptr: public std::exception {
    public:
      bad_weak_ptr() noexcept;
    };
  } // namespace std
```

1 An exception of type bad_weak_ptr is thrown by the shared_ptr constructor taking a weak_ptr.

§ 20.7.2.1