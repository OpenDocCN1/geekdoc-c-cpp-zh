# Functor Example

```
#include <iostream>
#include <vector>
#include <algorithm>

struct MultiplyBy { // Functor class
    MultiplyBy(double factor) : factor_(factor) {}
    double operator()(double x) const
    {return factor_ * x;}
private:
    double factor_; // multiplicative factor
};

int main() {
    MultiplyBy mb(2.0);
    std::vector<double> v{1.0, 2.0, 3.0};
    // v contains 1 2 3
    std::transform(v.begin(), v.end(), v.begin(), mb);
    // v contains 2 4 6
    for (auto i : v) {std::cout << i << '\n';}
}
```