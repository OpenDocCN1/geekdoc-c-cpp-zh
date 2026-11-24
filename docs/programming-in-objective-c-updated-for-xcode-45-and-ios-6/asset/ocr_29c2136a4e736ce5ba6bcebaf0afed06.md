# ## Type float

You can use a variable declared to be of type float to store values containing decimal places. A floating-point constant is distinguished by the presence of a decimal point. You can omit digits before the decimal point or digits after the decimal point, but obviously, you can’t omit both. The values 3., 125.8, and .0001 are all valid examples of floating-point constants. To display a floating-point value, the NSLog conversion characters %f are used.

Floating-point constants can also be expressed in so-called scientific notation. The value 1.7e4 is a floating-point value expressed in this notation that represents the value 1.7 x 10^4. The value before the letter e is known as the mantissa, whereas the value that follows is called the exponent. This exponent, which can be preceded by an optional plus or minus sign, represents the power of 10 by which the mantissa is to be multiplied. So in the constant 2.25e-3, the 2.25 is the value of the mantissa and -3 is the value of the exponent. This constant represents the value 2.25 x 10^-3, or 0.00225. Incidentally, the letter e, which separates the mantissa from the exponent, can be written in either lower case or upper case.

To display a value in scientific notation, the format characters %e should be specified in the NSLog format string. The format characters %g can be used to let NSLog decide whether to display the floating-point value in normal floating-point notation or in scientific notation. This decision is based on the value of the exponent: if it’s less than -4 or greater than 5, %e (scientific notation) format is used; otherwise, %f format is used.

A hexadecimal floating constant consists of a leading 0x or 0X, followed by one or more decimal or hexadecimal digits, followed by a p or P, followed by an optionally signed binary exponent. For example, 0x0.3p10 represents the value 3/16 x 2^10 = 0.5.

# ## Type double

The type double is similar to the type float, but it is used whenever the range provided by a float variable is not sufficient. Variables declared to be of type double can store roughly twice as many significant digits as can a variable of type float. Most computers represent double values using 64 bits.

Unless told otherwise, the Objective-C compiler considers all floating-point constants to be double values. To explicitly express a float constant, append either f or F to the end of the number, like so: 12.5f

To display a double value, you can use the format characters %f, %e, or %g, which are the same format characters used to display a float value.

# ## Type char

You can use a char variable to store a single character. A character constant is formed by enclosing the character within a pair of single quotation marks. So 'a', ';', and '0' are all valid examples of character constants. The first constant represents the letter a, the sec-