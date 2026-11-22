# Valid octal integer constants

+   0345
+   -054
+   +023

# Invalid octal integer constants

+   03.45 Decimal point is not permissible.
+   03,34 Commas are not permitted.
+   x45 x is not a permissible symbol.
+   678 8 is not a permissible symbol.

# (iii) Hexadecimal integer constants.

An hexadecimal integer constant is characterized by the following properties:

+   (a) It is a sequence of one or more symbols [0..9, A..Z, a..z, the symbols of hexadecimal number system]
+   (b) It may have an optional + or - sign. In the absence of sign, the constant is assumed to be positive.
+   (c) It should start with the symbols 0X or 0x.
+   (d) It should not have a period as part of it.
+   (e) Commas and blank spaces are not permitted.

# Valid hexadecimal integer constants

+   0x345
+   -0x987
+   0x34A
+   0XA23

# Invalid hexadecimal integer constants

+   0X3.45 Decimal point is not permissible.
+   0X3,34 Commas are not permitted.

# 3.3.2 Real Constants

The real constants, also known as floating point constants, are written in two forms:

# Fractional notation: The real constants in fractional form are characterized by the following characteristics:

+   (a) They must have at least one digit and a decimal point.
+   (b) An optional sign (+ or -) can precede a real constant. In the absence of any sign, the real constant is assumed to be positive.
+   (c) Commas or blank spaces are not permitted as part of a real constant.

# Valid real constants.

+   345.67
+   -987.87