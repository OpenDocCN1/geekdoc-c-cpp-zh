Last run:

Enter two numbers:
365
0
Enter 'd' to divide, anything else to multiply: d
You wish to divide!
Division by zero is not allowed

# Analysis

The output is the result of running the program three times with three different sets of input, and as you can see, the program has executed different code paths for each of these three runs. This program has a few changes compared to Listing 6.1.

+   - The numbers are accepted as floating-point variables, to better handle decimals, which are important when dividing numbers.
+   - The if condition is different than in Listing 6.1. You no longer check whether the user has pressed 'm'; rather, Line 14 contains an expression (userSelection == 'd') that evaluates to true when the user presses d. If so, you proceed with division.
+   - Given that this program divides two numbers, and the divisor is entered by the user, it is important to check whether the divisor is nonzero. This is done using the nested if in Line 17.

Thus, this program demonstrates how nested if constructs can be very useful in performing different tasks, depending on the evaluation of multiple parameters.

Tip

The nested tabs (whitespaces) in the code are optional, but they make a significant contribution to the readability of the nested if constructs. IDEs and code editors help indent code automatically.

Note that if...else constructs can also be grouped together. Listing 6.4 is a program that asks the user for the day of the week and then tells what that day is named after using grouped if...else constructs.

# Input

# Listing 6.4 Using a Grouped if...else Construct

```
0: #include <iostream>
1: using namespace std;
2:
3: int main()
4: {
```