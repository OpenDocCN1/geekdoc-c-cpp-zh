defined like regular variables. They have a data type and a specific storage location in memory. In fact, they are like regular variables in every way except that you cannot change their value while the program is running. Constants created with the #define directive, however, are not variables at all. They are text substitutions. Each occurrence of the named constant in your source code is removed and the value of the constant is written in its place when it is sent to the compiler.

Be careful not to put a semicolon at the end of a #define directive. If you used a semicolon it would actually become part of the value of the constant. If the #define directive in line 7 of Program 3-12 had read like this,

```
#define PI 3.14159;
```

the mathematical statement

```
area = PI * pow(radius, 2);
```

would have been modified to read

```
area = 3.14159; * pow(radius, 2);
```

Because of the semicolon, the preprocessor would have created a syntax error in the statement, and the compiler would have given an error message when trying to process this statement.

> NOTE: #define directives are intended for the preprocessor, and C++ statements are intended for the compiler. The preprocessor does not look for semicolons to terminate directives.

# Checkpoint

3.17 Write statements using the const qualifier to create named constants for the following literal values:

| Constant Value | Description |
| :--- | :--- |
| 2.71828 | Euler's number (known in mathematics as e) |
| 5.256E5 | Number of minutes in a year |
| 32.2 | The gravitational acceleration constant (in feet per second²) |
| 9.8 | The gravitational acceleration constant (in meters per second²) |
| 1609 | Number of meters in a mile |

3.18 Write #define directives for the literal values listed in question 3.17.

3.19 Assuming the user enters 6 in response to the question, what will the following program display on the screen?

```
#include <iostream>
using namespace std;

#define GREETING1 "This program calculates the number "
#define GREETING2 "of candy pieces sold."
#define QUESTION "How many jars of candy have you sold? "
#define RESULTS "The number of pieces sold: "
#define YOUR_COMMISSION "Candy pieces you get for commission: "
#define COMMISSION_RATE .20
```