```
template <class T, std::size_t N>
void array<T, N>::clear() noexcept {
    std::destroy(buf_.start(), finish_);
    finish_ = buf_.start();
}
```