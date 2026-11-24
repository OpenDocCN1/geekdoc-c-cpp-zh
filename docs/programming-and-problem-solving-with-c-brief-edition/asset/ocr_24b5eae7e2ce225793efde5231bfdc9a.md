```
// Local variables
float monthlyInterest;
int numberOfPayments;
float payment;

// Prompts
cout << "Enter loan amount, interest rate, and number of years."
     << endl;
cout << "An interest rate of less than 0.25 is assumed to be "
     << endl;
cout << "a decimal rather than a percent." << endl;

// Read values
cin >> loanAmount >> yearlyInterest >> numberOfYears;

// Calculate values
if (yearlyInterest > 0.25) // Assume percent entered
    yearlyInterest = yearlyInterest / 100.0;
monthlyInterest = yearlyInterest / 12;
numberOfPayments = numberOfYears * 12;
payment = (loanAmount * pow(1 + monthlyInterest, numberOfPayments)
         * monthlyInterest) /
         (pow(1 + monthlyInterest, numberOfPayments) - 1);

// Output results
cout << fixed << "Loan amount: " << setprecision(2)
     << loanAmount << endl << "Interest rate: "
     << setprecision(4) << yearlyInterest * 100.0 << " %" << endl
     << "Number of years: " << numberOfYears << endl;
cout << fixed
     << "Monthly payment: " << setprecision(2) << payment << endl;

return 0;
}
```

Here is the output from two runs of the application, one with data entered as a percentage and one with data entered as a decimal:

![](bbox=[0.05, 0.74, 0.85, 0.91])