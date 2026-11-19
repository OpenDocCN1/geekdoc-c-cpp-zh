

After a variable is declared, you can assign a value to it by using an assignment statement. In C++, the equal sign (=) is used as the assignment operator. The syntax for assignment statements is as follows:

```
variable = expression;
```

An expression represents a computation involving values, variables, and operators that, taking them together, evaluates to a value. For example, consider the following code:

```
int y = 1; // Assign 1 to variable y
double radius = 1.0; // Assign 1.0 to variable radius
int x = 5 * (3 / 2); // Assign the value of the expression to x
x = y + 1; // Assign the addition of y and 1 to x
area = radius * radius * 3.14159; // Compute area
```

You can use a variable in an expression. A variable can also be used in both sides of the = operator. For example,

```
x = x + 1;
```

In this assignment statement, the result of x + 1 is assigned to x. If x is 1 before the statement is executed, then it becomes 2 after the statement is executed.

To assign a value to a variable, you must place the variable name to the left of the assignment operator. Thus, the following statement is wrong:

```
1 = x; // Wrong
```

Note In mathematics, x = 2 ^ x + 1 denotes an equation. However, in C++, x = 2 ^ x + 1 is an assignment statement that evaluates the expression 2 ^ x + 1 and assigns the result to x.

In C++, an assignment statement is essentially an expression that evaluates to the value to be assigned to the variable on the left side of the assignment operator. For this reason, an assignment statement is also known as an assignment expression. For example, the following statement is correct:

```
cout << x = 1;
```

which is equivalent to

```
x = 1;
cout << x;
```

If a value is assigned to multiple variables, you can use this syntax:

```
i = j = k = 1;
```

which is equivalent to

```
k = 1;
j = k;
i = j;
```

### 2.6 Identify and fix the errors in the following code:

```
#include <iostream>
using namespace std;
int main()
{
    int i = j = k = 1;

    return 0;
}
```

## 2.7 Named Constants

*A named constant is an identifier that represents a permanent value.*

The value of a variable may change during the execution of a program, but a named constant, or simply constant, represents permanent data that never changes. In our ComputeArea program, \(\pi\) is a constant. If you use it frequently, you don't want to keep typing 3.14159; instead, you can declare a constant for \(\pi\). Here is the syntax for declaring a constant:

```
const datatype CONSTANTNAME = value;
```

A constant must be declared and initialized in the same statement. The word const is a C++ keyword for declaring a constant. For example, you may declare \(\pi\) as a constant and rewrite Listing 2.2 as shown in Listing 2.4.

### LISTING 2.4 ComputeAreaWithConstant.cpp

```
#include <iostream>
using namespace std;

int main()
{
    const double PI = 3.14159;

    // Step 1: Read in radius
    double radius;
    cout << "Enter a radius: ";
    cin >> radius;

    // Step 2: Compute area
    double area = radius * radius * PI;

    // Step 3: Display the area
    cout << "The area is ";
    cout << area << endl;

    return 0;
}
```

**Key Point** constant

**Caution** By convention, constants are named in uppercase: PI, not pi or Pi.

**Note** There are three benefits of using constants: (1) you don't have to repeatedly type the same value; (2) if you have to change the constant value (e.g., from 3.14 to 3.14159 for PI), you need change it only in a single location in the source code; (3) descriptive constant names make the program easy to read.

2.7 What are the benefits of using named constants? Declare an int constant SIZE with value 20.

2.8 Translate the following algorithm into C++ code: Step 1: Declare a double variable named miles with initial value 100. Step 2: Declare a double constant named KILOMETERS_PER_MILE with value 1.609. Step 3: Declare a double variable named kilometers, multiply miles and KILOMETERS_PER_MILE, and assign the result to kilometers. Step 4: Display kilometers to the console. What is kilometers after Step 4?

## 2.8 Numeric Data Types and Operations

C++ has nine numeric types for integers and floating-point numbers with operators +, -, *, /, and %.

### 2.8.1 Numeric Types

Every data type has a range of values. The compiler allocates memory space for each variable or constant according to its data type. C++ provides primitive data types for numeric values, characters, and Boolean values. This section introduces numeric data types and operations. Table 2.1 lists the numeric data types with their typical ranges and storage sizes.

| Name | Synonym | Range | Storage Size |
| :--- | :--- | :--- | :--- |
| short | short int | -2^15 to 2^15-1 (-32,768 to 32,767) | 16-bit signed |
| unsigned short | unsigned short int | 0 to 2^16-1 (65535) | 16-bit unsigned |
| int | signed | -2^31 to 2^31-1 (-2147483648 to 2147483647) | 32-bit |
| unsigned int | unsigned int | 0 to 2^32-1 (4294967295) | 32-bit unsigned |
| long | long int | -2^31 (-2147483648) to 2^31-1 (2147483647) | 32-bit signed |
| unsigned long | unsigned long int | 0 to 2^32-1 (4294967295) | 32-bit unsigned |
| float | | Negative range: -3.402823E+38 to -1.4E-45 Positive range: 1.4E-45 to 3.402823E+38 | 32-bit IEEE 754 |
| double | | Negative range: -1.7976931348623157E+308 to -4.9E-324 Positive range: 4.9E-324 to 1.7976931348623157E+308 | 64-bit IEEE 754 |
| long double | | Negative range: -1.18E+4932 to -3.37E-4932 Positive range: 3.37E-4932 to 1.18E+4932 Significant decimal digits: 19 | 80-bit |

C++ uses three types for integers: `short`, `int`, and `long`. Each integer type comes in two flavors: `signed` and `unsigned`. Half of the numbers represented by a signed `int` are negative and the other half are non-negative. All the numbers represented by an unsigned `int` are non-negative. Because you have the same storage size for both, the largest number you can store in an unsigned `int` is twice as big as the largest positive number you can store in a signed `int`. If you know the value stored in a variable is always nonnegative, declare it as `unsigned int`.

Note short int is synonymous with short. unsigned short int is synonymous with unsigned int. long int is synonymous with long. unsigned long int is synonymous with unsigned long. For example.

```
short int i = 2;
```

is the same as

```
short i = 2;
```

C++ uses three types for floating-point numbers: `float`, `double`, and `long double`. The `double` type is usually twice as big as `float`. So, the `double` is known as double precision, while `float` is single precision. The `long double` is even bigger than `double`. For most applications, using the `double` type is desirable.

For convenience, C++ defines constants `INT_MIN`, `INT_MAX`, `LONG_MIN`, `LONG_MAX`, `FLT_MIN`, `FLT_MAX`, `DBL_MIN`, `DBL_MAX` in the `<climits>` header file. These constants are useful in programming. Run the following code in Listing 2.5 and see what constant values are defined by your compiler.

### LISTING 2.5 LimitsDemo.cpp

```
#include <iostream>
#include <climits>
using namespace std;

int main()
{
    cout << "INT_MIN is " << INT_MIN << endl;
    cout << "INT_MAX is " << INT_MAX << endl;
    cout << "LONG_MIN is " << LONG_MIN << endl;
    cout << "LONG_MAX is " << LONG_MAX << endl;
    cout << "FLT_MIN is " << FLT_MIN << endl;
    cout << "FLT_MAX is " << FLT_MAX << endl;
    cout << "DBL_MIN is " << DBL_MIN << endl;
    cout << "DBL_MAX is " << DBL_MAX << endl;

    return 0;
}
```

```
INT_MIN is -2147483648
INT_MAX is 2147483647
LONG_MIN is -2147483648
LONG_MAX is 2147483647
FLT_MIN is 1.17549e-038
FLT_MAX is 3.40282e+038
DBL_MIN is 2.22507e-308
DBL_MAX is 1.79769e+308
```

![](img/ee1edca5e149dc7b6a059a942086b278_65_0.png)

Note these constants may not be defined in some old compilers.

The size of the data types may vary depending on the compiler and computer you are using. Typically, int and long have the same size. On some systems, long requires 8 bytes.

You can use the sizeof function to find the size of a type or a variable on your machine. Listing 2.6 gives an example that displays the size of int, long, and double, and variables age and area on your machine.

### LISTING 2.6 SizeDemo.cpp

```
1 #include <iostream>
2 using namespace std;
3 
4 int main()
5 {
6     cout << "The size of int: " << sizeof(int) << " bytes" << endl;
7     cout << "The size of long: " << sizeof(long) << " bytes" << endl;
8     cout << "The size of double: " << sizeof(double)
9         << " bytes" << endl;
10 
11     double area = 5.4;
12     cout << "The size of variable area: " << sizeof(area)
13         << " bytes" << endl;
14 
15     int age = 31;
16     cout << "The size of variable age: " << sizeof(age)
17         << " bytes" << endl;
18 
19     return 0;
20 }
```

![](img/ee1edca5e149dc7b6a059a942086b278_66_0.png)

Invoking sizeof(int), sizeof(long), and sizeof(double) (lines 6–8) return the number of bytes allocated for the int, long, and double types, respectively. Invoking sizeof(area) and sizeof(age) return the number of bytes allocated for the variables area and age, respectively.

### 2.8.2 Numeric Literals

A literal is a constant value that appears directly in a program. In the following statements, for example, 34 and 0.305 are literals:

```
int i = 34;
double feetToMeters = 0.305;
```

By default, an integer literal is a decimal integer number. To denote an octal integer literal, use a leading 0 (zero), and to denote a hexadecimal integer literal, use a leading 0x or 0X (zero x). For example, the following code displays the decimal value 65535 for hexadecimal number FFFF and decimal value 8 for octal number 10.

