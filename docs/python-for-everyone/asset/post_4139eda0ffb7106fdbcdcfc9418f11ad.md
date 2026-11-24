
```
10 print("Digit sum:", digitSum(9))
11 print("Expected: 9")
12 print("Digit sum:", digitSum(0))
13 print("Expected: 0")
14 
15 # Computes the sum of the digits of a number.
16 # param n an integer > 0
17 # return the sum of the digits of n
18 #
19 def digitSum(n) :
20     if n == 0 : return 0 # Special case for terminating the recursion
21     return digitSum(n // 10) + n % 10 # General case
22 
23 # Start the program.
24 main()
```

## CHAPTER SUMMARY

### Understand the concepts of functions, arguments, and return values.

- A function is a named sequence of instructions.
- Arguments are supplied when a function is called.
- The return value is the result that the function computes.

![](img/750b92790cdabe8df976962ba8bc905d_285_0.png)

### Be able to implement functions.

- When defining a function, you provide a name for the function and a variable for each argument.
- Function comments explain the purpose of the function, the meaning of the parameter variables and return value, as well as any special requirements.

![](img/750b92790cdabe8df976962ba8bc905d_285_1.png)

### Describe the process of parameter passing.

- Parameter variables hold the arguments supplied in the function call.

![](img/750b92790cdabe8df976962ba8bc905d_285_2.png)

### Describe the process of returning a value from a function.

- The return statement terminates a function call and yields the function result.
- Turn computations that can be reused into functions.

![](img/750b92790cdabe8df976962ba8bc905d_285_3.png)

### Design and implement functions without return values.

- Some functions may not return a value, but they can produce output.

![](img/750b92790cdabe8df976962ba8bc905d_285_4.png)

### Develop functions that can be reused for multiple problems.

- Eliminate replicated code or pseudocode by defining a function.
- Design your functions to be reusable. Supply parameter variables for the values that can vary when the function is reused.

### Apply the design principle of stepwise refinement.

![](img/750b92790cdabe8df976962ba8bc905d_286_0.png)

- Use the process of stepwise refinement to decompose complex tasks into simpler ones.
- When you discover that you need a function, write a description of the parameter variables and return values.
- A function may require simpler functions to carry out its work.

### Determine the scope of variables in a program.

- The scope of a variable is the part of the program in which it is visible.

![](img/750b92790cdabe8df976962ba8bc905d_286_1.png)

### Understand recursive function calls and implement simple recursive functions.

![](img/750b92790cdabe8df976962ba8bc905d_286_2.png)

- A recursive computation solves a problem by using the solution to the same problem with simpler inputs.
- For a recursion to terminate, there must be special cases for the simplest inputs.
- The key to finding a recursive solution is reducing the input to a simpler input for the same problem.
- When designing a recursive solution, do not worry about multiple nested calls. Simply focus on reducing a problem to a slightly simpler one.

## REVIEW QUESTIONS

- R5.1 In which sequence are the lines of the cubes.py program in Section 5.2 executed, starting with the first line of main?

- R5.2 Write function headers with comments for the tasks described below.

- a. Computing the larger of two integers
- b. Computing the smallest of three floating-point numbers
- c. Checking whether an integer is a prime number, returning True if it is and False otherwise
- d. Checking whether a string is contained inside another string
- e. Computing the balance of an account with a given initial balance, an annual interest rate, and a number of years earning interest
- f. Printing the balance of an account with a given initial balance and an annual interest rate over a given number of years
- g. Printing the calendar for a given month and year
- h. Computing the day of the week for a given day, month, and year (as a string such as "Monday")
- i. Generating a random integer between 1 and n

### R5.3 True or false?

- a. A function has exactly one return statement.
- b. A function has at least one return statement.
- c. A function has at most one return value.
- d. A function that does not return a value never has a return statement.
- e. When executing a return statement, the function exits immediately.
- f. A function that does not return a value must print a result.
- g. A function without parameter variables always returns the same value.

### R5.4 Consider these functions:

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

- a. x1 = f(2)
- b. x2 = g(h(2))
- c. x3 = k(g(2) + h(2))
- d. x4 = f(0) + f(1) + f(2)
- e. x5 = f(-1) + g(-1) + h(-1) + k(-1)

### R5.5 What is the difference between an argument and a return value? How many arguments can a function call have? How many return values?

### R5.6 Design a function that prints a floating-point number as a currency value (with a $ sign and two decimal digits).

- a. Indicate how the programs ch02/volume2.py and ch04/investment.py should change to use your function.
- b. What change is required if the programs should show a different currency, such as euro?

### Business R5.7 Write pseudocode for a function that translates a telephone number with letters in it (such as 1-800-FLOWERS) into the actual phone number. Use the standard letters on a phone pad.

![](img/750b92790cdabe8df976962ba8bc905d_287_0.png)

### R5.8 For each of the variables in the following program, indicate the scope. Then determine what the program prints, without actually running the program.

```
1 a = 0
2 b = 5
3
4 def main() :
5     global a, b
6     i = 10
7     b = g(i)
8     print(a + b + i)
9
10 def f(i) :
11     n = 0
12     while n * n <= i :
13         n = n + 1
14     return n - 1
15
16 def g(a) :
17     b = 0
18     for i in range(a) :
19         i = f(i)
20     b = b + i
```

### R5.9 We have seen three kinds of variables in Python: global variables, parameter variables, and local variables. Classify the variables of Exercise R5.8 according to these categories.

### R5.10 Use the process of stepwise refinement to describe the process of making scrambled eggs. Discuss what you do if you do not find eggs in the refrigerator.

### R5.11 Perform a walkthrough of the intName function with the following arguments:

- a. 5
- b. 12
- c. 21
- d. 301
- e. 324
- f. 0
- g. -2

### R5.12 Consider the following function:

```
def f(a) :
    if a < 0 : return -1
    n = a
    while n > 0 :
        if n % 2 == 0 : # n is even
            n = n / 2
        elif n == 1 :
            return 1
        else :
            n = 3 * n + 1
    return 0
```

Perform traces of the computations f(-1), f(0), f(1), f(2), f(10), and f(100).

### R5.13 Consider the following function that is intended to swap the values of two integers:

```python
def main() :
    x = 3
    y = 4
    falseSwap(x, y)
    print(x, y)

def falseSwap(a, b) :
    temp = a
    a = b
    b = temp
```

Why doesn't the falseSwap function swap the contents of x and y?

### R5.14 Give pseudocode for a recursive function for printing all substrings of a given string. For example, the substrings of the string "rum" are "rum", "ru", "um", "r", "u", "m", and the empty string. You may assume that all letters of the string are different.

### R5.15 Give pseudocode for a recursive function that sorts all letters in a string. For example, the string "goodbye" would be sorted into "bdegooy".

## PROGRAMMING EXERCISES

### P5.1 Write the following functions and provide a program to test them.

- a. def smallest(x, y, z) (returning the smallest of the arguments)
- b. def average(x, y, z) (returning the average of the arguments)

### P5.2 Write the following functions and provide a program to test them.

- a. def allTheSame(x, y, z) (returning true if the arguments are all the same)
- b. def allDifferent(x, y, z) (returning true if the arguments are all different)
- c. def sorted(x, y, z) (returning true if the arguments are sorted, with the smallest one coming first)

### P5.3 Write the following functions.

- a. def firstDigit(n) (returning the first digit of the argument)
- b. def lastDigit(n) (returning the last digit of the argument)
- c. def digits(n) (returning the number of digits of the argument)

For example, firstDigit(1729) is 1, lastDigit(1729) is 9, and digits(1729) is 4. Provide a program that tests your functions.

### P5.4 Write a function

def middle(string)

that returns a string containing the middle character in string if the length of string is odd, or the two middle characters if the length is even. For example, middle("middle") returns "dd".

### P5.5 Write a function

def repeat(string, n, delim)

that returns the string string repeated n times, separated by the string delim. For example, repeat("ho", 3, ", ") returns "ho, ho, ho".
