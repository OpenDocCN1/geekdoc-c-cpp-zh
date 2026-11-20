# # Comparison Functor Example

```
```cpp
#include <iostream>
#include <algorithm>
#include <cstdlib>
#include <vector>

int main() {
    std::vector<int> v{-3, 3, 4, 0, -2, -1, 2, 1, -4};
    std::sort(v.begin(), v.end(),
              [](int x, int y) {return abs(x) < abs(y);});
    for (auto x : v) std::cout << x << '\n';
}
```
```

```
```cpp
#include <iostream>
#include <algorithm>
#include <cstdlib>
#include <vector>

struct abs_less {
    bool operator()(int x, int y) const
    {return abs(x) < abs(y);}
};

int main() {
    std::vector<int> v{-3, 3, 4, 0, -2, -1, 2, 1, -4};
    std::sort(v.begin(), v.end(), abs_less());
    for (auto x : v) std::cout << x << '\n';
}
```
```