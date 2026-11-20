# Using auto, decltype, and std::function

```
#include <iostream>
#include <functional>
std::function<double(double)> linear(double a, double b) {
    return [=](double x){return a * x + b;};
}
int main() {
    // type of f is std::function<double(double)>
    auto f = linear(2.0, -1.0);
    // g has closure type
    auto g = [](double x){return 2.0 * x - 1.0;};
    double (*u)(double) = [](double x){return 2.0 * x - 1.0;};
    // h has same type as g
    decltype(g) h = g;
    for (double x = 0.0; x < 10.0; x += 1.0) {
        std::cout << x << ' ' << f(x) << ' ' << g(x) <<
            ' ' << h(x) << (*u)(x) << '\n';
    }
}
```

+   - applying function-call operator to f much slower than in case of g and h
+   - when std::function used, inlining of called function probably not possible
+   - when functor used directly (via function-call operator) inlining is very likely
+   - prefer auto over std::function for storing closures