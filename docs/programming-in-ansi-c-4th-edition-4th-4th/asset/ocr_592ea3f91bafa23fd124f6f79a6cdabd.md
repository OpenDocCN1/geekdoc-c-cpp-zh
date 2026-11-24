![](bbox=[0.13, 0.05, 0.44, 0.23])

# ## Void Types

The void type has no values. This is usually used to specify the type of functions. The type of a function is said to be void when it does not return any value to the calling function. It can also play the role of a generic type, meaning that it can represent any of the other standard types.

# ## Character Types

A single character can be defined as a **character(char)** type data. Characters are usually stored in 8 bits (one byte) of internal storage. The qualifier **signed** or **unsigned** may be explicitly applied to char. While **unsigned** chars have values between 0 and 255, **signed** chars have values from –128 to 127.

# ## 2.8 DECLARATION OF VARIABLES

After designing suitable variable names, we must declare them to the compiler. Declaration does two things:

+   1. It tells the compiler what the variable name is.
+   2. It specifies what type of data the variable will hold.

The declaration of variables must be done before they are used in the program.

# ## Primary Type Declaration

A variable can be used to store a value of any data type. That is, the name has nothing to do with its type. The syntax for declaring a variable is as follows:

```
data-type v1, v2, .... vn ;
```

v1, v2, ....vn are the names of variables. Variables are separated by commas. A declaration statement must end with a semicolon. For example, valid declarations are:

+   int count;
+   int number, total;
+   double ratio;

int and double are the keywords to represent integer type and real type data values respectively. Table 2.9 shows various data types and their keyword equivalents.

# ### Table 2.9 Data Types and Their Keywords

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