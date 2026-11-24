```
DeterminePayment(loanAmount, monthlyInterest,
    numberOfPayments, payment);
totalInterest = payment * numberOfPayments - loanAmount;
PrintResults(loanAmount, monthlyInterest, numberOfPayments,
    payment, totalInterest);
GetLoanAmt(loanAmount);
}
return 0;
}
```

```
//*******************************************************************
void GetLoanAmt(float& loanAmount)
{
    cout << "Input loan amount. "
        << "A negative loan amount ends the processing."
        << endl;
    cin >> loanAmount;
}
```

```
//*******************************************************************
void GetRest(float& monthlyInterest, int& numberOfYears)
{
    GetInterest(monthlyInterest);
    cout << "Enter the number of years of the loan." << endl;
    cin >> numberOfYears;
}
```

```
//*******************************************************************
void GetInterest(float& monthlyInterest)
{
    float yearlyInterest; // Local variable
    cout << "Input interest rate. "
        << "An interest rate of less than 0.25 is assumed "
        << "to be decimal rather than a percent." << endl;
    cin >> yearlyInterest;
    if (yearlyInterest >= 0.25) // Assume percent entered
        yearlyInterest = yearlyInterest / 100.0;
    monthlyInterest = yearlyInterest / 12;
}
```

```
//*******************************************************************
void DeterminePayment(float loanAmount, float monthlyInterest,
    int numberOfPayments, float& payment)
```