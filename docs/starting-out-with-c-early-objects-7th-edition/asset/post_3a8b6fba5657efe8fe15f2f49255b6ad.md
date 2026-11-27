
prior to the division operation. This forces C++ to automatically convert the value of the other operand to a double.

Program 3-8 shows another use of a type cast.

## Program 3-8

```cpp
// This program prints a character from its ASCII code.
#include <iostream>
using namespace std;

int main()
{
   int number = 65;

   // Display the value of the int variable
   cout << number << endl;

   // Use a type cast expression to display the value of number
   // as a char.
   cout << static_cast<char>(number) << endl;
   return 0;
}
```

### Program Output

A

Let's take a closer look at this program. In line 7 the int variable number is initialized with the value 65. In line 10, number is sent to cout, causing 65 to be displayed. In line 14, a type cast expression is used to convert the value in number to the char data type before sending it to cout. Recall from Chapter 2 that characters are stored in memory as their ASCII codes. Because the value 65 is the ASCII code for the letter 'A', the statement on line 14 causes the letter 'A' to be displayed.

NOTE: C++ provides several different type cast expressions. A static_cast is the most commonly used type cast expression, so it is the one we will primarily use in this book. Additional information on type casts is contained in Appendix I, which can be found on the CD accompanying your textbook.

## C-style and Prestandard C++ Type Cast Expressions

C++ also supports two older methods of creating type cast expressions: the C-style form and the prestandard C++ form. The C-style cast places the data type to be converted to, enclosed in parentheses, in front of the operand whose value is to be converted. Here are three examples:

```cpp
cout << (int) 2.6;    // Display integer 2
intVal = (int)number; // Assign intVal the
                      // number, converted to an
                      // int
books = (double) books / months; // Converts a copy of the
                                 // value stored in books to a
                                 // double before performing the
                                 // operation
```

Because the typecast operator appears in parentheses preceding the operand, this form of type cast notation is called prefix notation.

The prestandard C++ form of the type cast expression also places the data type to be converted to before the operand whose value is to be converted, but it places the parentheses around the data type instead of the operand. Here are the same three examples as they would be written using the prestandard C++ form of type casting.

```cpp
cout << int(2.6);
intVal = int(number);
```

This type cast notation is called functional notation.

The static_cast expression is recommended by the ANSI standard for this type of data type conversion and is now considered preferable to either the C-style or the prestandard C++ form of type casting. However, you will probably see code in the workplace that uses those older styles. Program 3-8 illustrates how Program 3-7 would be written using a prestandard C++ type cast.

## Program 3-9

```cpp
// This program illustrates the standard C++ form of type casting.
#include <iostream>
using namespace std;
int main()
{
   int books,
       months;
   double booksPerMonth;
   // Get user inputs.
   cout << "How many books do you plan to read? ";
   cin >> books;
   cout << "How many months will it take you to read them? ";
   cin >> months;
   // Compute and display books read per month.
   booksPerMonth = static_cast<double>(books) / months;
   cout << "That is " << booksPerMonth << " books per month.\n";
   return 0;
}
```

The output is identical to that produced by Program 3-7.

## 3.5 Overflow and Underflow

CONCEPT: When a value cannot fit in the number of bits provided by a variable's data type, overflow or underflow occurs.

Just as a bucket will overflow if you try to put more water in it than it can hold, a variable will overflow if you attempt to store a value in it that is too big to store than it has available. Let's look at an example. Suppose a short int that uses 2 bytes of memory has the following value stored in it.

![](img/c9f24889fd2f47832bbfd58a740f2229_201_0.png)

This is the binary representation of 32,767, the largest value that will fit in this data type. Without going into the details of how negative numbers are stored, it is helpful to understand that for integer data types that store both positive and negative numbers, a number with a 0 in the high order bit (i.e., leftmost) bit is interpreted as a positive number and a number with a 1 in the high order bit is interpreted as a negative number. If we add 1 to the value stored in the short int variable, the variable will now be holding the following bit pattern.

![](img/c9f24889fd2f47832bbfd58a740f2229_201_1.png)

But this is not 32,768. It is interpreted as a negative number instead, which was not what was intended. A binary 1 has "flowed" into the high bit position. This is called overflow.

Likewise, when an integer variable is holding the value at the far end of its data type's negative range and 1 is subtracted from it, the 1 in its high order bit will become a 0 and the resulting number will be interpreted as a positive number. This is another example of overflow.

In addition to overflow, floating-point values can also experience underflow. This occurs when a value is too close to zero, so small that more digits of precision are needed to express it than can be stored in the variable holding it. Program 3-10 illustrates both overflow and underflow.

## Program 3-10

```cpp
// This program demonstrates overflow and underflow.
#include <iostream>
using namespace std;

int main()
{
   // Set bigVar to the maximum value a short int can hold
   short bigVar = 32767;

   // Set bigVar to a number too small to fit in a float
   float smallVar = 3.0e-47;

   // Display bigVar.
   cout << "Original value of bigVar: " << bigVar << endl;

   // Add 1 to bigVar to make it overflow
   bigVar = bigVar + 1;
   cout << "bigVar after overflow: " << bigVar << endl;

   // Subtract 1 from bigVar to make it overflow again
   bigVar = bigVar - 1;
   cout << "bigVar after underflow: " << bigVar << endl;

   // Display smallVar.
   cout << "Original value of very tiny smallVar: " << smallVar << endl;
   return 0;
}
```

```
Program Output
Original value of bigVar 32767
bigVar after overflow -32768
bigVar after underflow 32767
Original value of very tiny smallVar 0
```

Although some systems display an error message when an overflow or underflow occurs, most do not. The variable simply holds an incorrect value now and the program keeps running. Therefore, it is important to select a data type for each variable that has enough bits to store the values you will store in it.

## Checkpoint

### 3.14 Assume the following variable definitions:

```cpp
int a = 5, b = 10;
double x = 3.4, y = 20.1;
```

What are the values of the following expressions?

- A) b / a
- B) b * a
- C) static_cast<double>(b / a)
- D) static_cast<double>(b) / a
- E) b / static_cast<double>(a)
- F) static_cast<double>(b) / static_cast<double>(a)
- G) b / static_cast<int>(x)
- H) static_cast<int>(x) * static_cast<int>(y)
- I) static_cast<int>(x * y)
- J) static_cast<double>(static_cast<int>(x) * static_cast<int>(y))

### 3.15 What will the following program display if a capital B is entered when the cin statement asks the user to input a letter?

```cpp
#include <iostream>
using namespace std;
int main()
{
   char letter;
   cout << "The ASCII value of uppercase letters"
        << " are:" << endl;
   cout << static_cast<int>('A') << " "
        << static_cast<int>('Z') << endl;
   cout << "The ASCII value of lowercase letters"
        << " are:" << endl;
   cout << static_cast<int>('a') << " " << endl;
   cout << static_cast<int>('z') << endl;
   cout << "Enter a letter and I will tell you its" << " ASCII code.";
   cin >> letter;
   cout << "The ASCII code for " << letter << " is"
        << static_cast<int>(letter) << endl;
   return 0;
}
```

### 3.16 What will the following program display?

```cpp
#include <iostream>
using namespace std;
int main()
{
   int integer1 = 10;
   int integer2 = 2;
   double result;
   result = integer1 / integer2;
   cout << "result = " << result << endl;
   result = static_cast<double>(integer1) /
            integer2;
   cout << "result = " << result << endl;
   return 0;
}
```

## 3.6 Named Constants

CONCEPT: Constants may be given names that symbolically represent them in a program.

In Chapter 2, you learned about numbers and strings being expressed as constants. For example, the following statement contains the numeric constant 6.129:
