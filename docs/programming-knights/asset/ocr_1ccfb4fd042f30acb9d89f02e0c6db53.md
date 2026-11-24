# 6.1 Variables

# Data Types

As mentioned in the introduction, the most complicated computer programs simply store data, make simple arithmetic and logical calculations with that data, and then change the value of the data stored. Unlike humans however, a computer must store data in a standard, unambiguous manner. Primitive data types native to the C language aid this standardization. In particular, in order to store data in a C computer program, you must store it in one of the primitive data types given by C. Of these data types, the most common ones you will use are:

int, char, float, double

A type specifies what kind of information will be stored.

For example, an int stores an integer in between -2^31 and 2^31 - 1. Typically, most applications don't compute integers outside of this range, so this type will suffice for our purposes. However, it must be noted that for computations with very large integers of more than 10 digits, an int can not store the data accurately:

A char stores a single character. A character includes any key on the keyboard, along with a few 'special' characters that are not necessarily printable. All characters are stored inside the computer as integers in between 0 and 255. The numeric value of a character is known as its ASCII value. We'll talk more about these later. Strings, which we will often use, technically are not primitive data types, but are rather several char variables strung together.

The types float and double store decimal numbers to varying precision. Specifically, each of these stores a number in scientific notation, storing a mantissa and exponent. Thus, floats and doubles can store very large or very small values, but only accurate to a few decimal places. In particular, floats store decimal numbers to about 6 digits of precision, while doubles store decimal numbers to about 13 digits of precision.

# How to use a variable in a program

In order to use a variable in a program, you must first declare the variable. You should only declare a variable once in a program, even though you can use it many times. Here is an example of a variable declaration:

```
int feet_in_mile;
```