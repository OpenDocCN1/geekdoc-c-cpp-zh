
Try running the program using the four test cases shown in Table 5-2. The program contains five logic errors. However, if it is run with just these four test cases, none of the errors will be revealed. The test data is not designed carefully enough to catch them. Tests 1, 2, and 3 are really just three versions of the same test. They all simply check that the program can compute a correct average for a single student where the result has no decimal digits. The final test checks that the program can catch a single invalid value that is too small or too big, but does not check what will happen if a second invalid value is entered for the same input. Table 5-3 contains a better set of tests and illustrates some of the kinds of things you should check for when you test a program. These tests will reveal all five of the program's errors.

## Table 5-3 Modified Test Plans for Program 5-24

| Test | Name | Score 1 | Score 2 | Purpose | Expected Outcome |
|---|---|---|---|---|---|
| 1 | Mary | 80 | 80 | Program correctly handles both even results and ones with decimal values. Program can loop to handle multiple students. Program ends when Q is entered for the name. | 80.0 |
| | Bill | 70 | 80 | | 75.0 |
| | Tom | 80 | 91 | | 85.5 |
| | Q | | | | program ends |
| 2 | Sam | -1 then 1 | 101 then 99 | Program correctly handles invalid scores, even when more than one bad score is entered in a row. Program catches bad inputs immediately outside the valid range (e.g., -1 & 101). Program ends when q is entered for the name. | 50.0 |
| | Ted | -1 then -2 then 1 | 200 then 500 then 99 | | 50.0 |
| | q | | | | program ends |
| 3 | Bob | 0 | 100 | Program allows values at extreme ends of the valid range. | 50.0 |
| | q | | | | program ends |

Rerun Program 5-24 using the test cases from Table 5-3 and examine the incorrect output to identify the errors. Then see if you can fix them. Do not rewrite the program. Just make the smallest changes necessary to correct the errors. Now test the program again using the test cases in Table 5-3. Continue making corrections and retesting until the program successfully passes all three of these test cases. A correct solution can be found on the book's companion website in the pr5-24B.cpp file of the Chapter 5 programs folder.

## 5.14 Central Mountain Credit Union Case Study

The manager of the Central Mountain Credit Union has asked you to write a loan amortization program that his loan officers can run on their laptops. Here is what it should do.

### Problem Statement

When given the loan amount, annual interest rate, and number of years of a loan, the program must determine and display the monthly payment amount. It must then create and display an amortization table that lists the following information for each month of the loan:

- payment number
- amount of that month’s payment that was applied to interest
- amount of that month’s payment that was applied to principal
- balance after that payment.

The following report may be used as a model. It shows all the required information on a $2000 loan at 7.5% annual interest for .5 years (i.e., 6 months).

```
Monthly payment: $340.66
```

| Month | Interest | Principal | Balance |
|---|---|---|---|
| 1 | 12.50 | 328.16 | 1671.84 |
| 2 | 10.45 | 330.21 | 1341.62 |
| 3 | 8.39 | 332.28 | 1009.34 |
| 4 | 6.31 | 334.35 | 674.99 |
| 5 | 4.22 | 336.44 | 338.55 |
| 6 | 2.12 | 338.55 | 0.00 |

### Calculations

The credit union uses the following formula to calculate the monthly payment of a loan:

```
Payment = \frac{Loan * Rate/12 * Term}{Term - 1}
```

where:

- Loan = the amount of the loan
- Rate = the annual interest rate
- Term = (1+ Rate/12)^Years*12

### Variables

Table 5-4 lists the variables needed in the program.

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

### Program Design

Figure 5-19 shows a hierarchy chart for the program.

### Figure 5-19

![](img/34e6087a6b084e502c9233c5b61bc3ee_332_0.png)

### Detailed Pseudocode (including actual variable names and needed calculations)

```
Input loan, rate, years
numPayments = years * 12.0
moInterestRate = rate / 12.0
term = (1 + moInterestRate)numPayments
payment = (loan * moInterestRate * term) / (term - 1.0)
Display payment
Display a report header with column headings
balance = loan    // Remaining balance starts out as full loan amount
For each month of the loan
    moInterest = moInterestRate * balance // Calculate interest first
    If it's not the final month
        principal = payment - moInterest // Rest of pmt goes to principal
    Else
        principal = balance // It's the last month so
        payment = balance + moInterest // pay off exact final balance
    End If
    balance = balance - principal // Only principal reduces the balance
    Display month, moInterest, principal, balance
End of loop
```

### The Program

The next step, after the pseudocode has been checked for logic errors, is to expand the pseudocode into the final program. This is shown in Program 5-25.

### Program 5-25

```
// This program produces a loan amortization table
// for the Central Mountain Credit Union.
#include <iostream>
#include <iomanip>
#include <cmath> // Needed for the pow function
using namespace std;

int main()
{
   double loan,       // Loan amount
          rate,       // Annual interest rate
          moInterestRate, // Monthly interest rate
          years,      // Years of loan
          balance,    // Monthly balance
          term,       // Used to calculate payment
          payment;    // Monthly payment
   int   numPayments; // Number of payments

   // Get loan information
   cout << "Loan amount: $";
   cin >> loan;
   cout << "Annual interest rate (entered as a decimal): ";
   cin >> rate;
   cout << "Years of loan: ";
   cin >> years;

   // Calculate monthly payment
   numPayments = static_cast<int>(12 * years);
   moInterestRate = rate / 12.0;
   term = pow((1 + moInterestRate), numPayments);
   payment = (loan * moInterestRate * term) / (term - 1.0);

   // Display monthly payment
   cout << fixed << showpoint << setprecision(2);
   cout << "Monthly payment: $" << payment << endl;
```

### Program 5-25 (continued)

```
// Display report header
cout << endl;
cout << setw(5) << "Month" << setw(10) << "Interest";
cout << setw(10) << "Principal" << setw(9) << "Balance" << endl;
cout << "-------------------------------------\n";
balance = loan; // Remaining balance starts out as full loan amount
// Produce a listing for each month
for (int month = 1; month <= numPayments; month++)
{
    double moInterest, // Amount of pmt that pays interest
           principal; // Amount of pmt that lowers the balance
    // Calculate amount paid for this month's interest and principal
    moInterest = moInterestRate * balance; // Calculate interest first
    if (month != numPayments) // If not the final month
        principal = payment - moInterest; // rest of pmt goes
        // to principal
    else
    { principal = balance; // It's the last month so
        payment = balance + moInterest; // pay exact final balance
    }
    // Calculate new loan balance // Only principal reduces the
    balance -= principal; // balance, not the whole pmt
    // Display this month's payment figures
    cout << setw(4) << month << setw(10) << moInterest;
    cout << setw(10) << principal << setw(10) << balance << endl;
}
return 0;
}
```

### Program Output with Example Input Shown in Bold

```
Loan amount: $1200[Enter]
Annual interest rate (entered as a decimal): .08[Enter]
Years of loan: 1[Enter]
Monthly payment: $104.39
Month   Interest Principal Balance
-------------------------------------
1       8.00     96.39     1103.61
2       7.36     97.03     1006.59
3       6.71     97.68     908.91
4       6.06     98.33     810.58
5       5.40     98.98     711.60
6       4.74     99.64     611.96
7       4.08     100.31    511.65
8       3.41     100.98    410.68
9       2.74     101.65    309.03
10      2.06     102.33    206.70
11      1.38     103.01    103.69
12      0.69     103.69    0.00
```
