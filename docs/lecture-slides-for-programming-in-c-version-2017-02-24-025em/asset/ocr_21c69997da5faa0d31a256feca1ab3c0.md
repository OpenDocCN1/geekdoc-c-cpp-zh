```
#include <iostream>
#include <type_traits>
#include <cmath>

// integral version (uses left shift)
template <class T>
std::enable_if_t<std::is_integral<T>::value, T>
mult_by_pow_2(T x, unsigned int n) {
    std::cerr << "integral version\n";
    return x << n;
}

// floating-point version (uses pow)
template <class T>
std::enable_if_t<std::is_floating_point<T>::value, T>
mult_by_pow_2(T x, unsigned int n) {
    std::cerr << "floating-point version\n";
    return x * std::pow(2.0, n);
}

int main() {
    std::cout << mult_by_pow_2(2, 2) << '\n';
    // will call integral version
    std::cout << mult_by_pow_2(0.5, 4) << '\n';
    // will call floating-point version
}
```