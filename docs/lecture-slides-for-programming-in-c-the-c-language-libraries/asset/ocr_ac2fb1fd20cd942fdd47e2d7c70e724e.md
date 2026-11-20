```
#include <new>
#include <vector>
#include <cassert>
#include <utility>

void func_1() {
    int buffer;
    int* ip = new (static_cast<void*>(&buffer)) int(42);
    assert(ip == &buffer && buffer == 42);
}

void func_2() {
    alignas(int) char buffer[sizeof(int)];
    int* ip = new (static_cast<void*>(buffer)) int(42);
    assert(static_cast<void*>(ip) == buffer && *ip == 42);
}

template <class T, class... Args>
T* construct_at(void* ptr, Args&&... args) {
    return ::new (ptr) T(std::forward<Args>(args)...);
}

void func_3() {
    alignas(std::vector<int>) char buffer[sizeof(std::vector<int>)];
    std::vector<int>* vp = construct_at<std::vector<int>>(buffer, 1000, 42);
    assert(static_cast<void*>(vp) == buffer && vp->size() == 1000 &&
           (*vp)[0] == 42);
    // ... (destroy vector)
}
```