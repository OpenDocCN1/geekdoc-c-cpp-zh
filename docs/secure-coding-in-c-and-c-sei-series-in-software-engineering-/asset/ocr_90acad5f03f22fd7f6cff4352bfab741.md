| Specifier | Description |
|---|---|
| z | Specifies that a following d, i, o, u, x, or X conversion specifier applies to a size_t or the corresponding signed integer type argument or that a following n conversion specifier applies to a pointer to a signed integer type corresponding to a size_t argument. The z length modifier is not supported in Visual C++. Instead, Visual C++ uses the I length modifier. Microsoft has submitted a feature request to add support for the z length modifier to a future release of Microsoft Visual Studio. |
| t | Specifies that a following d, i, o, u, x, or X conversion specifier applies to a ptrdiff_t or the corresponding unsigned integer type argument or that a following n conversion specifier applies to a pointer to a ptrdiff_t argument. The t length modifier is not supported in Visual C++. Instead, Visual C++ uses the I length modifier. Microsoft plans to support the t length modifier in a future release of Microsoft Visual Studio. |
| L | Specifies that a following a, A, e, E, f, F, g, or G conversion specifier applies to a long double argument. |

*Source: [ISO/IEC 2011]*

# GCC

The GCC implementation of formatted output functions conforms to the C Standard but also implements POSIX extensions.

# Limits

Formatted output functions in GCC version 3.2.2 handle width and precision fields up to INT_MAX (2,147,483,647 on x86-32). Formatted output functions also keep and return a count of characters output as an int. This count continues to increment even if it exceeds INT_MAX, which results in a signed integer overflow and a signed negative number. However, if interpreted as an unsigned number, the count is accurate until an unsigned overflow occurs. The fact that the count value can be successfully incremented through all possible bit patterns plays an important role when we examine exploitation techniques later in this chapter.

# Visual C++

The Visual C++ implementation of formatted output functions is based on the C Standard and Microsoft-specific extensions.

# Introduction

Formatted output functions in at least some Visual C++ implementations share a common definition of format string specifications. Therefore, format strings are interpreted by a common function called _output(). The _output() function parses the format string and determines the appropriate action based on the character read from the format string and the current state.

# Limits

The _output() function stores the width as a signed integer. Widths of up to INT_MAX are supported. Because the _output() function makes no attempt to detect or deal with signed integer overflow, values exceeding INT_MAX can cause unexpected results.

The _output() function stores the precision as a signed integer but uses a conversion buffer of 512 characters, which restricts the maximum precision to 512 characters. Table 6.3 shows the resulting behavior for precision values and ranges.

# Table 6.3. Precision under Visual C++

| Precision | Result |
|---|---|
| p < 0 | Default precision |
| 0 | If the value to be converted is 0, the result is no characters output |
| 1 < p < 512 | p |
| 512 < p < INT_MAX (0x7FFFFFFF) | 512 |
| p >= INT_MAX+1 (0x80000000) | Default precision |

The character output counter is also represented as a signed integer. Unlike the GCC implementation, however, the main loop of _output() exits if this value becomes negative, which prevents values in the INT_MAX+1 to UINT_MAX range.