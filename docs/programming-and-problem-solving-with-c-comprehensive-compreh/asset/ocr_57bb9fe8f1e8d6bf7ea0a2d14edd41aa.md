```
Open inData
Open outData
Input loanAmount, yearlyInterest, numberOfYears
Set monthlyInterest to yearlyInterest divided by 12
Set numberOfPayments to numberOfYears times 12
Set payment to (loanAmount * pow(1 + monthlyInterest, numberOfPayments) * monthlyInterest) /
(pow(1 + monthlyInterest, numberOfPayments) - 1) Print "For a loan amount of " loanAmount
"with an interest rate of " yearlyInterest " and a " numberOfYears "year mortgage,"
Print "your monthly payments are $ " payment " ."
Close inData
Close outData
```

From this algorithm we can construct a table of the variables required, and then write the declarations and executable statements of the program.

In practice, you write your design not as a tree diagram, but rather as a series of modules grouped by levels of abstraction.

# Main

# Level 0

+   - Open Files
+   - Input Values
+   - Calculate Values
+   - Output Results
+   - Close Files

# Open Files

# Level 1