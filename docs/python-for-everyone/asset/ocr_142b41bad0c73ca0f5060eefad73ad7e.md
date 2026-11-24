# ## Business P5.23

Write a program that prints instructions to get coffee, asking the user for input whenever a decision needs to be made. Decompose each task into a function, for example:

```
def brewCoffee() :
    print("Add water to the coffee maker.")
    print("Put a filter in the coffee maker.")
    grindCoffee()
    print("Put the coffee in the filter.")
    ...
```

# ## Business P5.24

Write a program that prints a paycheck. Ask the program user for the name of the employee, the hourly rate, and the number of hours worked. If the number of hours exceeds 40, the employee is paid “time and a half,” that is, 150 percent of the hourly rate for the hours exceeding 40. Your check should look similar to that in the figure below. Use fictitious names for the payer and the bank. Be sure to use stepwise refinement and break your solution into several functions. Use the intName function to print the dollar amount of the check.

![](bbox=[0.315, 0.383, 0.875, 0.55])

# ## Business P5.25

Postal bar codes. For faster sorting of letters, the United States Postal Service encourages companies that send large volumes of mail to use a bar code denoting the zip code (see Figure 6).

The encoding scheme for a five-digit zip code is shown in Figure 7. There are full-height frame bars on each side. The five encoded digits are followed by a check digit, which is computed as follows: Add up all digits, and choose the check digit to make the sum a multiple of 10. For example, the zip code 95014 has a sum of 19, so the check digit is 1 to make the sum equal to 20.

![](bbox=[0.19, 0.76, 0.52, 0.9])

# Figure 6 A Postal Bar Code

![](bbox=[0.57, 0.81, 0.91, 0.9])

# Figure 7 Encoding for Five-Digit Bar Codes