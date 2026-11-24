# 50 Chapter 4 Data Types and Expressions

the digits, and values larger than 999 cannot be expressed using commas. (So the value 12,000 is not a valid integer constant and must be written as 12000.)

Two special formats in Objective-C enable integer constants to be expressed in a base other than decimal (base 10). If the first digit of the integer value is 0, the integer is considered to be expressed in octal notation—that is, in base 8. In this case, the remaining digits of the value must be valid base 8 digits and, therefore, must be 0–7. So to express the value 50 in base 8 in Objective-C, which is equivalent to the value 40 in decimal, the notation 050 is used. Similarly, the octal constant 0177 represents the decimal value 127 (1 x 64 + 7 x 8 + 7). An integer value can be displayed in octal notation using the format characters %o in the format string of an NSLog call. In such a case, the value is displayed in octal without a leading zero. The format character %#o does cause a leading zero to be displayed before an octal value.

If an integer constant is preceded by a 0 and a letter x (either lower case or upper case), the value is considered to be expressed in hexadecimal (base 16) notation. Immediately following the x are the digits of the hexadecimal value, which can be composed of the digits 0–9 and the letters a–f (or A–F). The letters represent the values 10–15, respectively. So to assign the hexadecimal value FFEFD0 to an integer variable called rgbColor, you can use this statement:

```
rgbColor = 0xFFEFD0;
```

The format characters %x allow a value to be displayed in hexadecimal format without the leading 0x and using lowercase letters a–f for hexadecimal digits. To display the value with the leading 0x, you use the format characters %#x, as in the following:

```
NSLog (@"color is %#x, rgbColor");
```

An uppercase X, as in %X or %#X, can be used to display the leading x and hexadecimal digits that follow using uppercase letters.

Every value, whether it's a character, an integer, or a floating-point number, has a range of values associated with it. This range has to do with the amount of storage allocated to store a particular type of data. In general, that amount is not defined in the language; it typically depends on the computer you're running on and is therefore called implementation or machine dependent. For example, an integer can take 32 bits on your computer, or perhaps it might be stored in 64.

You should never write programs that make assumptions about the size of your data types. However, you are guaranteed that a minimum amount of storage will be set aside for each basic data type. For example, it's guaranteed that an integer value will be stored in a minimum of 32 bits of storage. However, once again, it's not guaranteed. See Table B.2 in Appendix B, “Objective-C Language Summary,” for more information about data type sizes.