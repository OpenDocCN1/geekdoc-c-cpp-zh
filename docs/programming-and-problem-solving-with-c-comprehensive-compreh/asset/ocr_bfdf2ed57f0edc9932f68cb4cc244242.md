```
```cpp
// LoanPayment program
// This program determines the monthly payments on a loan given
// the loan amount, the yearly interest rate, and the number of
// months (payments).
// The process repeats until a negative loan amount is entered.
//******************************************************************
#include <cmath>
#include <iostream>
#include <iomanip>
using namespace std;
int main()
{
    // Input variables
    float loanAmount;
    float yearlyInterest;
    int numberOfYears;
    // Local variables
    float monthlyInterest;
    int numberOfPayments;
    float payment;
    // Prompts
    cout << "Input loan amount, interest rate, and number of years."
    cout << "An interest rate of less than 0.25 is assumed to be "
    << endl;
```
```

```
```cpp
cout << "a decimal rather than a percent." << endl;
cout << "A negative loan amount ends the program." << endl;
cin >> loanAmount;
}
return 0;
}
```
```

This program looks long and complicated, more so than it actually is. In Chapter 8, we cover a way to make the code look much cleaner and simpler. Here is sample output from the program: