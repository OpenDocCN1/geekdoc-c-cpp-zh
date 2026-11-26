
with main. Indeed, in order to avoid any ambiguity the name main is reserved to this initial function.

To conclude this section we recall that in the C language (as in C++ [Deitel and Deitel (2011)], in Perl [Wall et al. (2000)] and almost all other modern languages) upper and lowercase letters are not equivalent (case sensitive language); it is thus mandatory to have a main function, while a function MAIN or Main is acceptable, but not sufficient to compile a complete program.

The statements in C do not require any specific formatting: C is a free format language. The only rules which must be followed are:

- non-reserved words other than keywords follow composition rules which are discussed in detail in Section 3.2;
- each single statement must end with the character ; (as in a = 2);
- several instructions can be grouped by a couple of curly brackets {} and thus constitute a composite statement or block; in this case no character ; is required after the curly bracket } as is clear from the example {a = 2; b = 3; c = a + b;}

In conclusion, a C program is composed of at least a main function and possibly some other functions; each function is made of statements which follow the syntactical rules of the language. In the next section we discuss the nature of these statements.

## 3.2 Statements, variables, types

The statements in the C language are sequences of symbols the compiler translates into executable code. A statement may contain variables, constants, operators, keywords and functions. Keywords are reserved, they are recognized by the compiler and cannot be used under a different meaning. For instance, the word while is a reserved word in C: it corresponds to an iterative instruction and thus cannot be used to denote a variable as in the statement

```
while = 2;
```

A syntactically correct combination of operators, variables and constants defines an expression.

Variables and constants are fundamental elements of programming: they represent the components of a problem in the logic context of a program. Physical, numerical or abstract quantities, counting indices, etc. are all represented by variables or constants. A variable is defined as a symbolic name associated to a quantity or a memory location; the reserved memory location is determined by the type of the variable. For instance, an integer variable is generally associated to 32 bits; a variable of the character type is associated to a byte (8 bits). By definition the variable may take on other values throughout the execution of a program. Instead, a constant is a quantity associated to a symbol and a memory location whose size is always determined by the type of constant, and its value remains fixed throughout the entire duration of the program. Any attempt to change the value of a constant provokes a fatal error when compiling the program. Some examples of constants are, for instance, 2 (the integer 2), 2.0 (the decimal 2.0), 2. (the same decimal 2.0 where we omitted the 0 after the period).

When programming in the C language (as is the case in C++) you always need to declare all variables and functions in order to make sure the program compiles. A variable always needs to be declared before it can be used. The declarations inform the compiler of the existence of variables and functions, the space they take in memory and the type of representation of their value. A language which follows this rule is called typed. Often C is defined as a strongly typed language. However, as it is possible to change the type which was originally assigned to a variable, it is more appropriate to consider it a weakly typed language.

The fundamental types of variables are int, float, double, char, which respectively refer to integer variables (int), variables representing rational numbers, also called floating-point numbers (float and double), and characters (char). There exist specifiers of the fundamental types who change the precision by assigning a smaller or larger number of bits to the memory of the variable. The specifiers are signed, unsigned, short, long. Only some combinations make sense, such as unsigned int or long double. Note that the number of bits associated to a certain type of variable has lost its original meaning in today versions of the C language on a 32 bit architecture. For instance, today the declarations int, long int, signed long int all correspond to integers of 32 bits with a sign; float and double to rational numbers of 32 and 64 bits with sign, respectively. The declaration of an integer word of 64 bits, i.e., with extended precision, requires a long long int type; the long double type represents a floating-point variable of 96 bits. Note that the long long int type is not defined in ANSI C [ANSI (1995)]. The number of bits assigned to these types can be different on 64 bit architectures or may depend on the compiler. This text is based on an architecture and compiler as defined in the Technical Note.

In table 3.1 we list some of the allowed combinations, the corresponding meaning and the number of bits allocated in memory on a typical 32 bit architecture.

Table 3.1 Types of variables.

| Type | Variable | Number of bits |
| :--- | :--- | :--- |
| char | character | 8 |
| short | integer | 16 |
| int | integer | 32 |
| long | integer | 32 |
| float | rational | 32 |
| long long int | integer | 64 |
| double | rational | 64 |
| long double | rational | 96 |

For all int types listed in Table 3.1, the unsigned prefix does not change the number of bits; it represents only positive numbers by assigning the highest bit a power of 2 instead of a sign (see Section 1.3.1). The interval in which integer and rational numbers are represented for a specific given system can be deduced from two system files limits.h and float.h, called header files (Section 3.5). How the floating-point variables float and double are represented in memory is discussed in Chapter 1. The floating-point constants use the sign (dot) as a separator between the integer and the decimal part as in

```
pi = 3.1415;
```

A rational numerical constant whose decimal part is zero still needs to be written with a decimal point, otherwise it is interpreted as an integer (Section 3.3.1 describes a consequence of this type of error);

```
b = 2.;
```

indicates that the variable b has value 2.0. The variables of the character type are defined by delimiting the character by a pair of quotes ' . . ' as in

```
char a;
a = 'Z';
```

where the variable a assumes the value of the character Z, i.e., 90 in ASCII code (Appendix B). In C the character strings are represented in a different way than in other languages; we discuss them in detail in Chapter 5. Finally, it must be noted that in the ANSI version of C [ANSI (1995)] the variable declarations inside a function or a block must be declared at the beginning of the function or the block in which they are used. In so-called C99 [ISO (1999)], as in C++, it is possible to declare a variable at any point within a function or block, as long as it precedes its actual use.

As in all programming languages, C follows a convention on how to name variables. In particular, the name of a variable may start with any letter, uppercase or lowercase, or with the underscore sign _ and can contain uppercase or lowercase letters, numbers and the underscore sign _. Instead, the following characters are not allowed

. , ; : + - = / \ * < > ! ? ~ @ # $ % ^ & ` | " [ ] { }

all types of brackets, the "blank" and all special characters. Finally, the name of a variable cannot start with a number. Examples of both valid and non-valid names in C are given in Table 3.2.

### Table 3.2 Valid and non-valid variable names.

| Valid name | Non-valid name |
| :--- | :--- |
| car_of_Bob | Bob's car |
| _1F | IF |
| x2y2zy | x2y2zy |
| x4756 | .4756 |
| __a | +a |

At the end of this section we want to address the reader's attention to the conversion rules between variables and constants of different types. The C language adopts a general criterion aimed at avoiding any loss of information in expressions involving different types. More specifically, a variable of the double type potentially contains more information than a variable of the float type, which in turn contains potentially more information than one of the int type. The reason is obvious: in a double variable for instance there are more decimal digits available, and therefore it has a higher precision. From this it is clear that an operation, for instance, between an integer and a double constant results in a double. The same holds for operations between constants and variables or between variables of different types. In general, an operation between different types produces a result of the type which is richer in information; for this reason the conversion

1 It is not always true that a variable of the float type contains more information than one of the int type. Indeed, as only 23 bits are available for the significant digits of a float, an integer larger than 2^24 represented in float could cause the loss of precision.
