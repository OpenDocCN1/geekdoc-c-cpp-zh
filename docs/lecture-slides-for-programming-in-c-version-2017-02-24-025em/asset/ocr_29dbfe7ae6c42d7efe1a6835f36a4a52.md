# Partially-Specialized Class Template

```
#include <iostream>

// unspecialized version
template <typename T, typename V>
struct Widget {
  Widget() {std::cout << "unspecialized\n";}
};

// partial specialization
template <typename T>
struct Widget<int, T> {
  Widget() {std::cout << "partial\n";}
};

// explicit specialization
template <>
struct Widget<int, int> {
  Widget() {std::cout << "explicit\n";}
};

int main() {
  Widget<double, int> w1; // unspecialized verion
  Widget<int, double> w2; // partial specialization
  Widget<int, int> w3; // explicit specialization
}
```