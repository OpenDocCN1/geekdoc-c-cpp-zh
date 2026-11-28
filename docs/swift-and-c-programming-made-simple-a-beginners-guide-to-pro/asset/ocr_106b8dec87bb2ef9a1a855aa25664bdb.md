```
```cpp
#include <iostream>

int main() {
    int a = 5;

    a += 3;  // Equivalent to: a = a + 3;
    a -= 2;  // Equivalent to: a = a - 2;
    a *= 4;  // Equivalent to: a = a * 4;
    a /= 2;  // Equivalent to: a = a / 2;
    a %= 3;  // Equivalent to: a = a % 3;

    std::cout << "Updated value of 'a': " << a << std::endl;

    return 0;
}
```
```

In the above code, the variable `a` initially holds the value 5. The compound assignment operators are used to modify the value of `a` by performing arithmetic operations and assigning the results back to `a`. The updated value of `a` is then displayed using `std::cout`.

# ## Precedence and Associativity of Operators