```
#include <cassert>
#include <string>
#include <iostream>
#include "optional_l_util.hpp"

int main() {
    optval<std::string> s;
    assert(!s.has_value());
    s.set("Hello, World");
    assert(s.has_value());
    std::cout << s.get() << '\n';
    s.clear();
    assert(!s.has_value());
}
```