# BACKGROUND INFORMATION Practical implications of Limited Precision, continued

accounts summed and deposited into an account in his name. Because the bank had thousands of accounts, these tiny amounts added up to a large amount of money. And because the rest of the bank's programs did not use as much precision in their calculations, the scheme went undetected for many months. The moral of this discussion is twofold: (1) The results of floating-point calculations are often imprecise, and these errors can have serious consequences; and (2) if you are working with extremely large numbers or extremely small numbers, you need more information than this book provides and should consult a numerical analysis text.

# Appendix H Using C Strings

Starting with Chapter 2, we use the string class to store and manipulate character strings.

```
string name;
name = "James Smith"; len = name.length();
:
```

In some contexts, we think of a string as a single unit of data. In other contexts, we treat it as a group of individually accessible characters. In particular, we think of a string as a variable-length, linear collection of homogeneous components (of type char). The string class from the standard library is one approach to implementing a data type with these properties. However, before this class was developed, the C language, upon which C++ is built, had its own approach: the C string.

C string In C and C++, a null-terminated sequence of characters stored in an array.

We are using a C string whenever we write a string constant. In C and C++, a string constant is a sequence of characters enclosed by double quotes:

```
"H1"
```

A string constant is not a member of the string class, rather it is stored as a char array with enough components to hold each specified character plus one more—the null character. The null character, which is the first character in both the ASCII and EBCDIC character sets, is internally represented by the value 0. In C++, the escape sequence \0 stands for the null character. When the compiler encounters the string "H1" in a program, it stores the

1. Note: This appendix assumes that you have already read about arrays in Chapter 11.