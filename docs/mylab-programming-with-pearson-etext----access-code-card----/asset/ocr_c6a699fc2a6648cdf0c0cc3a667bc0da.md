# Fundamental Types

Figure C.1 lists C++’s fundamental types. The C++ Standard Document does not provide the exact number of bytes required to store variables of these types in memory. However, the C++ Standard Document does indicate how the memory requirements for fundamental types relate to one another. By order of increasing memory requirements, the signed integer types are signed char, short int, long int and long long int. This means that a short int must provide at least as much storage as a signed char; an int must provide at least as much storage as a short int; a long int must provide at least as much storage as an int; and a long long int must provide at least as much storage as a long int. Each signed integer type has a corresponding unsigned integer type that has the same memory requirements. Unsigned types cannot represent negative values, but can represent approximately twice as many positive values as their associated signed types. By order of increasing memory requirements, the floating-point types are float, double and long double. Like integer types, a double must provide at least as much storage as a float and a long double must provide at least as much storage as a double.

| Integral types | Floating-point types |
| :--- | :--- |
| bool | float |
| char | double |
| signed char | long double |
| unsigned char | |
| short int | |
| unsigned short int | |
| int | |
| unsigned int | |
| long int | |
| unsigned long int | |
| long long int | |
| unsigned long long int | |
| char16_t | |
| char32_t | |
| wchar_t | |

Fig. C.1 | C++ fundamental types.