For example, 5! is clearly equal to 5 * 4! as is shown by the following:

```
5! = 5 . 4 . 3 . 2 . 1
5! = 5 . (4 . 3 . 2 . 1)
5! = 5 . (4!)
```

# Evaluating 5!

The evaluation of 5! would proceed as shown in Fig. 6.27, which illustrates how the succession of recursive calls proceeds until 1! is evaluated to be 1, terminating the recursion. Figure 6.27(b) shows the values returned from each recursive call to its caller until the final value is calculated and returned.

![](bbox=[0.13, 0.3, 0.85, 0.63])

Fig. 6.27 Recursive evaluation of 5!.

# Using a Recursive Factorial Function to Calculate Factorials

Figure 6.28 uses recursion to calculate and print the factorials of the integers 0–10. (The choice of the data type unsigned long is explained momentarily.) The recursive function factorial (lines 18–24) first determines whether the terminating condition == 1 (line 20) is true. If number is less than or equal to 1, the factorial function returns 1 (line 21), no further recursion is necessary and the function terminates. If number is greater than 1, line 23 expresses the problem as the product of number and a recursive call to factorial evaluating the factorial of number - 1, which is a slightly simpler problem than the original calculating factorial(number).

# Why We Chose Type unsigned long in This Example

Function factorial has been declared to receive a parameter of type unsigned long and return a result of type unsigned long. This is shorthand notation for unsigned long int. The C++ standard requires that a variable of type unsigned long int be at least as big as an int.