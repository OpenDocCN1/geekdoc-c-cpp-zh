
continues to wrap around to 32,767. No warning or error message is given, so be careful when working with numbers close to the maximum or minimum range of an integer. If an overflow or underflow occurs, the program will use the incorrect number and therefore produce incorrect results.

When floating-point variables overflow or underflow, the results depend upon how the compiler is configured. Your system may produce programs that do any of the following:

- Produces an incorrect result and continues running.
- Prints an error message and immediately stops when either floating point overflow or underflow occurs.
- Prints an error message and immediately stops when floating point overflow occurs, but stores a 0 in the variable when it underflows.
- Gives you a choice of behaviors when overflow or underflow occurs.

You can find out how your system reacts by compiling and running Program 8.

### Program 8

```cpp
// This program can be used to see how your system handles
// floating point overflow and underflow.
#include <iostream>
using namespace std;

int main()
{
   float test;

   test = 2.0e38 * 1000;   // Should overflow test.
   cout << test << endl;
   test = 2.0e-38 / 2.0e38; // Should underflow test.
   cout << test << endl;
   return 0;
}
```

## Type Casting

CONCEPT: Type casting allows you to perform manual data type conversion.

A type cast expression lets you manually promote or demote a value. The general format of a type cast expression is

```cpp
static_cast<DataType>(Value)
```

where Value is a variable or literal value that you wish to convert and DataType is the data type you wish to convert Value to. Here is an example of code that uses a type cast expression:

```cpp
double number = 3.7;
int val;
val = static_cast<int>(number);
```

This code defines two variables: number, a double, and val, an int. The type cast expression in the third statement returns a copy of the value in number, converted to an int. When a double is converted to an int, the fractional part is truncated so this statement stores 3 in val. The original value in number is not changed, however.

Type cast expressions are useful in situations where C++ will not perform the desired conversion automatically. Program 9 shows an example where a type cast expression is used to prevent integer division from taking place. The statement that uses the type cast expression is

```cpp
perMonth = static_cast<double>(books) / months;
```

### Program 9

```cpp
// This program uses a type cast to avoid integer division.
#include <iostream>
using namespace std;

int main()
{
   int books;       // Number of books to read
   int months;      // Number of months spent reading
   double perMonth; // Average number of books per month

   cout << "How many books do you plan to read? ";
   cin >> books;
   cout << "How many months will it take you to read them? ";
   cin >> months;
   perMonth = static_cast<double>(books) / months;
   cout << "That is " << perMonth << " books per month.\n";
   return 0;
}
```

### Program Output with Example Input Shown In Bold

How many books do you plan to read? **30** [Enter]
How many months will it take you to read them? **7** [Enter]
That is 4.28571 books per month.

The variable books is an integer, but its value is converted to a double before the division takes place. Without the type cast expression in line 15, integer division would have been performed resulting in an incorrect answer.

> **WARNING!** In Program 9, the following statement would still have resulted in integer division:
>
> perMonth = static_cast<double>(books / months);
>
> The result of the expression books / months is 4. When 4 is converted to a double, it is 4.0. To prevent the integer division from taking place, one of the operands should be converted to a double prior to the division operation. This forces C++ to automatically convert the value of the other operand to a double.

Program 10 further demonstrates the type cast expression.

### Program 10

```cpp
// This program uses a type cast expression to print a character
// from a number.
#include <iostream>
using namespace std;

int main()
{
   int number = 65;

   // Display the value of the number variable.
   cout << number << endl;

   // Display the value of number converted to
   // the char data type.
   cout << static_cast<char>(number) << endl;
   return 0;
}
```

### Program Output

65
A

Let's take a closer look at this program. In line 8 the int variable number is initialized with the value 65. In line 11, number is sent to cout, causing 65 to be displayed. In line 15, a type cast expression is used to convert the value in number to the char data type. Characters are stored in memory as integer ASCII codes. The number 65 is the ASCII code for the letter 'A', so this statement causes the letter 'A' to be displayed.

> **NOTE:** C++ provides several different type cast expressions. static_cast is the most commonly used type cast expression.

## Checkpoint

11 Assume the following variable definitions:
int a = 5, b = 12;
double x = 3.4, z = 9.1;

What are the values of the following expressions?
- A) b / a
- B) x * a
- C) static_cast<double>(b / a)
- D) static_cast<double>(b) / a
- E) b / static_cast<double>(a)
- F) static_cast<double>(b) / static_cast<double>(a)
- G) b / static_cast<int>(x)
- H) static_cast<int>(x) * static_cast<int>(z)
- I) static_cast<int>(x * z)
- J) static_cast<double>(static_cast<int>(x) * static_cast<int>(z))

### 3.12

Complete the following program skeleton so it asks the user to enter a character. Store the character in the variable letter. Use a type cast expression with the variable in a cout statement to display the character's ASCII code on the screen.

```cpp
#include <iostream>
using namespace std;
int main()
{
    char letter;
    // Finish this program
    // as specified above.
    return 0;
}
```

### 3.13

What will the following program display?

```cpp
#include <iostream>
using namespace std;
int main()
{
    int integer1, integer2;
    double result;
    integer1 = 19;
    integer2 = 2;
    result = integer1 / integer2;
    cout << result << endl;
    result = static_cast<double>(integer1) / integer2;
    cout << result << endl;
    result = static_cast<double>(integer1 / integer2);
    cout << result << endl;
    return 0;
}
```

## Multiple Assignment and Combined Assignment

**CONCEPT:** Multiple assignment means to assign the same value to several variables with one statement.

C++ allows you to assign a value to multiple variables at once. If a program has several variables, such as a, b, c, and d, and each variable needs to be assigned a value, such as 12, the following statement may be constructed:

```cpp
a = b = c = d = 12;
```

The value 12 will be assigned to each variable listed in the statement.*

* The assignment operator works from right to left. 12 is first assigned to d, then to c, then to b, then to a.

## Combined Assignment Operators

Quite often, programs have assignment statements of the following form:
number = number + 1;

The expression on the right side of the assignment operator gives the value of number plus 1. The result is then assigned to number, replacing the value that was previously stored there. Effectively, this statement adds 1 to number. In a similar fashion, the following statement subtracts 5 from number:
number = number - 5;

If you have never seen this type of statement before, it might cause some initial confusion because the same variable name appears on both sides of the assignment operator. Table 8 shows other examples of statements written this way.

| Statement | What It Does | Value of x After the Statement |
| :--- | :--- | :--- |
| x = x + 4; | Adds 4 to x | 10 |
| x = x - 3; | Subtracts 3 from x | 3 |
| x = x * 10; | Multiplies x by 10 | 60 |
| x = x / 2; | Divides x by 2 | 3 |
| x = x % 4 | Makes x the remainder of x / 4 | 2 |

These types of operations are very common in programming. For convenience, C++ offers a special set of operators designed specifically for these jobs. Table 9 shows the combined assignment operators, also known as compound operators, and arithmetic assignment operators.

| Operator | Example Usage | Equivalent to |
| :--- | :--- | :--- |
| += | x += 5; | x = x + 5; |
| -= | y -= 2; | y = y - 2; |
| *= | z *= 10; | z = z * 10; |
| /= | a /= b; | a = a / b; |
| %= | c %= 3; | c = c % 3; |

As you can see, the combined assignment operators do not require the programmer to type the variable name twice. Also, they give a clear indication of what is happening in the statement. Program 11 uses combined assignment operators.
