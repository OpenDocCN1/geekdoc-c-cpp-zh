| Function Name and Parameters | Parameter(s) Type | Function Return Value |
| :--- | :--- | :--- |
| `sqrt(x)` | x is a floating-point expression, in which x ≥ 0.0 | Square root of x |
| `tan(x)` | x is a floating-point expression; x is measured in radians | Trigonometric tangent of the angle |
| `tanh(x)` | x is a floating-point expression | Hyperbolic tangent of x |

# Header File cstddef (stddef.h)

Among others, this header file contains the definition of the following symbolic constant:
NULL: The system-dependent null pointer (usually 0)

# Header File cstring (string.h)

The following table shows various string functions.

| Function Name and Parameters | Parameter(s) Type | Function Return Value |
| :--- | :--- | :--- |
| `strcat(destStr, srcStr)` | destStr and srcStr are null-terminated char arrays; destStr must be large enough to hold the result | The base address of destStr is returned; srcStr, including the null character, is concatenated to the end of destStr |
| `strcmp(str1, str2)` | str1 and str2 are null-terminated char arrays | The returned value is as follows:
• An int value < 0 if str1 < str2
• An int value 0 if str1 = str2
• An int value > 0 if str1 > str2 |