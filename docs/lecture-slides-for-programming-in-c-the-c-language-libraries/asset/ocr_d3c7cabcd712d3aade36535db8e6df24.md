```
```cpp
#include <memory>
#include <array>
#include <string>
#include <iostream>

using namespace std::literals;

int main() {
    std::array<std::shared_ptr<const std::string>, 3> all = {
        std::make_shared<const std::string>("apple"s),
        std::make_shared<const std::string>("orange"s),
        std::make_shared<const std::string>("banana"s)
    };
    std::array<std::shared_ptr<const std::string>, 2> some = {
        all[0], all[1]
    };

    for (auto& x : all) {
        std::cout << *x << ' ' << x.use_count() << '\n';
    }
}

/* output:
apple 2
orange 2
banana 1
*/
```
```