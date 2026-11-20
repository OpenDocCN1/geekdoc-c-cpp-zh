```
```cpp
#include <iostream>

template <int... Args>
constexpr int int_array[] = {Args...};

int main() {
    for (auto i : int_array<1,2,4,8>) {
        std::cout << i << '\n';
    }
}

/* Output:
1
2
4
8
*/
```
```