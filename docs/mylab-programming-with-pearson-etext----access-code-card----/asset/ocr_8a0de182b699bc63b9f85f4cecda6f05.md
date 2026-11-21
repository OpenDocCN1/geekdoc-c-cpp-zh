```
The following items were extracted
from the istringstream object:
string: Input
string: test
int: 123
double: 4.7
char: A
inputString is empty
```

Fig. 21.12 | Demonstrating input from an istringstream object. (Part 2 of 2.)

The data is then output in lines 20–23. The program attempts to read from input-testString again in line 27. The if condition in line 30 uses function good (Section 13.8) to test if any data remains. Because no data remains, the function returns false and the else part of the if...else statement is executed.

# 21.13 C++11 Numeric Conversion Functions

C++11 now contains functions for converting from numeric values to strings and from strings to numeric values. Though you could previously perform such conversions using other techniques, the functions presented in this section were added for convenience.

# Converting Numeric Values to string Objects

C++11's to_string function (from the <string> header) returns the string representation of its numeric argument. The function is overloaded for types int, unsigned int, long, unsigned long, long long, unsigned long long, float, double and long double.

# Converting string Objects to Numeric Values

C++11 provides eight functions (Fig. 21.13; from the <string> header) for converting string objects to numeric values. Each function attempts to convert the beginning of its string argument to a numeric value. If no conversion can be performed, each function throws an invalid_argument exception. If the result of the conversion is out of range for the function's return type, each function throws an out_of_range exception.

| Function | Return type | Function | Return type |
|---|---|---|---|
| Functions that convert to integral types | | Functions that convert to floating-point types | |
| stoi | int | stof | float |
| stol | long | stod | double |
| stoul | unsigned long | stold | long double |
| stoll | long long | | |
| stoull | unsigned long long | | |

Fig. 21.13 | C++11 functions that convert from strings to numeric types.