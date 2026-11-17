| Integer | 4 bytes | -2,147,483,648 through 2,147,483,647 |
| :--- | :--- | :--- |
| Long integer (long) | 8 bytes | -9,223,372,036,854,775,808 through 9,223,372,036,854,775,807 |
| Object | 4 bytes on a 32-bit platform. 8 bytes on a 64-bit platform | Any type can be stored in a variable of type object |
| SByte | 1 byte | -128 through 127 |
| Short integer (short) | 2 bytes | -32,768 through 32,767 |
| Single precision (single-precision floating-point) | 4 bytes | -3.4028235E+38 through -1.401298E-45 for negative values. 1.401298E-45 through 3.4028235E+38 for positive values |
| String (variable-length) | Depends on implementation platform | 0 to approximately 2 billion Unicode characters |
| UInteger | 4 bytes | 0 through 4,294,967,295 |
| ULong | 8 bytes | 0 through 18,446,744,073,709,551,615 |
| UShort | 2 bytes | 0 through 65,535 |

Table 2.2: Data types

# Creating/declaring variables

In order to create a variable or constant and provide the necessary space in memory for it, we need to declare it. We do it by supplying the data type first, then a decent name, and then optionally an initial value (known as initializing a variable or constant). Here is an example:

```
int Age;
```

The preceding code creates an integer variable named Age. Let us take the example further:

```
int Age = 40;
```

The preceding code creates the same variable, but it also gives it a starting value of 40. Age is a variable because its value can change. However, when we create a constant, its value cannot change during the course of the program. Here is an example:

```
const string FirstName = "Ockert"
```