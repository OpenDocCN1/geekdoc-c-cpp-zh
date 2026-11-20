```
#include <iostream>
#include <complex>
#include <string>

int main() {
    using namespace std::literals;
    auto add = [](auto x, auto y) {return x + y;};
    std::cout << add(1, 2) << ' ' << add(1.0, 2.0) << ' '
        << add(1.0, 2.0i) << ' ' << add("Jell"s, "o"s) << '\n';
}
```

```
#include <iostream>
#include <complex>
#include <string>

struct Add {
    template <class T, class U>
    auto operator()(T x, U y) {return x + y;};
};

int main() {
    using namespace std::literals;
    Add add;
    std::cout << add(1, 2) << ' ' << add(1.0, 2.0) << ' '
        << add(1.0, 2.0i) << ' ' << add("Jell"s, "o"s) << '\n';
}
```