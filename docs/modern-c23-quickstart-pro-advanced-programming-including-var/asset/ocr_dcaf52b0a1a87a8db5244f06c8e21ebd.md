```
```cpp
// Overload for integral types

template<T>
std::enable_if_t, void>
process(T x) {
    std::cout << "Processing integral: " << x << std::endl;
}

// Overload for floating-point types

template<T>
std::enable_if_t, void>
process(T x) {
    std::cout << "Processing floating-point: " << x << std::endl;
}

// Overload for strings

void process(const std::string& x) {
```
```