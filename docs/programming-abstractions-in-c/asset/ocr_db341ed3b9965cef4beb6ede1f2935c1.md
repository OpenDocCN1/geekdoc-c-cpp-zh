# FIGURE A-25 The strlib.h interface (page 1 of 3)

```
/*
 * File: strlib.h
 *
 * This interface exports several useful string functions that are not
 * included in the C++ string library.
 * /
#ifndef _strlib_h
#define _strlib_h
#include <string>
/*
 * Function: integerToString
 * Usage: string s = integerToString(n);
 *
 * Converts an integer into the corresponding string of digits. For
 * example, calling integerToString(123) returns the string "123".
 * /
std::string integerToString(int n);
/*
 * Function: stringToInteger
 * Usage: int n = stringToInteger(str);
 *
 * Converts a string of digits into an integer. If the string is not a
 * legal integer or contains extraneous characters other than whitespace,
 * stringToInteger calls error with an appropriate message.
 * /
int stringToInteger(std::string str);
/*
 * Function: realToString
 * Usage: string s = realToString(d);
 *
 * Converts a floating-point number into the corresponding string form.
 * For example, calling realToString(23.45) returns the string "23.45".
 * /
std::string realToString(double d);
/*
 * Function: stringToReal
 * Usage: double d = stringToReal(str);
 *
 * Converts a string representing a real number into its corresponding
 * value. If the string is not a legal floating-point number or contains
 * extraneous characters other than whitespace, stringToReal calls error
 * with an appropriate message.
 * /
double stringToReal(std::string str);
```