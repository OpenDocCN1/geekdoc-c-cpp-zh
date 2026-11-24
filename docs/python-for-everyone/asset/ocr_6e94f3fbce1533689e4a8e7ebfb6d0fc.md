# R5.3 True or false?

+   a. A function has exactly one return statement.
+   b. A function has at least one return statement.
+   c. A function has at most one return value.
+   d. A function that does not return a value never has a return statement.
+   e. When executing a return statement, the function exits immediately.
+   f. A function that does not return a value must print a result.
+   g. A function without parameter variables always returns the same value.

# R5.4 Consider these functions:

```
def f(x) :
    return g(x) + math.sqrt(h(x))

def g(x) :
    return 4 * h(x)

def h(x) :
    return x * x + k(x) - 1

def k(x) :
    return 2 * (x + 1)
```

Without actually compiling and running a program, determine the results of the following function calls.

+   a. x1 = f(2)
+   b. x2 = g(h(2))
+   c. x3 = k(g(2) + h(2))
+   d. x4 = f(0) + f(1) + f(2)
+   e. x5 = f(-1) + g(-1) + h(-1) + k(-1)

# R5.5 What is the difference between an argument and a return value? How many arguments can a function call have? How many return values?

# R5.6 Design a function that prints a floating-point number as a currency value (with a $ sign and two decimal digits).

+   a. Indicate how the programs ch02/volume2.py and ch04/investment.py should change to use your function.
+   b. What change is required if the programs should show a different currency, such as euro?

# Business R5.7 Write pseudocode for a function that translates a telephone number with letters in it (such as 1-800-FLOWERS) into the actual phone number. Use the standard letters on a phone pad.

![](bbox=[0.512, 0.796, 0.632, 0.922])