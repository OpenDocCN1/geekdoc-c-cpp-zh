```
Do you want to enter another value (y or n)? y
Enter an integer value: 10
Factorial 10 is 3628800
Do you want to enter another value (y or n)? y
Enter an integer value: 13
Factorial 13 is 1932053504
Do you want to enter another value (y or n)? y
Enter an integer value: 22
Factorial 22 is -522715136
Do you want to enter another value (y or n)? n
```

# How It Works

Factorial values grow very fast. In fact, 12 is the largest input value for which this example produces a correct result. The factorial of 13 is actually 6,227,020,800, not 1,932,053,504, as the program tells you. If you run it with even larger input values, leading digits are lost in the result stored in the variable `factorial`, and you may well get negative values for the factorial, as you do when you ask for the factorial of 22.

This situation doesn't cause any error messages, so it is of paramount importance that you are sure that the values you're dealing in a program can be contained in the permitted range of the type of variable you're using. You also need to consider the effects of incorrect input values. Errors of this kind, which occur silently, can be very hard to find.

The outer of the two nested loops is the do-while loop, which controls when the program ends. As long as you keep entering y or Y at the prompt, the program continues to calculate factorial values. The factorial for the integer entered is calculated in the inner `for` loop. This is executed `value` times, to multiply the variable `factorial` (with an initial value of 1) with successive integers from 2 to `value`.

# TRY IT OUT Another Nested Loop

Nested loops can be a little confusing, so let's try another example. This program generates a multiplication table of a given size.

```
// Ex3_14.cpp
// Using nested loops to generate a multiplication table
#include <iostream>
#include <iomanip>
using std::cout;
using std::endl;
using std::setw;
int main()
{
   const int size(12);      // Size of table
```