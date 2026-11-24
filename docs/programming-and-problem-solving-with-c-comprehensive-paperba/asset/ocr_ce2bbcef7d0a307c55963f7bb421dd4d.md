![](bbox=[0.05, 0.06, 0.82, 0.38])

# FIGURE 4.4 Solution Tree of Mortgage Program

How do we translate a functional decomposition into a C++ program? If you look closely at FIGURE 4.4, you can see that the concrete steps (which are shaded) can be assembled into a complete algorithm for solving the problem. The order in which they are assembled is determined by their position in the tree. We start at the top of the tree, at level 0, with the first step, “Open Files.” Because it is abstract, we must go to the next level, level 1. There we find a series of concrete steps that correspond to this step; this series of steps becomes the first part of our algorithm. Because the conversion process is now concrete, we can go back to level 0 and go on to the next step, “Input Values.” Because it is abstract, we go to level 1 and find a series of concrete steps that correspond to this step; this series of steps becomes the next part of our algorithm. Returning to level 0, we go on to the next step, “Calculate Values.” Finally we return to level 0 for the last time and complete the last steps, “Output Results” and “Close Files.”

```
Open inData
Open outData
Input loanAmount, yearlyInterest, numberOfYears
Set monthlyInterest to yearlyInterest divided by 12
Set numberOfPayments to numberOfYears times 12
Set payment to (loanAmount * pow(1 + monthlyInterest, numberOfPayments)
* monthlyInterest) / (pow(1 + monthlyInterest, numberOfPayments) - 1)
Print “For a loan amount of “ loanAmount “ with an interest rate of “
yearlyInterest “ and a “ numberOfYears “ year mortgage,”
Print “Your monthly payments are $” payment “.”
Close inData
Close outData
```