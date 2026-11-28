# Program 6-28 (continued)

```
// Get the user's choice
cin >> letter;
// Validate the choice
while (letter != 'H' && letter != 'h'
    && letter != 'S' && letter != 's')
{
    cout << "Enter H or S: ";
    cin >> letter;
}
// Return the choice
return letter;
}
/********************************************************************
* overloaded function calcWeeklyPay *
* This function calculates and returns the gross weekly pay *
* of an hourly-wage employee. Parameters hours and payRate *
* hold the number of hours worked and the hourly pay rate. *
********************************************************************/
double calcWeeklyPay(int hours, double payRate)
{
    return hours * payRate;
}
/********************************************************************
* overloaded function calcWeeklyPay *
* This function calculates and returns the gross weekly pay *
* of a salaried employee. The parameter annSalary holds the *
* employee's annual salary. *
********************************************************************/
double calcWeeklyPay(double annSalary)
{
    return annSalary / 52.0;
}
```

# Program Output with Example Input Shown in Bold

Do you want to calculate the weekly pay of
(H) an hourly-wage employee, or
(S) a salaried employee? H[Enter]
How many hours were worked? 40[Enter]
What is the hourly pay rate? 18.50[Enter]
The gross weekly pay is $740.00

# Program Output with Other Example Data Shown in Bold

Do you want to calculate the weekly pay of
(H) an hourly-wage employee, or
(S) a salaried employee? S[Enter]
What is the annual salary? 48000.00[Enter]
The gross weekly pay is $923.08