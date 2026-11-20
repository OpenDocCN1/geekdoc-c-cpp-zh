```
#include <iostream>

int main()
{
    int count = 5;
    // Must use mutable in order to be able to
    // modify count member.
    auto get_count = [count]() mutable -> int {
        return count++;
    };

    int c;
    while ((c = get_count()) < 10) {
        std::cout << c << '\n';
    }
}
```

+   * operator() is declared as const member function unless mutable keyword used
+   * const member function cannot change (non-static) data members