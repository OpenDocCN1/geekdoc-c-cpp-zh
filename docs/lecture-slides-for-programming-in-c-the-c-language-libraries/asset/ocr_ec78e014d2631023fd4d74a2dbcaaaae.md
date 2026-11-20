# # Qualified Names

+   - qualified name is name that specifies scope

+   - example:

```
```cpp
#include <iostream>

int main(int argc, char** argv) {
    for (int i = 0; i < 10; ++i) {
        std::cout << "Hello, world!" << std::endl;
    }
}
```
```

+   - in above example, names std::cout and std::endl are qualified, while names main, argc, argv, and i, are not qualified