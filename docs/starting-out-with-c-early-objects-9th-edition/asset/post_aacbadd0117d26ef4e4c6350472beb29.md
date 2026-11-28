
parentheses around the operand rather than around the data type. This typecast notation is called functional notation. Here is an example.

```
booksPerMonth = double(books) / months;
```

## Checkpoint

3.14 Assume the following variable definitions:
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

3.15 What will the following program code display if a capital B is entered when the cin statement asks the user to input a letter?

```
char letter;

cout << "The ASCII values of uppercase letters are "
<< static_cast<int>('A') << " - "
<< static_cast<int>('Z') << endl;

cout << "The ASCII values of lowercase letters are "
<< static_cast<int>('a') << " - "
<< static_cast<int>('z') << endl << endl;

cout << "Enter a letter and I will tell you its ASCII code: ";
cin >> letter;
cout << "The ASCII code for " << letter << " is "
<< static_cast<int>(letter) << endl;
```

3.16 What will the following program code display?

```
int integer1 = 19,
    integer2 = 2;
double doubleVal;

doubleVal = integer1 / integer2;
cout << doubleVal << endl;

doubleVal = static_cast<double>(integer1) / integer2;
cout << doubleVal << endl;

doubleVal = static_cast<double>(integer1 / integer2);
cout << doubleVal << endl;
```

## 3.4 Overflow and Underflow

CONCEPT: When a value cannot fit in the number of bits provided by a variable's data type, overflow or underflow occurs.

Just as a bucket will overflow if you try to put more water in it than it can hold, a variable will experience a similar problem if you try to store a value in it that requires more bits than it has available. Let's look at an example. Suppose a short int that uses 2 bytes of memory has the following value stored in it.

```
0 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1
```

This is the binary representation of 32,767, the largest value that will fit in this data type. Without going into the details of how negative numbers are stored, it is helpful to understand that for integer data types that store both positive and negative numbers, a number with a 0 in the high-order (i.e., leftmost) bit is interpreted as a positive number, and a number with a 1 in the high-order bit is interpreted as a negative number. If 1 is added to the value stored above, the variable will now be holding the following bit pattern.

```
1 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0
```

But this is not 32,768. Instead, it is interpreted as a negative number, which was not what was intended. A binary 1 has “flowed” into the high bit position. This is called overflow.

Likewise, when an integer variable is holding the value at the far end of its data type’s negative range and 1 is subtracted from it, the 1 in its high-order bit will become a 0, and the resulting number will be interpreted as a positive number. This is another example of overflow.

In addition to overflow, floating-point values can also experience underflow. This occurs when a value is too close to zero, so small that more digits of precision are needed to express it than can be stored in the variable holding it. Program 3-9 illustrates both overflow and underflow.

```
// This program demonstrates overflow and underflow.
#include <iostream>
using namespace std;

int main()
{
   // Set intVar to the maximum value a short int can hold
   short intVar = 32767;

   // Set floatVar to a number too small to fit in a float
   float floatVar = 3.0E-47;

   // Display intVar
   cout << "Original value of intVar " << intVar << endl;

   // Add 1 to intVar to make it overflow
   intVar = intVar + 1;
   cout << "intVar after overflow " << intVar << endl;

   // Subtract 1 from intVar to make it overflow again
   intVar = intVar - 1;
   cout << "intVar after 2nd overflow " << intVar << endl;

   // Display floatVar
   cout << "Value of very tiny floatVar " << floatVar;
   return 0;
}
```

### Program Output

```
Original value of intVar 32767
intVar after overflow -32768
intVar after 2nd overflow 32767
Value of very tiny floatVar 0
```

Although some systems display an error message when an overflow or underflow occurs, most do not. The variable simply holds an incorrect value now and the program keeps running. Therefore, it is important to select a data type for each variable that has enough bits to hold the values you will store in it.

## 3.5 Named Constants

> CONCEPT: Literals may be given names that symbolically represent them in a program.

In Chapter 2 you learned that values that will not change when a program runs can be stored as literals. However, sometimes this is not ideal. For example, assume the following statement appears in a banking program that calculates data pertaining to loans:

```
amount = balance * 0.069;
```

In such a program, two potential problems arise. First, it is not clear to anyone other than the original programmer what 0.069 is. It appears to be an interest rate, but in some situations there are fees associated with loan payments. How can the purpose of this statement be determined without painstakingly checking the rest of the program?

The second problem occurs if this number is used in other calculations throughout the program and must be changed periodically. Assuming the number is an interest rate, what if the rate changes from 6.9 percent to 7.2 percent? The programmer will have to search through the source code for every occurrence of the number.

Both of these problems can be addressed by using named constants. A named constant, also called a constant variable, is like a variable, but its content is read-only and cannot be changed while the program is running. Here is a definition of a named constant:

```
const double INTEREST_RATE = 0.069;
```

It looks just like a regular variable definition except that the word const appears before the data type name. The key word const is a qualifier that tells the compiler to make the variable read-only. This ensures that its value will remain constant throughout the program’s execution. If any statement in the program attempts to change its value, an error results when the program is compiled. A named constant can have any legal C++ identifier name, but many programmers use all uppercase letters in the name, as we have done here, to distinguish it from a regular variable.

When a named constant is defined, it must be initialized with a value. It cannot be defined and then later assigned a value with an assignment statement.

```
const double INTEREST_RATE; // illegal
INTEREST_RATE = 0.069; // illegal
```

An added advantage of using named constants is that they make programs more self-documenting. Once the named constant INTEREST_RATE has been correctly defined, the program statement

```
newAmount = balance * 0.069;
```

can be changed to read

```
newAmount = balance * INTEREST_RATE;
```

A new programmer can read the second statement and better understand what is happening. It is evident that balance is being multiplied by the interest rate. Another advantage to this approach is that widespread changes can easily be made to the program. Let’s say the interest rate appears in a dozen different statements throughout the program. If the rate changes, the initialization value in the definition of the named constant is the only value that needs to be modified. If the rate increases to 7.2 percent, the definition is simply changed to the following:

```
const double INTEREST_RATE = 0.072;
```

The program is then ready to be recompiled. Every statement that uses INTEREST_RATE will use the new value.

Named constants can also help prevent typographical errors in a program’s code. For example, suppose you use the number 3.14159 as the value of PI in a program that performs various geometric calculations. Each time you type the number 3.14159 in the program’s code, there is a chance that you will make a mistake with one or more of the digits. To help prevent a mistake such as this, you can define a named constant for PI, initialized with the number of decimal places you want depending on the required precision. Then you can use that constant in all of the formulas that require its value.
