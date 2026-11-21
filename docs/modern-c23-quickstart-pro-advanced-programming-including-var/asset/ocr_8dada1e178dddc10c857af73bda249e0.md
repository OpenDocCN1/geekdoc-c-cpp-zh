```
#include

// Helper function to determine if a type is numeric

templateT>

constexpr bool is_numeric = std::is_arithmetic::value;

// Variadic template function to sum only numeric arguments

templateArgs>

auto sum_numeric(Args&... args) {

    return (0 + ... + (is_numeric ? args : 0)); // Fold expression with
conditional
}

int main() {

std::cout << sum_numeric(1, 2.5, "Hello", 42, 'A') << std::endl; // Outputs: 45.5

return 0;

}
```