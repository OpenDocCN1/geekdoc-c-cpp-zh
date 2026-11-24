When an adjective (qualifier) short, long, or unsigned is used without a basic data type specifier, C compilers treat the data type as an int. If we want to declare a character variable as unsigned, then we must do so using both the terms like unsigned char.

# Default values of Constants

Integer constants, by default, represent int data type. We can override this default by specifying unsigned or long after the number (by appending U or L) as shown below:

| Literal | Type | Value |
| :--- | :--- | :--- |
| +111 | int | 111 |
| -222 | int | -222 |
| 45678U | unsigned int | 45,678 |
| -987678L | long int | -987,678 |
| 987654UL | unsigned long int | 9,876,544 |

Similarly, floating point constants, by default represent double data. If we want the resulting data type to be float or long double, we must append the letter f or F to the number for float and letter l or L for long double as shown below:

| Literal | Type | Value |
| :--- | :--- | :--- |
| 0. | double | 0.0 |
| 0. | double | 0.0 |
| 12.0 | double | 12.0 |
| 1.234 | double | 1.234 |
| -1.2f | float | -1.2 |
| 1.23456789L | long double | 1.23456789 |

# User-Defined Type Declaration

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
marks name[50], name2[50];
```

batch1 and batch2 are inlared as int variable and name1[50] and name2[50] are declared as 50 element floating point array variables. The main advantage of typedef is that we can create meaningful data type names for increasing the readability of the program.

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

# 2.9 DECLARATION OF STORAGE CLASS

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