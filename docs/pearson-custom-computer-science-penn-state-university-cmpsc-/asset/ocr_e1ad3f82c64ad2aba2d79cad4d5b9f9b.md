Let's look at an example. Suppose you earn $6,000 per month and you are allowed to contribute a portion of your gross monthly pay to a retirement plan. You want to determine the amount of your pay that will go into the plan if you contribute 5 percent, 7 percent, or 10 percent of your gross wages. To make this determination you write the program shown in Program 22.

# Program 22

```
// This program calculates the amount of pay that
// will be contributed to a retirement plan if 5%,
// 7%, or 10% of monthly pay is withheld.
#include <iostream>
using namespace std;

int main()
{
   // Variables to hold the monthly pay and the
   // amount of contribution.
   double monthlyPay = 6000.0, contribution;

   // Calculate and display a 5% contribution.
   contribution = monthlyPay * 0.05;
   cout << "5 percent is $" << contribution
        << " per month.\n";

   // Calculate and display a 7% contribution.
   contribution = monthlyPay * 0.07;
   cout << "7 percent is $" << contribution
        << " per month.\n";

   // Calculate and display a 10% contribution.
   contribution = monthlyPay * 0.1;
   cout << "10 percent is $" << contribution
        << " per month.\n";
   return 0;
}
```

# Program Output

```
5 percent is $300 per month.
7 percent is $420 per month.
10 percent is $600 per month.
```

Line 11 defines two variables: monthlyPay and contribution. The monthlyPay variable, which is initialized with the value 6000.0, holds the amount of your monthly pay. The contribution variable will hold the amount of a contribution to the retirement plan.

The statements in lines 14 through 16 calculate and display 5 percent of the monthly pay. The calculation is done in line 14, where the monthlypay variable is multiplied by 0.05. The result is assigned to the contribution variable, which is then displayed in line 15.

Similar steps are taken in Lines 18 through 21, which calculate and display 7 percent of the monthly pay, and lines 24 through 26, which calculate and display 10 percent of the monthly pay.