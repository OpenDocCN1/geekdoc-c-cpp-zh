+   - interface and implementation split across two classes: (i.e., handle class and body class)
+   - known as pointer to implementation (pimpl) idiom
+   - can be used, for example, to reduce compile-time dependencies (to facilitate faster compiles)
+   - class object has pointer that owns implementation object

```
#include <memory>

class Widget {
// ...
private:
    class Impl; // defined elsewhere
    const std::unique_ptr<Impl> impl_;
    // incomplete type Impl is allowed
    // ...
};
```