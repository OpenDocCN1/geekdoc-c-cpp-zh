# Problem-Solving Case Study

```
int main()
{ // Local variables
    float monthlyInterest; // Monthly interest rate
    int numberOfPayments; // Total number of payments
    float payment; // Monthly payment

    // Calculate values
    monthlyInterest = YEARLY_INTEREST / 12;
    numberOfPayments = NUMBER_OF_YEARS * 12;
    payment = (LOAN_AMOUNT * pow(1 + monthlyInterest, numberOfPayments)
    * monthlyInterest) /
    (pow(1 + monthlyInterest, numberOfPayments) - 1 );

    // Output results
    cout << fixed << setprecision(2) << "For a loan amount of "
    << LOAN_AMOUNT << " with an interest rate of "
    << YEARLY_INTEREST << " and a " << NUMBER_OF_YEARS
    << " year mortgage." << endl;
    cout << "Your monthly payments are $" << payment
    << "." << endl;
    return 0;
}
```

# Output:

![](bbox=[0.165, 0.545, 0.935, 0.635])

Something looks strange about the output. The interest should be 0.0524, not 0.05. The decision to use a precision of 2 was correct for dollars and cents, but not for interest rates, which are rarely whole percentages. You are asked to make this correction in Case Study Follow-Up Exercise 1.