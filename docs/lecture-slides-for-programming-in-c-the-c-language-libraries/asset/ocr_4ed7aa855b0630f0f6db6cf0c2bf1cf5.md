# # Operator Array Delete Examples

```
```cpp
#include <new>
#include <cassert>

void func_1() {
    // allocating operator array new
    int* ip = static_cast<int*>(::operator new[](1000 * sizeof(int)));
    assert(ip);
    ::operator delete[](ip);
}

void func_2() {
    int* ip = static_cast<int*>(::operator new[](1000 * sizeof(int),
    std::nothrow));
    // ip may be null
    ::operator delete[](ip);
}
```
```