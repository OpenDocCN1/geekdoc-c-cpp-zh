```
```cpp
#include <iostream>
#include <string>
#include <tuple>

template <class... Ts>
using My_tuple = std::tuple<bool, Ts...>;

int main() {
    My_tuple<int, std::string> t(true, 42,
        "meaning of life");
    std::cout << std::get<0>(t) << ' '
        << std::get<1>(t) << ' '
        << std::get<2>(t) << '\n';
}

/* Output:
1 42 meaning of life
*/
```
```