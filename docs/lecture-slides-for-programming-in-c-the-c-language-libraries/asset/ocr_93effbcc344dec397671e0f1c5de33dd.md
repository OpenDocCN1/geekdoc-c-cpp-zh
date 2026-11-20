```
// templates_1_0.cpp

#include <iostream>
#include <complex>
#include "templates_1_1.hpp"

int main() {
    std::complex a(0.0, 1.0);
    auto b = square(a);
    std::cout << b << '\n';
}
```

```
// templates_1_1.hpp

template <class T>
T square(const T &);
```

```
// templates_1_1.cpp

#include "templates_1_1.hpp"

template <class T>
T square(const T & x) {
    return x * x;
}
```