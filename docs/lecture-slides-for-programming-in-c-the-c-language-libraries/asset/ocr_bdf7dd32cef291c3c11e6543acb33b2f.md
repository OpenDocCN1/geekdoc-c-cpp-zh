+   to determine if input operation failed, simply check if stream in failed state

+   if stream already known to be in failed state and need to determine specifically if failure due to EOF being encountered, then use eof

+   example of correct use of eof:

```
#include <iostream>

int main() {
    int x;
    // Loop while std::cin not in a failed state.
    while (std::cin >> x) {
        std::cout << x << '\n';
    }
    // Now std::cin must be in a failed state.
    // Use eof to determine the specific reason
    // for failure.
    if (std::cin.eof()) {
        std::cout << "EOF encountered\n";
    } else {
        std::cout << "input error (excluding EOF)\n";
    }
}
```