# Example: Vectorized Loop and Function

```
#include <cstddef>
#include <iostream>
#include <numeric>

#pragma omp declare simd notinbranch
float func(float a, float b) {
    return a * a + b * b;
}

int main() {
    constexpr std::size_t n = 65536;
    constexpr std::size_t align = 16 * alignof(float);
    alignas(align) static float a[n];
    alignas(align) static float b[n];
    alignas(align) static float c[n];
    std::iota(a, &a[n], 0);
    std::iota(b, &b[n], 0);
    #pragma omp simd aligned(a, b, c : align)
    for (int i = 0; i < n; ++i) {
        c[i] = func(a[i], b[i]);
    }
    for (auto x : c) {
        std::cout << x << '\n';
    }
}
```