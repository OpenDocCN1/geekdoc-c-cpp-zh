# # Central Mountain Credit Union Case Study

The manager of the Central Mountain Credit Union has asked you to write a loan amortization program that his loan officers can run on their laptops. Here is what it should do.

# ## Problem Statement

When given the loan amount, annual interest rate, and number of years of a loan, the program must determine and display the monthly payment amount. It must then create and display an amortization table that lists the following information for each month of the loan:

+   - payment number
+   - amount of that month's payment that was applied to interest
+   - amount of that month's payment that was applied to principal
+   - balance after that payment.

The following report may be used as a model. It shows all the required information on a $2,000 loan at 7.5 percent annual interest for 0.5 years (i.e., 6 months).

Monthly payment: $340.66

| Month | Interest | Principal | Balance |
|---|---|---|---|
| 1 | 12.50 | 328.16 | 1671.84 |
| 2 | 10.45 | 330.21 | 1341.62 |
| 3 | 8.39 | 332.28 | 1009.34 |
| 4 | 6.31 | 334.35 | 674.99 |
| 5 | 4.22 | 336.44 | 338.55 |
| 6 | 2.12 | 338.55 | 0.00 |

# ## Calculations

The credit union uses the following formula to calculate the monthly payment of a loan:

```
Payment = \frac{Loan * Rate/12 * Term}{Term - 1}

where:
Loan = Amount of the loan
Rate = Annual interest rate
Term = (1 + Rate/12)^{Years*12}
```

# ## Variables

Table 5-4 lists the variables needed in the program.