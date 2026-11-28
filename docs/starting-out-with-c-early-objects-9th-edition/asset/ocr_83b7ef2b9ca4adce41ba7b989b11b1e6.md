Program 3-8 shows another use of a type cast.

# Program 3-8

```
// This program prints a character from its ASCII code.
#include <iostream>
using namespace std;

int main()
{
   int number = 65;

   // Display the value of the number variable
   cout << number << endl;

   // Use a type cast to display the value of number
   // converted to the char data type
   cout << static_cast<char>(number) << endl;
   return 0;
}
```

# Program Output

```
65
A
```

Let's take a closer look at this program. In line 7 the int variable number is initialized with the value 65. In line 10, number is sent to cout, causing 65 to be displayed. In line 14, a type cast expression is used to convert the value in number to the char data type before sending it to cout. Recall from Chapter 2 that characters are stored in memory as integer ASCII codes. Because the number 65 is the ASCII code for the letter 'A', the statement on line 14 causes the letter 'A' to be displayed.

> NOTE: C++ provides several different type cast expressions. A static_cast is the most commonly used type cast expression, so it is the one we will primarily use in this book. Additional information on type casts is contained in Appendix K on this book's companion website at pearsonhighered.com/gaddis.

# C-style and Prestandard C++ Type Cast Expressions

Even though the static_cast is the preferred type cast expression in use today, C++ also supports two older forms that you should know about: the C-style form and the prestandard C++ form. The C-style cast places the data type to be converted to, enclosed in parentheses, in front of the operand whose value is to be converted. Because the type cast operator precedes the operand, this type cast notation is called prefix notation. Here is an example.

```
booksPerMonth = (double)books / months;
```

The prestandard C++ form of the type cast expression also places the data type to be converted to before the operand whose value is to be converted, but it places the