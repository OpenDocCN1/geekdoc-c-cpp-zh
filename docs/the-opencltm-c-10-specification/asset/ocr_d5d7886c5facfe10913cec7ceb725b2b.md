```
```
template<class T>
bool operator!=(const constant_ptr<T>& 0x, nullptr_t) noexcept;
template<class T>
bool operator!=(nullptr_t, const constant_ptr<T>& 0x) noexcept;
template<class T>
bool operator<(const constant_ptr<T>& 0x, nullptr_t) noexcept;
template<class T>
bool operator<(nullptr_t, const constant_ptr<T>& 0x) noexcept;
template<class T>
bool operator>(const constant_ptr<T>& 0x, nullptr_t) noexcept;
template<class T>
bool operator>(nullptr_t, const constant_ptr<T>& 0x) noexcept;
template<class T>
bool operator<=(const constant_ptr<T>& 0x, nullptr_t) noexcept;
template<class T>
bool operator<=(nullptr_t, const constant_ptr<T>& 0x) noexcept;
template<class T>
bool operator>=(const constant_ptr<T>& 0x, nullptr_t) noexcept;
template<class T>
bool operator>=(nullptr_t, const constant_ptr<T>& 0x) noexcept;
template<class T>
void swap(constant_ptr<T>& a, constant_ptr<T>& b) noexcept;
}
```
```

# Constructors

```
```
constexpr global_ptr() noexcept;
constexpr local_ptr() noexcept;
constexpr private_ptr() noexcept;
constexpr constant_ptr() noexcept;
```
```

Constructs an object which points to nothing.

```
```
explicit global_ptr(pointer p) noexcept;
explicit local_ptr(pointer p) noexcept;
explicit private_ptr(pointer p) noexcept;
explicit constant_ptr(pointer p) noexcept;
```
```

Constructs an object which points to p.

```
```
global_ptr(const global_ptr 0) noexcept;
local_ptr(const local_ptr 0) noexcept;
private_ptr(const private_ptr 0) noexcept;
constant_ptr(const constant_ptr 0) noexcept;
```
```