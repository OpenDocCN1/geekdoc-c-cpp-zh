# What is the difference between the terms float and double?

Float (single precision float type data) occupies four bytes. And double (double precision float type data) has an 8-byte capacity.

# Data types for floating-point numbers:

# Basic Floating point numbers - float:

Float requires a minimum of 32 bits to store but provides six decimal places between 1.2E-38 and 3.4E+38.

# Doubles - double:

Doubles the memory capacity of float (so at least 64 bits). In exchange, double may supply a range of 15 decimal places between 2.3E-308 and 1.7E+308.

# Increasing the range of possible doubles - long double:

A long double requires at least 80 bits. As a consequence, 19 decimal points between 3.4E-4932 and 1.1E+4932 are available.

The following example defines floating-point number variables using the float and double keywords:

# Example 3:

```
#include <stdio.h>
int main()
{
    float x = 0.1,
    y = 0.1,
    z = 0.1;
    float total = x + y + z;
    printf("The sum is %.20f\n", total);
    return 0;
}
```

Output: