# Table 5-4 Variables Used in the Central Mountain Credit Union Case Study

| Variable | Description |
| :--- | :--- |
| loan | A double. Holds the loan amount. |
| rate | A double. Holds the annual interest rate. |
| moInterestRate | A double. Holds the monthly interest rate. |
| years | A double. Holds the number of years of the loan. |
| balance | A double. Holds the remaining balance to be paid. |
| term | A double. Used in the monthly payment calculation. |
| payment | A double. Holds the monthly payment amount. |
| numPayments | An int. Holds the total number of payments. |
| month | An int. Loop control variable that holds the current payment number. |
| moInterest | A double. Holds the monthly interest amount. |
| principal | A double. Holds the amount of the monthly payment that pays down the loan. |

# Program Design

Figure 5-19 shows a hierarchy chart for the program.

# Figure 5-19

![](bbox=[0.09, 0.52, 0.91, 0.72])

# Detailed Pseudocode (including actual variable names and needed calculations)

```
Input loan, rate, years
numPayments = years * 12.0
moInterestRate = rate / 12.0
term = (1 + moInterestRate)**numPayments
payment = (loan * moInterestRate * term) / (term - 1.0)
Display payment
Display a report header with column headings
balance = loan    // Remaining balance starts out as full loan amount
```