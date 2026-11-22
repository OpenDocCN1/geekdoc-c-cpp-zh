
### Invalid real constants.

- 3 45 Blank spaces are not permitted.
- 3,34 Commas are not permitted.
- 123 Decimal point missing.

Exponential notation: The exponential form offers a convenient way for writing very large and small real constants. For example, 23000000.00, which can be written as 23 * 10^6, is written as 0.23E8 or 0.23e8 in exponential form.

0.000000123, which can be written as 0.123 * 10^-6, is written as 0.123E-6 or 0.123e-6 in exponential form. The letter E or e stands for exponential form.

A real constant expressed in exponential form has two parts: (a) Mantissa (b) Exponent. Mantissa is the part of the real constant to the left of E or e, and the exponent of a real constant is to the right of E or e. Mantissa and exponent of the above two numbers are:

| Mantissa | Exponent | Mantissa | Exponent |
| :--- | :--- | :--- | :--- |
| 0.23 | E8 | 0.123 | E-6 |

In the above examples, 0.23 and 0.123 are the mantissa parts of the first and second numbers respectively, and 8 and -6 are the exponent parts of the first and second number respectively.

The real constants in exponential form are characterized by the following characteristics:

- (a) The mantissa must have at least one digit.
- (b) The mantissa is followed by the letter E or e and the exponent.
- (c) The exponent must have at least one digit and must be an integer.
- (d) A sign for the exponent is optional.

### Valid real constants in exponential form.

- 1E3
- 12e-5
- 0.12E5

### Invalid real constants in exponential form.

- 12E No digit specified for exponent
- 12e3.4 Exponent should not be a fraction
- 12,3e4 Commas are not allowed
- 234 * e9 * not allowed

## 3.3.3 Character Constants

Character constants, as the name itself indicates, are those which consist of one or more characters of the alphabet of C++. Depending on the number of characters present, character constants are further classified into two types:

Single character constant: A single character constant consists of only one character and it is enclosed within a pair of single quotes. For example,

- 'a' is a single character constant.
- '9' is a single character constant.

String constant: A string constant consists of one or more characters and it is enclosed within a pair of double quotes. For example,

```
"abc" is a string constant.
"12bn" is a string constant.
```

Note that "123" and "1" are also string constants.

## 3.4 Variables

A variable is a named memory location, the value of which can change during the execution of the program containing it. The name of a variable should be a valid C++ identifier. In addition to the rules for forming identifiers, the general convention followed while naming variables is that the name selected for a variable reflect the purpose of the variable. However, this is not the compiler requirement but only to increase the readability of the variables.

In C++, variables can be declared anywhere in a program but before their usage. The syntax of declaring a variable is as follows:

```
data-type variable;
```

Note that the declaration ends with a semicolon.

### EXAMPLE

```
int a;
```

To declare more than one variable of same type, the variables are separated by commas as shown hereinafter:

```
data-type variable1, variable2, variable3, ..., variablen;
```

### EXAMPLE

```
int a, b, c;
```

## 3.5 Data Types

Data types refer to the classes of data that can be manipulated by C++ programs. The three fundamental data types supported by C++ are character, integer, real type.

**char:** All single characters used in programs belong to character type. The keyword char is used to denote character type. The size of a variable of char type is one byte. The range of values that can be stored in a variable of char is -128 to 127, that is, (-2^7 to 2^7-1). When a character is assigned to a variable of type char, what is stored in the variable is the ASCII value of the character.

```
char c;
```

variable c is declared to be a variable of type char.

c = 'a' ; assigns the character 'a' to the variable c.

**unsigned char:** The unsigned char is a variation of char type. The size of a variable of unsigned char type is also one byte. As the name itself indicates, the range of values that can be stored in a variable of type unsigned char is 0 to 255 ( 0 to 2^n-1 ).

**int:** All numeric data items with no fractional part belong to integer type. The keyword int is used to represent integer type. Normally, the size of a variable of type int is the word size of the computer system being used. We will consider 16-bit machine. In the case of 16-bit machines, it is 2 bytes. The range of values that can be stored in an int variable is -32768 to 32767 (i.e., -2^15 to 2^15-1).

A variable of int type provides three more modifiers: unsigned int, short int, long int. These variations are to have control over the range of values which can be stored.

**unsigned int:** The size of a variable of unsigned int is also 2 bytes (16-bit machine). It can store only positive range of values. The range of values that can be stored in a variable of unsigned int is 0 to 65535 ( 0 to 2^16 - 1 ).

```
unsigned int ui;
```

Variable ui is declared to be a variable of unsigned int type.

**short int:** The size of a variable of short int is also 2 bytes. It is similar to int type in the case of 16-bit machines.

```
short int s;
```

Variable s is declared to be a variable of short int type.

**long int:** The size of a variable of long int type is 4 bytes. The range of values that can be stored in a variable of this type is -2147483648 to 2147483647. Note that there is a substantial increase in the range of values.

```
long int l;
```

Variable l is declared to be a variable of long int type.

The combinations unsigned short int and unsigned long int are also permissible. In 16-bit machines, the unsigned short int is similar to unsigned int. But the range of values that can be stored in a variable of unsigned long int is 0 to 2^32 - 1.

In all of the modifiers of int type, the keyword int is optional and can be skipped while declaring variables of their type.

### EXAMPLE

```
unsigned int ui;
short s;
long l;
unsigned short us;
unsigned long ul;
```

are all valid declarations.

**float:** All numeric data items with fractional part belong to real type. The keyword float is used to declare variables of real type. A variable of float type requires 4 bytes and the range of values that can be stored in it is 3.4e-38 to 3.4e+38. It stores floating point numbers with 6 digits of precision. The floating point numbers stored in a float variables are called single-precision numbers.

```
float f;
```

Variable f is declared to be a variable of float type.

Modifiers of float type include long float (double) and long double. The modifiers facilitate storage of higher range of floating point numbers and they provide increased accuracy.

**double:** A variable of double type requires 8 bytes of memory space and the range of values that can be stored in it is 1.7e-308 to 1.7e+308. It stores floating point numbers with 14 digits of precision. The degree of accuracy provided by double type is more than that provided by float type.

```
double d;
```

Variable d is declared to be a variable of double type.

**long double:** A variable of long double type requires 10 bytes of memory space and the range of values that can be stored in it is 3.4e-4932 to 1.1e+4932. It stores floating point numbers with more than 14 digits of precision. The degree of accuracy provided by long double type is even more than that provided by double type.

```
long double f2;
```

Variable f2 is declared to be a variable of long double type.

The void data type is used in two situations: (a) To explicitly declare functions which do not return any value (b) To create generic pointers. The usage of the data type becomes clear when we learn the concept of functions and pointers, which are covered later.

## SUMMARY

- Character set of a language is also called its Alphabet.
- The class of characters, which are not printed but cause some action, are commonly referred to as the Control Characters or White Spaces.
- Keywords are those words of C++ which have predefined meaning assigned by the C++ language. They are also called reserved words.
- An identifier is one which is used to designate program elements like variables, constants, array names, function names, etc.
- A constant is one, the value of which does not change during the execution of the program enclosing it.
- Numeric constants, as the name itself reveals, are those which consist of numerals, an optional sign and an optional period.
- Integer constants are whole numbers.
- The real constants also known as floating point constants are written in two forms: (i) fractional form and (ii) exponential form.
- Character constants, as the name itself indicates, are those which consist of one or more characters of the alphabet of C++.
- A single character constant consists of only one character and it is enclosed within a pair of single quotes.
- A string constant consists of one or more characters and it is enclosed within a pair of double quotes.
- A variable is a named memory location, the value of which can change during the execution of the program containing it.
- Data types refer to the classes of data that can be manipulated by C++ programs. The three fundamental data types supported by C++ are character, integer, real type.
