# Variadic Function Template: maximum

```
```cpp
#include <type_traits>
#include <string>
#include <cassert>

using namespace std::string_literals;

template <typename T>
T maximum(const T& a) {return a;}

template <typename T1, typename T2>
typename std::common_type_t<const T1&, const T2&>
maximum(const T1& a, const T2& b) {
    return a > b ? a : b;
}

template <typename T1, typename T2, typename... Args>
typename std::common_type_t<const T1&, const T2&,
    const Args&...>
maximum(const T1& a, const T2& b, const Args&... args) {
    return maximum(maximum(a, b), args...);
}

int main() {
    assert(maximum(1) == 1);
    assert(maximum(1, 2, 3, 4, -1.4) == 4);
    assert(maximum(-1'000'000L, -42L, 10, 42.42) == 42.42);
    assert(maximum("apple"s, "zebra"s, "c++"s) == "zebra"s);
}
```
```