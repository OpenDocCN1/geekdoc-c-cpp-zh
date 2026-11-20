
A program similar to the following can print the values of these named constants on your system:

```cpp
#include <iostream>
#include <cfloat>
using namespace std;
int main()
{
    cout << "Approximate number of significant digits "
         << "in a float value " << FLT_DIG << endl;
    cout << "Maximum positive float value " << FLT_MAX
         << endl;
    cout << "Minimum positive float value " << FLT_MIN
         << endl;
    cout << "Approximate number of significant digits "
         << "in a double value " << DBL_DIG << endl;
    cout << "Maximum positive double value " << DBL_MAX
         << endl;
    cout << "Minimum positive double value " << DBL_MIN
         << endl;
    cout << "Approximate number of significant digits "
         << "in a long double value " << LDBL_DIG << endl;
    cout << "Maximum positive long double value " << LDBL_MAX
         << endl;
    cout << "Minimum positive long double value " << LDBL_MIN
         << endl;
    return 0;
}
```

## Header File climits (limits.h)

In Chapter 2, we listed the largest and smallest values belonging to the integral data types. We also remarked that these values are system dependent. These largest and smallest values are stored in named constants. The header file climits contains many such named constants. The following table lists some of these constants.

| Named Constant | Description |
|---|---|
| CHAR_BIT | Number of bits in a byte |
| CHAR_MAX | Maximum char value |
| CHAR_MIN | Minimum char value |
| SHRT_MAX | Maximum short value |
| SHRT_MIN | Minimum short value |
| INT_MAX | Maximum int value |
| INT_MIN | Minimum int value |
| LONG_MAX | Maximum long value |
| LONG_MIN | Minimum long value |
| LLONG_MAX | Maximum long long value |
| LLONG_MIN | Minimum long long value |
| UCHAR_MAX | Maximum unsigned char value |
| USHRT_MAX | Maximum unsigned short value |
| UINT_MAX | Maximum unsigned int value |
| ULONG_MAX | Maximum unsigned long value |

A program similar to the following can print the values of these named constants on your system:

```cpp
#include <iostream>
#include <climits>

using namespace std;

int main()
{
    cout << "Number of bits in a byte " << CHAR_BIT << endl;
    cout << "Maximum char value " << CHAR_MAX << endl;
    cout << "Minimum char value " << CHAR_MIN << endl;
    cout << "Maximum short value " << SHRT_MAX << endl;
    cout << "Minimum short value " << SHRT_MIN << endl;
    cout << "Maximum int value " << INT_MAX << endl;
    cout << "Minimum int value " << INT_MIN << endl;
    cout << "Maximum long value " << LONG_MAX << endl;
    cout << "Minimum long value " << LONG_MIN << endl;
    cout << "Maximum long long value " << LLONG_MAX << endl;
    cout << "Minimum long long value " << LLONG_MIN << endl;
    cout << "Maximum unsigned char value " << UCHAR_MAX << endl;
    cout << "Maximum unsigned short value " << USHRT_MAX
    << endl;
    cout << "Maximum unsigned int value " << UINT_MAX << endl;
    cout << "Maximum unsigned long value " << ULONG_MAX
    << endl;

    return 0;
}
```

## Header File cmath (math.h)

The following table shows various math functions.

| Function Name and Parameters | Parameter(s) Type | Function Return Value |
|---|---|---|
| `acos(x)` | x is a floating-point expression, -1.0 ≤ x ≤ 1.0 | Arc cosine of x, a value between 0.0 and π |
| `asin(x)` | x is a floating-point expression, -1.0 ≤ x ≤ 1.0 | Arc sine of x, a value between -π/2 and π/2 |
| `atan(x)` | x is a floating-point expression | Arc tan of x, a value between -π/2 and π/2 |
| `ceil(x)` | x is a floating-point expression | The smallest whole number ≥ x, ("ceiling" of x) |
| `cos(x)` | x is a floating-point expression, x is measured in radians | Trigonometric cosine of the angle |
| `cosh(x)` | x is a floating-point expression | Hyperbolic cosine of x |
| `exp(x)` | x is a floating-point expression | The value e raised to the power of x; (e = 2.718...) |
| `fabs(x)` | x is a floating-point expression | Absolute value of x |
| `floor(x)` | x is a floating-point expression | The largest whole number ≤ x; ("floor" of x) |
| `log(x)` | x is a floating-point expression, in which x > 0.0 | Natural logarithm (base e) of x |
| `log10(x)` | x is a floating-point expression, in which x > 0.0 | Common logarithm (base 10) of x |
| `pow(x,y)` | x and y are floating-point expressions. If x = 0.0, y must be positive; if x ≤ 0.0, y must be a whole number. | x raised to the power of y |
| `sin(x)` | x is a floating-point expression; x is measured in radians | Trigonometric sine of the angle |
| `sinh(x)` | x is a floating-point expression | Hyperbolic sine of x |
| `sqrt(x)` | x is a floating-point expression, in which x ≥ 0.0 | Square root of x |
| `tan(x)` | x is a floating-point expression; x is measured in radians | Trigonometric tangent of the angle |
| `tanh(x)` | x is a floating-point expression | Hyperbolic tangent of x |

## Header File cstddef (stddef.h)

Among others, this header file contains the definition of the following symbolic constant:
NULL: The system-dependent null pointer (usually 0)

## Header File cstring (string.h)

The following table shows various string functions.

| Function Name and Parameters | Parameter(s) Type | Function Return Value |
|---|---|---|
| `strcat(destStr, srcStr)` | destStr and srcStr are null-terminated char arrays; destStr must be large enough to hold the result | The base address of destStr is returned; srcStr, including the null character, is concatenated to the end of destStr |
| `strcmp(str1, str2)` | str1 and str2 are null-terminated char arrays | The returned value is as follows:
- An int value < 0 if str1 < str2
- An int value 0 if str1 = str2
- An int value > 0 if str1 > str2 |
| `strcpy(destStr, srcStr)` | destStr and srcStr are null-terminated char arrays | The base address of destStr is returned; srcStr is copied into destStr |
| `strlen(str)` | str is a null-terminated char array | An integer value >= 0 specifying the length of the str (excluding the '\0') is returned |

## Header File string

This header file—not to be confused with the header file cstring—supplies a programmer-defined data type named string. Associated with the string type are a data type string::size_type and a named constant string::npos. These are defined as follows:

| string::size_type | An unsigned integer type |
|---|---|
| string::npos | The maximum value of type string::size_type |

The type string contains several functions for string manipulation. In addition to the string functions listed in Table 7-1, the following table describes additional string functions. In this table, we assume that strVar is a string variable and str is a string variable, a string constant, or a character array. The name of the function is shown in bold.

| Expression | Effect |
|---|---|
| getline(istreamVar, strVar); | istreamVar is an input stream variable (of type istream or ifstream). Characters until the newline character are input from istreamVar and stored in strVar. (The newline character is read but not stored into strVar.) The value returned by this function is usually ignored. |
| strVar.append(str, n); | The first n characters of the character array str are appended to strVar. |
| strVar.c_str(); | The base address of a null-terminated C-string corresponding to the characters in strVar. |
| `strVar.capacity()` | Returns the size of the storage allocated for `strVar`. |
| `strVar.erase(pos);` | pos is a parameter of type string::size_type. Removes all of the characters from strVar starting at index pos. |
| `strVar.resize(n, ch);` | Changes the size of storage allocation for strVar to n. If n is less than the current storage size of strVar, the storage size of the string is truncated to n. If n is greater than the current storage size, the string is expanded to size n and the additional space is filled with copies of the character specified by the char variable ch. |
