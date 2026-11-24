Argument: A floating-point expression x
Function return value: Hyperbolic tangent of x

# C.6 The Header File cstddef

This header file defines a few system-dependent constants and data types. From this header file, the only item we use in this book is the following symbolic constant:

NULL The null pointer constant 0

# C.7 The Header File cstdlib

+   abs(i)
+   Argument: An int expression i
+   Function return value: An int value that is the absolute value of i

+   atof(str)
+   Argument: A C string (null-terminated char array) str representing a floating-point number, possibly preceded by whitespace characters and a ‘+’ or ‘-’
+   Function return value: A double value that is the floating-point equivalent of the characters in str
+   Note: Conversion stops at the first character in str that is inappropriate for a floating-point number. If no appropriate characters were found, the return value is system dependent.

+   atoi(str)
+   Argument: A C string (null-terminated char array) str representing an integer number, possibly preceded by whitespace characters and a ‘+’ or ‘-’
+   Function return value: An int value that is the integer equivalent of the characters in str
+   Note: Conversion stops at the first character in str that is inappropriate for an integer number. If no appropriate characters were found, the return value is system dependent.

+   atol(str)
+   A C string (null-terminated char array) str representing a