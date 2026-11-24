# SOFTWARE MAINTENANCE CASE STUDY: Refactoring a Program

# GetRest(Out: monthlyInterest, numberOfYears)

```
Get monthlyInterest
Get Years
```

# GetInterest(Out: monthlyInterest)

Remember that the yearly interest can be entered either as a percentage or as a decimal value. The GetInterest module can decide which form was used for input and send the appropriate value back to the calling module.

```
Print "Input interest rate. An interest rate of less than 0.25 is assumed to be "
" a decimal rather than a percentage."
Read yearlyInterest
IF (yearlyInterest greater than or equal to 0.25)
Set yearlyInterest to yearlyInterest / 100
Set monthlyInterest to yearlyInterest / 12
```

# GetYears(Out: numberOfYears)

```
Print "Enter number of years of the loan."
Read numberOfYears
```

# DeterminePayment(Out: payment;
In: loanAmount, monthlyInterest, numberOfPayments)

```
Set payment to (loanAmount * pow(1 + monthlyInterest, numberOfPayments))
* monthlyInterest)/(pow(1 + monthlyInterest, numberOfPayments) - 1);
```

# PrintResults(In: loanAmount, yearlyInterest, numberOfPayments,
payment, totalInterest)

In the original versions, we computed the total amount of interest in the output statement because the calculation was an add-on feature. Here we have put where it belongs in the main module. However, we leave the conversion of the interest rate to a percentage as part of the output.

```
Print "Loan amount: "loanAmount
Print "Interest rate: "interestRate * 100, "%"
Print "Number of payments: "numberOfPayments
Print "Monthly payments: "payment
Print "Total interest: "totalInterest
```