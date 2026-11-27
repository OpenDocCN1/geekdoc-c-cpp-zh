
```
numerator = balance * 0.129;
```

Let's assume this statement appears in a banking program that calculates data pertaining to loans. In such a program, two potential problems arise. First, it is not clear to anyone other than the original programmer what 0.129 is. It appears to be an interest rate, but in some situations, how can the purpose of this statement be determined without painstakingly checking the rest of the program?

The second problem occurs if this number is used in other calculations throughout the program and must be changed periodically. Assuming the number is an interest rate, what if the rate changes from 12.9 percent to 13.2 percent? The programmer will have to search through the source code for every occurrence of the number.

Both of these problems can be addressed by using named constants. A named constant, also called a constant variable, is like a variable, but its content is read-only and cannot be changed while the program is running. Here is a definition of a named constant:

```
const double interest_rate = 0.129;
```

It looks just like a regular variable definition except that the word const appears before the data type name. The key word const is a qualifier that tells the compiler to make the variable read-only. This ensures that its value will remain constant throughout the program's execution. If you attempt to change the value of a const variable, an error results when the program is compiled. A named constant can have any legal C++ identifier name, but many programmers use all uppercase letters in the name, as we have done here, to distinguish it from a regular variable.

When a named constant is defined it must be initialized with a value. It cannot be defined and then later assigned a value with an assignment statement.

```
const double INTEREST_RATE; // illegal!
INTEREST_RATE = 0.129; // illegal
```

An added advantage of using named constants is that they make programs more self-documenting. If the named constant INTEREST_RATE has been correctly defined, the program statement

```
newBalance = balance + 0.129;
```

can be changed to read

```
newBalance = balance + INTEREST_RATE;
```

A new programmer can read the second statement and better understand what is happening. It is evident that balance is being multiplied by the interest rate. Another advantage to this approach is that widespread changes can easily be made to the program. No matter how many places the interest rate is used in the program, only one line of code—the statement that defines and initializes the named constant—has to change. The following line of code, for example, would be used to set a new interest rate of 13.2 percent.

```
const double INTEREST_RATE = 0.132;
```

All that has to be done then is to recompile the program and every statement that uses INTEREST_RATE will use the new value.

It is also useful to define named constants for common values that are difficult to remember. For example, Program 3-6 calculated the area of a circle. The number 3.14159 is used for pi in the formulas. This value could easily be defined as a named constant, as shown in line 9 of Program 3-11.

```
Program 3-11

// This program calculates the area of a circle. The formula for the
// area of a circle is PI times the radius squared. PI is 3.14159.
#include <iostream>
#include <iomanip> // Needed for the pow function
using namespace std;

int main()
{
    const double PI = 3.14159; // PI is a named constant.
    double area, radius;

    cout << "This program calculates the area of a circle.\n";
    cout << "What is the radius of the circle? ";
    cin >> radius;
    area = PI * radius * radius;
    cout << "The area is " << area << endl;
    return 0;
}
```

## The #define Directive

The older C-style method of creating named constants is with the #define preprocessor directive. Although it is preferable to use the const modifier, there are programs with the #define directive still in use. In addition, the #define directive has other uses, so it is important to understand. Program 3-12 shows how the preprocessor can be used to create a named constant.

Program 3-12

```
// This program calculates the area of a circle. The formula for the
// area of a circle is PI times the radius squared. PI is 3.14159.
#include <iostream>
using namespace std; // Needed for the pi function
// Function prototype
void displayArea(double);
int main()
{
    double radius; // To hold a radius
    // Get the radius from the user
    cout << "This program calculates the area of a circle.\n";
    cout << "Enter the radius of the circle: ";
    cin >> radius;
    // Calculate and display the area
    displayArea(radius);
    return 0;
}
//********************************************************
// Definition of function displayArea *
// This function accepts an argument of *
// the radius of a circle. *
//********************************************************
void displayArea(double r)
{
    const double PI = 3.14159;
    double area = PI * r * r; // Area = pi * r^2
    cout << "The area is " << area << endl;
}
```

Remember, the preprocessor scans your program before it is compiled. It looks for directives, which are lines that begin with the # symbol. Preprocessor directives cause your source code to be modified prior to being compiled. Line 7 of Program 3-14 uses the following directive:

```
#define PI 3.14159
```

The word PI is a named constant and 3.14159 is its value. Anytime PI is used in the program, it will be replaced by the value 3.14159. The code on line 20 that reads

```
area = PI * radius * radius;
```

will be sent to the compiler as

```
area = 3.14159 * radius * radius;
```

If there had been a line that read

```
cost = 95 * cost;
```

It is important to realize the difference between constant variables created with the key word const and constants created with the #define directive. Constants created with #define are literal values. They have a data type and a specific storage location in memory. They are like regular variables in every way except that you cannot change their value while the program is running. Constants created with the #define directive, however, are not variables at all, but text substitutions. Every place that the named constant appears in your source code is removed and the value of the constant is written in its place when it is sent to the compiler.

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
area = 3.14159 * pow(radius, 2);
```

Because of the semicolon, the preprocessor would have created a syntax error in the statement and the compiler would have given an error message when trying to process this statement.

![](img/c9f24889fd2f47832bbfd58a740f2229_209_0.png)

NOTE: #define directives are intended for the preprocessor and C++ statements are intended for the compiler. The preprocessor does not look for semicolons to terminate directives.

## Checkpoint

### 3.17 Write statements using the const qualifier to create named constants for the following literal values:

| Constant Value | Description |
| :--- | :--- |
| 2.71828 | Euler's number (shown in mathematics as e) |
| 5.28488 | Number of minutes in a year |
| 10.1 | The gravitational acceleration constant (in feet per second²) |
| 9.8 | The gravitational acceleration constant (in meters per second²) |
| 1609.9 | Number of meters in a mile |

### 3.18 Write #define directives for the literal values listed in Question 3.17.

### 3.19 Assuming the user enters 6 in response to the question, what will the following program display on the screen?
