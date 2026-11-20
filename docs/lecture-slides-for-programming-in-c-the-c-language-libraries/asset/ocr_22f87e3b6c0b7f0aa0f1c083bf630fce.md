# Optional Value Example: Code (3)

```
```cpp
template <class T, class Alloc>
optval<T, Alloc>::optval(std::allocator_arg_t, const allocator_type& alloc,
    optval& other) noexcept : Alloc(alloc) {
    value_ = other.value_;
    other.value_ = nullptr;
}

template <class T, class Alloc>
optval<T, Alloc>::optval(std::allocator_arg_t, const allocator_type& alloc,
    const T& value) : Alloc(alloc), value_(nullptr)
{value_ = copy_(alloc_(), value);}

template <class T, class Alloc>
optval<T, Alloc>::optval(const T& value) : optval(std::allocator_arg,
    allocator_type(), value) {}

template <class T, class Alloc>
optval<T, Alloc>::~optval()
{clear();}
```
```