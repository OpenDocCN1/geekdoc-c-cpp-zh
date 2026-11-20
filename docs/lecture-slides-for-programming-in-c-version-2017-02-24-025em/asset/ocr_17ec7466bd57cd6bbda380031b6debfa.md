```
```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main() {
  std::vector<int> v{0, 1, 2, 3, 4, 5, 6, 7};
  // sort elements of vector in descending order
  std::sort(v.begin(), v.end(),
    [](auto i, auto j) {return i > j;});
  std::for_each(v.begin(), v.end(),
    [](auto i) {std::cout << i << '\n';});
}
```
```