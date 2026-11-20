# Operator Delete Overloads

```
void operator delete(void* ptr) noexcept;
void operator delete(void* ptr, std::size_t size)
noexcept;
void operator delete ( void* ptr,
std::align_val_t align) noexcept;
void operator delete ( void* ptr, std::size_t size,
std::align_val_t align) noexcept;
```

+   deallocates storage associated with object at address ptr, which was allocated by operator new