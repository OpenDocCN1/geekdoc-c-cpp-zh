
## Program 2

```cpp
// This program asks the user to enter the length and width of
// a rectangle. It calculates the rectangle's area and displays
// the value on the screen.
#include <iostream>
using namespace std;

int main()
{
   int length, width, area;

   cout << "This program calculates the area of a ";
   cout << "rectangle.\n";
   cout << "Enter the length and width of the rectangle ";
   cout << "separated by a space.\n";
   cin >> length >> width;
   area = length * width;
   cout << "The area of the rectangle is " << area << endl;
   return 0;
}
```

## Program Output with Example Input Shown in Bold

> This program calculates the area of a rectangle.
> Enter the length and width of the rectangle separated by a space.
> **10 20 (Enter)**
> The area of the rectangle is 200

In the example output, the user entered 10 and 20, so 10 is stored in length and 20 is stored in width.

Notice the user separates the numbers by spaces as they are entered. This is how cin knows where each number begins and ends. It doesn't matter how many spaces are entered between the individual numbers. For example, the user could have entered

```
10      20
```

> NOTE: The [Enter] key is pressed after the last number is entered.

cin will also read multiple values of different data types. This is shown in Program 3.

## Program 3

```cpp
// This program demonstrates how cin can read multiple values
// of different data types.
#include <iostream>
using namespace std;

int main()
{
   int whole;
   double fractional;
   char letter;

   cout << "Enter an integer, a double, and a character: ";
   cin >> whole >> fractional >> letter;

   cout << "Whole: " << whole << endl;
   cout << "Fractional: " << fractional << endl;
   cout << "Letter: " << letter << endl;

   return 0;
}
```

## Program Output with Example Input Shown in Bold

> Enter an integer, a double, and a character: 4 5.7 b [Enter]
> Whole: 4
> Fractional: 5.7
> Letter: b

As you can see in the example output, the values are stored in their respective variables. But what if the user had responded in the following way?

> Enter an integer, a double, and a character: 5.7 4 b [Enter]

When the user types values at the keyboard, those values are first stored in an area of memory known as the keyboard buffer. So, when the user enters the values 5.7, 4, and b, they are stored in the keyboard buffer as shown in Figure 2.

## Figure 2

![](img/ea048bc65e8ee21d98a0fbb890f80641_93_0.png)

When the user presses the Enter key, cin reads the value 5 into the variable whole. It does not read the decimal point because whole is an integer variable. Next it reads .7 and stores that value in the double variable fractional. The space is skipped, and 4 is the next value read. It is stored as a character in the variable letter. Because this cin statement reads only three values, the b is left in the keyboard buffer. So, in this situation the program would have stored 5 in whole, 0.7 in fractional, and the character '4' in letter. It is important that the user enters values in the correct order.

## Checkpoint

- 1. What header file must be included in programs using cin?
- 2. TRUE or FALSE: cin requires the user to press the [Enter] key when finished entering data.

Assume value is an integer variable. If the user enters 3.14 in response to the following programming statement, what will be stored in value?

`cin >> value;`

A) 3.14
B) 3
C) 0
D) Nothing. An error message is displayed.

A program has the following variable definitions.

```cpp
long miles;
int feet;
float inches;
```

Write one cin statement that reads a value into each of these variables.

The following program will run, but the user will have difficulty understanding what to do. How would you improve the program?

```cpp
// This program multiplies two numbers and displays the result.
#include <iostream>
using namespace std;

int main()
{
    double first, second, product;

    cin >> first >> second;
    product = first * second;
    cout << product;
    return 0;
}
```

Complete the following program skeleton so it asks for the user's weight (in pounds) and displays the equivalent weight in kilograms.

```cpp
#include <iostream>
using namespace std;

int main()
{
    double pounds, kilograms;

    // Write code here that prompts the user
    // to enter his or her weight and reads
    // the input into the pounds variable.

    // The following line does the conversion.
    kilograms = pounds / 2.2;

    // Write code here that displays the user's weight
    // in kilograms.
    return 0;
}
```

## Mathematical Expressions

> CONCEPT: C++ allows you to construct complex mathematical expressions using multiple operators and grouping symbols.

The basic mathematical operators are used to build mathematical expressions. An expression is a programming statement that has a value. Usually, an expression consists of an operator and its operands. Look at the following statement:

```
sum = 21 + 3;
```

Since 21 + 3 has a value, it is an expression. Its value, 24, is stored in the variable sum. Expressions do not have to be in the form of mathematical operations. In the following statement, 3 is an expression.

```
number = 3;
```

Here are some programming statements where the variable result is being assigned the value of an expression:

```
result = x;
result = 4;
result = 15 / 3;
result = 22 * number;
result = sizeof(int);
result = a + b + c;
```

In each of these statements, a number, variable name, or mathematical expression appears on the right side of the = symbol. A value is obtained from each of these and stored in the variable result. These are all examples of a variable being assigned the value of an expression.

## Program 4

```cpp
// This program asks the user to enter the numerator
// and denominator of a fraction and it displays the
// decimal value.
#include <iostream>
using namespace std;
int main()
{
   double numerator, denominator;
   cout << "This program shows the decimal value of ";
   cout << "a fraction.\n";
   cout << "Enter the numerator: ";
   cin >> numerator;
   cout << "Enter the denominator: ";
   cin >> denominator;
   cout << "The decimal value is ";
   cout << (numerator / denominator) << endl;
   return 0;
}
```

## Program Output with Example Input Shown in Bold

> This program shows the decimal value of a fraction.
> Enter the numerator: **3 [Enter]**
> Enter the denominator: **16 [Enter]**
> The decimal value is 0.1875

The cout object will display the value of any legal expression in C++. In Program 4, the value of the expression numerator / denominator is displayed.

**NOTE:** The example input for Program 4 shows the user entering 3 and 16. Since these values are assigned to double variables, they are stored as the double values 3.0 and 16.0.

**NOTE:** When sending an expression that consists of an operator to cout, it is always a good idea to put parentheses around the expression. Some advanced operators will yield unexpected results otherwise.

## Operator Precedence

It is possible to build mathematical expressions with several operators. The following statement assigns the sum of 17, x, 21, and y to the variable answer.

```
answer = 17 + x * 21 + y;
```

Some expressions are not that straightforward, however. Consider the following statement:

```
outcome = 12 + 6 / 3;
```

What value will be stored in outcome? 6 is used as an operand for both the addition and division operators. outcome could be assigned either 6 or 14, depending on whether the addition operation or the division operation takes place first. The answer is 14 because the division operator has higher precedence than the addition operator.

Mathematical expressions are evaluated from left to right. When two operators share an operand, the operator with the highest precedence works first. Multiplication and division have higher precedence than addition and subtraction, so the statement above works like this:

- A) 6 is divided by 3, yielding a result of 2
- B) 12 is added to 2, yielding a result of 14
