
variables. Specifically, the modulus operator does not apply to floating-point and double-precision variables. The following example program illustrates the modulus operator.

```
#include <iostream>
using cout;
using endl;
int main ( ) {
    int a = 1, b = 2;
    cout << "The remainder left by dividing the integer " << a
         << " by the integer " << b << " is ";
    a %= b;
    cout << a << endl;
    return 0;
}
```

Note that the primary purpose of the first output statement is to display the original value of the variable a, which is lost after the %= operator is executed and the variable a is updated.

The result of executing the program above is shown in the line below

**The remainder left by dividing the integer 1 by the integer 2 is 1**

## 2.2 Symbolic Constants enum and const

Very often, it is desirable to provide a name for a constant in a C++ program for the purpose of readability. The C++ language provides two major features that allow us to provide a name for the constant, which is otherwise known as symbolizing the constant. The first is enum and the second is const.

### 2.2.1 enum

The name enum is an abbreviated form of the word “enumeration,” because enum is used to establish enumerations or lists of integer values. The basic enum syntax provides a list of names that the compiler translates into integer constants. Those names can then be used in the program in all those places where the constants would have been used. For example, the constants 0, 1, 2 and 3 are very frequently used in programs, so it may be helpful to provide them in an enum so that their usage will stand out in the program’s source code. For example

```
enum { ZERO, ONE, TWO, THREE };
```

In this example of enum, the values of 0, 1, 2 and 3 are paired by default with the names ZERO, ONE, TWO, and THREE. Subsequently, a conditional clause to do the test of the value of the variable defined as int a compared with the value 1 may be written as

```
( a == ONE )
```

In the following example, the names of the days of the week are provided the values of 1 through 7 by specifying that the first day, Sunday, is explicitly provided the value 1. The remaining values 2 through 7 fall into place implicitly.

```
enum { SUNDAY=1, MONDAY, TUESDAY, WEDNESDAY,
THURSDAY, FRIDAY, SATURDAY };
```

So if a variable is defined as int day-of-week, the value of 3 can be moved to this variable by the following statement:

```
day-of-week = TUESDAY;
```

Finally, enum can be used to provide a collection of definitions of symbolic names for various constants as needed.

### 2.2.2 const

The term const is a modifier that is used in the definition of a variable with an initialized value where the value of the variable is not allowed to change during the course of the entire program execution. The initialized value conforms to the type declaration of the variable. For example, the commonly used name PI may be desirable to use in a program to indicate the value of 3.14. This is accomplished by the following declaration.

```
const double PI = 3.14;
```

Subsequently, all calculations or conditional expressions which require that constant may use the name PI in its place. Also if a more accurate value of PI is required (i.e., 3.1416), only the definition of that variable needs to be changed to

```
const double PI = 3.1416;
```

and the program needs to be recompiled. The subsequent execution of the program will utilize the new value of PI at all locations where that variable name is found.

## 2.3 Increment and Decrement

In C++, the arithmetic of integer numbers has an unusual pair of operators—increment, i.e., ++, and decrement, i.e., --. The increment operator causes the program to add 1 to an integer variable, and the decrement operator causes 1 to be subtracted from the integer variable. At this level, the increment and decrement operators appear to be very simple. However, they share some complexity. The problem arises in the procedural code that the increment or decrement operator must be placed either before or after the variable that it is updating. When the operator is placed prior to the variable, it is called a pre-increment or pre-decrement, and when placed following, it is called a post-increment or post-decrement. The value that is ultimately placed in the variable is not affected by the placement of the operator. Pre-increment or post-increment makes a difference only in the context in which it is used. In other words, they have side effects which extend to other variables involved in expressions with them. Here are two examples of the side effects.

Two integer variables, i and j, are declared and initialized as shown below. In the first case, j is pre-incremented and the result added to i. In the second case, j is post-incremented, but before the post-increment is done, the initial value of j is added to i.

Here's the first case:

```
int i = 10, j = 2;
i += ++j;
```

When the execution of this assignment is complete, the variable j contains a value of 3 and the variable i contains 13. Variable j is incremented prior to adding its value to the value in i.

Here's the second case:

```
int i = 10, j = 2;
i += j++;
```

When the execution of this assignment is complete, the variable j contains a value of 3 and the variable i contains 12. The initial value in j is added to the value in i, then the value in j is incremented.

We will find that pre-increment and post-increment have similar side effects in many areas, such as evaluating conditional clauses and computing array indexes.

## 2.4 float and double

Two floating-point types have been defined for C++, which are float and double. The float type was originally defined to occupy one 32-bit computer word, with fairly modest ranges of significant digits and exponentiation. However, double was later defined to occupy two 32-bit computer words and has considerably more significant digits and exponentiation available. The result is that they are effectively redundant in their intent, and double is used almost exclusively where floating-point variables are required. Floating-point numbers are implemented to have fractional parts, which are expressed in decimal positions. Because many fractional parts convert to either repeating decimals or to very lengthy decimal representations, they are subject to rounding when translated to double-precision. This means that the double-precision representation is subject to suffer from slight inaccuracy, and for a given value the double-precision may not translate exactly back to the original. Thus, it is generally regarded as invalid to test a double-precision value for equality or not-equals. Also, it is generally regarded as bad practice to write accounting procedures using floating-point variables. Usually they are written using int, positioning the smallest subunit of the currency in the units position for calculations. Subsequently, the decimal point is interpolated into the output results.

With all of these warnings in place, it is important to be aware that floating-point variables are extremely heavily used in scientific and engineering work, as well as in some financial work such as computing interest or the calculating the “present value” of a monetary unit.

The following programmed example illustrates the use of double-precision variables when displaying various quotients. Be aware that the operator << is given a different implementation in the C++ language for displaying double outputs than it is for displaying int outputs. As the four outputs below suggest, the default field formats for double contain six significant digits, a preceding or intervening decimal point as required, a preceding insignificant zero if required and a trailing “e” indicator to indicate a power-of-10 multiplier if required. Also, as you can see in the second output, the default format will round upward if required, and the e+08 expression attached to the fourth output means to multiply the value of 3.33333 by 100,000,000 to obtain the actual value in standard notation. You will note that the nominal field width of the outputs is a maximum of twelve positions, with a precision of up to six digits.

```
#include <iostream>
using namespace std;
int main ()
{
    double a = -1, b = 3, c = 2, d = 1000000, e = 1000000000;
    cout << a / b << endl;
    cout << c / b << endl;
    cout << d / b << endl;
}
```
