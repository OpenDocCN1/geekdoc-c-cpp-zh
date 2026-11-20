# Temporary Heap-Allocated Objects

+   - create heap-allocated object for temporary use inside function/block
+   - object will be automatically deallocated upon leaving function/block

```
#include <memory>

void func() {
    // ...
    int size = /* ... */;
    auto buffer(std::make_unique<char[]>(size));
    // ... (use buffer)
    // when buffer destroyed, pointee automatically
    // freed
}
```