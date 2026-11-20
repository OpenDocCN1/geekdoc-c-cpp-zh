```
```cpp
template <std::size_t N, std::size_t Align>
template <std::size_t ReqAlign>
char* arena<N, Align>::align(char* ptr, std::size_t n, std::size_t max) {
    void* p = ptr;
    return static_cast<char*>(std::align(ReqAlign, n, p, max));
}

template <std::size_t N, std::size_t Align>
template <std::size_t ReqAlign>
void* arena<N, Align>::allocate(std::size_t n) {
    char* ptr = this->align<std::max(Align, ReqAlign)>(ptr_, n, free());
    if (!ptr) {throw std::bad_alloc();}
    ptr_ = ptr + n;
    return ptr;
}
```
```