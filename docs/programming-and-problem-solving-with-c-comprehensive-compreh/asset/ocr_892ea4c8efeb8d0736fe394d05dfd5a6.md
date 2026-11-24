```
Set monthlyInterest to YEARLY_INTEREST divided by 12
Set numberOfPayments to NUMBER_OF_YEARS times 12
Set payment to (LOAN_AMOUNT * pow(1+monthlyInterest,
numberOfPayments) * monthlyInterest) / (pow(1+monthlyInterest,
numberOfPayments) - 1)
```

Now all that is left is to print out the answer in a clear, concise format. Let's use a precision of 2 for the floating-point values and a fixed format.

```
Output Results

Print "For a loan amount of "LOAN_AMOUNT" with an interest rate of
"YEARLY_INTEREST" and a "NUMBER_OF_YEARS "year mortgage,"
Print "your monthly payments are $"payment"."
```

From the algorithm, we can create tables of constants and variables to help us write the declarations for the program.

# CONSTANTS

| Name | Value | Function |
| :--- | :--- | :--- |
| LOAN_AMOUNT | 50000.00 | Amount of the loan |
| YEARLY_INTEREST | 0.0524 | Yearly interest rate |
| NUMBER_OF_YEARS | 7 | Number of years |

# VARIABLES