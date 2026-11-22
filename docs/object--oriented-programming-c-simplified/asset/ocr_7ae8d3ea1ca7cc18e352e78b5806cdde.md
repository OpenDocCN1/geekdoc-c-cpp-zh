Rule 2 : From second character onwards any combination of digits, alphabets or underscore is allowed.

Rule 3 : Only digits, alphabets, underscore are allowed. No other symbol is allowed.

Rule 4 : Keywords cannot be used as identifiers.

Rule 5 : For ANSI (American National Standard Institute) C++ maximum length of identifier is 32, but many compiler support more than 32.

# Example of valid and invalid identifiers (on the basis of above given rules)

# Valid Identifiers :

+   order_no   name   _err   _123
+   xyz        radius a23    int_rate

# Invalid Identifiers :

+   order-no   12name   err   int
+   x$         s name   hari+45 123

# 3. Constants

Constants in C++ refer to fixed values that do not change during the execution of a program. There are various types of constants in C++. They are classified into the following categories as given below :

![](bbox=[0.217, 0.472, 0.781, 0.632])

Figure 2.2. C++ constants.

# (i) Integer Constants

They are of three types :

+   (a) Decimal Constants : They are sequence of digits from 0 to 9 without fractional part. It may be negative, positive or zero. Example : 12, 455, -546, 0 etc.

+   (b) Octal Constant : They have sequence of numbers from 0 to 7 and first digit must be 0 Example : 034, 0, 0564, 0123 etc.

+   (c) Hex Constant : They have sequence of digits from 0 to 9 and A to F (represents 10 to 15). They start with 0x or 0X. Example : 0x34, 0xab3, 0X3E etc.