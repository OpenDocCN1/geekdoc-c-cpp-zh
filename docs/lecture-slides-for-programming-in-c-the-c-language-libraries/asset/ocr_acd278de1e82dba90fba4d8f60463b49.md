```
#include <array>
#include <iostream>
#include <algorithm>

int main() {
  // Fixed-size array with 4 elements.
  std::array<int, 4> a{2, 4, 3, 1};

  // Print elements of array.
  for (auto i = a.cbegin(); i != a.cend(); ++i) {
    std::cout << ' ' << *i;
  }
  std::cout << '\n';

  // Sort elements of array.
  std::sort(a.begin(), a.end());

  // Print elements of array.
  for (auto i = a.cbegin(); i != a.cend(); ++i) {
    std::cout << ' ' << *i;
  }
  std::cout << '\n';
}
```