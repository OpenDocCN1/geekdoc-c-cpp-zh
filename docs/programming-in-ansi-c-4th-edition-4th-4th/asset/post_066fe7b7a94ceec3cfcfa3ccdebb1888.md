
![](img/acff8e5ea467309778ced9af87769659_21_0.png)

| Data type | Range of values |
|---|---|
| char | -128 to 127 |
| int | -32,768 to 32,767 |
| float | 3.4E-38 to 3.4E+38 |
| double | 1.7E-308 to 1.7E+308 |

## Integer Types

Integers are whole numbers with a range of values supported by a particular machine. Generally, integers occupy one word of storage, and since the word sizes of machines vary (typically, 16 or 32 bits) the size of an integer that can be stored depends on the computer. If we use a 16 bit word length, the size of the integer value is limited to the range -32768 to +32767 (that is, -2^15 to +2^15-1). A signed integer uses one bit for sign and 15 bits for the magnitude of the number. Similarly, a 32 bit word length can store an integer ranging from 2,147,483,648 to 2,147,483,647.

In order to provide some control over the range of numbers and storage space, C has three classes of integer storage, namely short int, int, and long int, in both signed and unsigned forms. ANSI C defines five different "ranks" for integer types so that they can be organized from the smallest to the largest, as shown in Fig. 2.5. For example, short int represents fairly small integer values and requires half the amount of storage as a regular int number uses. Unlike signed integers, unsigned integers use all the bits for the magnitude of the number and are always positive. Therefore, for a 16 bit machine, the range of unsigned integer numbers will be from 0 to 65,535.

![](img/acff8e5ea467309778ced9af87769659_21_1.png)

Fig. 2.5 Integer types.

We declare long and unsigned integers to increase the range of values. The use of qualifier signed on integers is optional because the default declaration assumes a signed number. Table 2.8 shows all the allowed combinations of basic types and qualifiers and their size and range on a 16-bit machine.

> NOTE: C99 allows long long integer types. See the Appendix "C99 Features".

| Type | Size (bits) | Range |
|---|---|---|
| char or signed char | 8 | -128 to 127 |
| unsigned char | 8 | 0 to 255 |
| int or signed int | 16 | -32,768 to 32,767 |
| unsigned int | 16 | 0 to 65535 |
| signed short int | 8 | -128 to 127 |
| unsigned short int | 8 | 0 to 255 |
| long int | 32 | -2,147,483,648 to 2,147,483,647 |
| unsigned long int | 32 | 0 to 4,294,967,295 |
| float | 32 | 3.4E-38 to 3.4E+38 |
| double | 64 | 1.7E-308 to 1.7E+308 |
| long double | 80 | 3.4E-4932 to 1.1E+4932 |

## Floating Point Types

Floating point (or real) numbers are stored in 32 bits (on all 16 bit and 32 bit machines), with 6 digits of precision. Floating point numbers are defined in C by the keyword float. When the accuracy provided by a float number is not sufficient, the type double can be used to define the number. A double data type number uses 64 bits giving a precision of 14 digits. These are known as double precision numbers. Remember that double type represents the same data type that float represents, but with a greater precision. To extend the precision further, we may use long double which uses 80 bits. The relationship among floating types is illustrated in Fig. 2.6.

![](img/acff8e5ea467309778ced9af87769659_22_0.png)

## Void Types

The void type has no values. This is usually used to specify the type of functions. The type of a function is said to be void when it does not return any value to the calling function. It can also play the role of a generic type, meaning that it can represent any of the other standard types.

## Character Types

A single character can be defined as a **character(char)** type data. Characters are usually stored in 8 bits (one byte) of internal storage. The qualifier **signed** or **unsigned** may be explicitly applied to char. While **unsigned** chars have values between 0 and 255, **signed** chars have values from -128 to 127.

## 2.8 DECLARATION OF VARIABLES

After designing suitable variable names, we must declare them to the compiler. Declaration does two things:

- 1. It tells the compiler what the variable name is.
- 2. It specifies what type of data the variable will hold.

The declaration of variables must be done before they are used in the program.

### Primary Type Declaration

A variable can be used to store a value of any data type. That is, the name has nothing to do with its type. The syntax for declaring a variable is as follows:

```
data-type v1, v2, .... vn ;
```

v1, v2, ....vn are the names of variables. Variables are separated by commas. A declaration statement must end with a semicolon. For example, valid declarations are:

- int count;
- int number, total;
- double ratio;

int and double are the keywords to represent integer type and real type data values respectively. Table 2.9 shows various data types and their keyword equivalents.

### Table 2.9 Data Types and Their Keywords

| Data type | Keyword equivalent |
|---|---|
| Character | char |
| Unsigned character | unsigned char |
| Signed character | signed char |
| Signed integer | signed int (or int) |
| Signed short integer | signed short int (or short int or short) |
| Signed long integer | signed long int (or long int or long) |
| Unsigned integer | unsigned int (or unsigned) |
| Unsigned short integer | unsigned short int (or unsigned short) |
| Unsigned long integer | unsigned long int (or unsigned long) |
| Floating point | float |
| Double-precision | double |
| Extended double-precision | long double |

The program segment given in Fig. 2.7 illustrates declaration of variables. **main()** is the beginning of the program. The opening brace { signals the execution of the program. Declaration of variables is usually done immediately after the opening brace of the program. The variables can also be declared outside (either before or after) the **main** function. The importance of place of declaration will be dealt in detail later while discussing functions.

> **Note:** C99 permits declaration of variables at any point within a function or block, prior to their use.

```
main() /*.*.*.*.Program Name.*.*.*.*/
{
/*.*.*.Declaration.*.*.*.*/
float x, y;
int code;
short int count;
long int amount;
double deviation;
unsigned n;
char c;
/*.*.*.Computation.*.*.*.*/
...
...
...
} /*.*.*.Program ends.*.*.*.*/
```

Fig. 2.7 Declaration of variables

When an adjective (qualifier) short, long, or unsigned is used without a basic data type specifier, C compilers treat the data type as an int. If we want to declare a character variable as unsigned, then we must do so using both the terms like unsigned char.

### Default values of Constants

Integer constants, by default, represent int data type. We can override this default by specifying unsigned or long after the number (by appending U or L) as shown below:

| Literal | Type | Value |
|---|---|---|
| +111 | int | 111 |
| -222 | int | -222 |
| 45678U | unsigned int | 45,678 |
| -987678L | long int | -987,678 |
| 987654UL | unsigned long int | 9,876,544 |

Similarly, floating point constants, by default represent double data. If we want the resulting data type to be float or long double, we must append the letter f or F to the number for float and letter l or L for long double as shown below:

| Literal | Type | Value |
|---|---|---|
| 0. | double | 0.0 |
| 0. | double | 0.0 |
| 12.0 | double | 12.0 |
| 1.234 | double | 1.234 |
| -1.2f | float | -1.2 |
| 1.23456789L | long double | 1.23456789 |

### User-Defined Type Declaration

C supports a feature known as "type definition" that allows users to define an identifier that would represent an existing data type. The user-defined data type identifier can later be used to declare variables. It takes the general form.

```
typedef type identifier;
```

Where type refers to an existing data type and 'identifier' refers to the "new" name given to the data type. The existing data type may belong to any class of type, including the user-defined ones. Remember that the new type is "new" only in name, but not the data type. typedef cannot create a new type. Some examples of type definition are:

```
typedef int units;
typedef float marks;
```

Here, units symbolizes int and marks symbolizes float. They can be later used to declare variables as follows:

```
units batch1, batch2;
marks name1[50], name2[50];
```

batch1 and batch2 are declared as int variable and name1[50] and name2[50] are declared as 50 element floating point array variables. The main advantage of typedef is that we can create meaningful data type names for increasing the readability of the program.

Another user-defined data type is enumerated data type provided by ANSI standard. It is defined as follows:

```
enum identifier {value1, value2,... valuen};
```

The "identifier" is a user-defined enumerated data type which can be used to declare variables that can have one of the values enclosed within the braces (known as enumeration constants). After this definition, we can declare variables to be of this 'new' type as below:

```
enum identifier v1, v2, ... vn;
```

The enumerated variables of the form v1, v2, ... vn can only have one of the values value1, value2, ... valuen. The assignments of the following types are valid:

```
v1 = value3;
v5 = value1;
```

An example:

```
enum day {Monday, Tuesday, ... Sunday};
enum day week_st, week_end;
week_st = Monday;
week_end = Friday;
if(week_st == Tuesday)
week_end = Saturday;
```

The compiler automatically assigns integer digits beginning with 0 to all the enumeration constants. That is, the enumeration constant value1 is assigned 0, value2 is assigned 1, and so on. However, the automatic assignment of integers can be overridden by assigning values explicitly to the enumeration constants. For example:

```
enum day {Monday = 1, Tuesday, ... Sunday};
```

Here, the constant Monday is assigned the value of 1. The remaining constants are assigned values that increase successively by 1.

The definition and declaration of enumerated variables can be combined in one statement. Example:

```
enum day {Monday, ... Sunday} week_st, week_end;
```

## 2.9 DECLARATION OF STORAGE CLASS

Variables in C can have not only data type but also storage class that provides information about their location and visibility. The storage class decides the portion of the program within which the variables are recognized. Consider the following example:

```
/* Example of storage classes */
int m;
main()
{
int i;
float balance;
...
```
