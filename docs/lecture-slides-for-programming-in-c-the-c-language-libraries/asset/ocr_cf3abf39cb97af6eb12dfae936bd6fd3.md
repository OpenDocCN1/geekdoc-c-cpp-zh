```
```cpp
#include <iostream>
#include <vector>

int main() {
    std::vector<double> values;

    // ...

    // Erase all elements and then read elements from
    // standard input.
    values.clear();
    double x;
    while (std::cin >> x) {
        values.push_back(x);
    }

    std::cout << "number of values read: " <<
        values.size() << '\n';

    // Loop over all elements and print the number of
    // negative elements found.
    int count = 0;
    for (auto i = values.cbegin(); i != values.cend(); ++i) {
        if (*i < 0.0) {
            ++count;
        }
    }

    std::cout << "number of negative values: " << count <<
        '\n';
}
```
```