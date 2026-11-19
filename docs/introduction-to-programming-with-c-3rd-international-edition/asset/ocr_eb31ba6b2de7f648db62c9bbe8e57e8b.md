The variable amount is a double decimal representing dollars and cents. It is converted to an int variable remainingAmount, which represents all the cents. For instance, if amount is 11.56, then the initial remainingAmount is 1156. The division operator yields the integer part of the division. So 1156 / 100 is 11. The remainder operator obtains the remainder of the division. Therefore, 1156 % 100 is 56.

The program extracts the maximum number of dollars from the total amount and obtains the remaining amount in the variable remainingAmount (lines 14–15). It then extracts the maximum number of quarters from remainingAmount and obtains a new remainingAmount (lines 18–19). Continuing the same process, the program finds the maximum number of dimes, nickels, and pennies in the remaining amount.

One serious problem with this example is the possible loss of precision when casting a double amount to an int remainingAmount. This could lead to an inaccurate result. If you try to enter the amount 10.03, then 10.03 * 100 becomes 1002.9999999999999. You will find that the program displays 10 dollars and 2 pennies. To fix the problem, enter the amount as an integer value representing cents (see Programming Exercise 2.24).

# ## 2.16 Common Errors

Common elementary programming errors often involve undeclared variables, uninitialized variables, integer overflow, unintended integer division, and round-off errors.

# ### Common Error 1: Undeclared/Uninitialized Variables and Unused Variables

A variable must be declared with a type and assigned a value before using it. A common error is not declaring a variable or initializing a variable. Consider the following code:

```
```cpp
double interestRate = 0.05;
double interest = interestRate * 45;
```
```

This code is wrong, because interestRate is assigned a value 0.05, but interestrate has not been declared and initialized. C++ is case-sensitive, so it considers interestRate and interestrate to be two different variables.

If a variable is declared, but not used in the program, it might be a potential programming error. So, you should remove the unused variable from your program. For example, in the following code, taxRate is never used. Therefore, it should be removed from the code.

```
```cpp
double interestRate = 0.05;
double taxRate = 0.05;
double interest = interestRate * 45;
cout << "Interest is " << interest << endl;
```
```

# ### Common Error 2: Integer Overflow

Numbers are stored with a limited number of digits. When a variable is assigned a value that is too large (in size) to be stored, it causes overflow. For example, executing the following statement causes overflow, because the largest value that can be stored in a variable of the short type is 32767. 32768 is too large.

```
```cpp
short value = 32767 + 1; // value will actually become -32768
```
```

Likewise, executing the following statement causes overflow because the smallest value that can be stored in a variable of the short type is -32768. The value -32769 is too large to be stored in a short variable.

```
```cpp
short value = -32768 - 1; // value will actually become 32767
```
```