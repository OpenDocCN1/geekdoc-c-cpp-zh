# foo.hpp

```
```cpp
#ifndef foo_hpp
#define foo_hpp
namespace foo {
inline bool is_odd(int x) {return (x % 2) != 0;}
inline bool is_even(int x) {return (x % 2) == 0;}
}
#endif
```
```

# main.cpp

```
```cpp
#include <iostream>
#include "foo.hpp"
int main() {
    std::cout << foo::is_odd(42) << ' ' <<
        foo::is_even(42) << '\n';
}
```
```

# other.cpp

```
```cpp
#include "foo.hpp"
// ...
```
```