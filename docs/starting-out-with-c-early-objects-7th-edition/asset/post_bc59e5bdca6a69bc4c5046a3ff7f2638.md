
| Month | Interest | Principal | Balance |
|---|---|---|---|
| 1 | 12.50 | 280.50 | 1871.94 |
| 2 | 11.40 | 282.10 | 1589.84 |
| 3 | 9.29 | 284.21 | 1305.63 |
| 4 | 7.20 | 286.30 | 1019.34 |
| 5 | 4.27 | 288.44 | 730.90 |
| 6 | 2.12 | 288.55 | 0.00 |

## Calculations

The credit union uses the following formula to calculate the monthly payment of a loan:

Payment = [Loan * Rate/12] / [1 - (1 + Rate/12)^-Term]

where:

- Loan = the amount of the loan
- Rate = the annual interest rate
- Term = (1 + Rate/12)^Years*12

## Variables

Table 5-3 lists the variables needed in the program.

### Table 5-3 Variables Used in the Central Mountain Credit Union Case Study

| Variable | Description |
|---|---|
| loan | A double. Holds the loan amount. |
| rate | A double. Holds the annual interest rate. |
| monthlyinterestrate | A double. Holds the monthly interest rate. |
| years | A double. Holds the number of years of the loan. |
| balance | A double. Holds the remaining balance to be paid. |
| term | A double. Used in the monthly payment calculation. |
| payment | A double. Holds the monthly payment amount. |
| numpayments | An int. Holds the total number of payments. |
| months | An int. Loop control variable that holds the current payment number. |
| counter | A double. Holds the monthly interest amount. |
| principal | A double. Holds the amount of the monthly payment that pays down the loan. |

## Program Design

Figure 5-8 shows a hierarchy chart for the program.

### Figure 5-8

![](img/c9f24889fd2f47832bbfd58a740f2229_494_0.png)

## Detailed Pseudocode (including actual variable names and needed calculations)

```
Input loan, rate, years
monthlyPayments = years * 12.0
monthlyRate = rate / 12.0
balance = loan
payment = ( loan * monthlyRate ) / ( 1 - ( 1 + monthlyRate ) ** ( - monthlyPayments ) )
Display payment
print table header with column headings
balance = loan // Remaining balance starts out as full loan amount.
For each month of the loan
    monthlyInterest = balance * monthlyRate // Calculate interest: First
    // month's interest is on full loan.
    principal = payment - monthlyInterest // Rest of payment goes to principal
    else
    principal = balance // If it's the last month so
    payment = balance + monthlyInterest // pay off exact final balance
    End If
    balance = balance - principal // Only principal reduces the
    // balance, not the whole payment
    Display month, monthlyInterest, principal, balance
End of loop
```

## The Program

The next step, after the pseudocode has been checked for logic errors, is to expand the pseudocode into the final program. This is shown in Program 5-18.

## Program 5-18

```cpp
// This program produces a loan amortization table for the
// Central Mountain Credit Union.

#include <iostream>
#include <iomanip>
#include <cmath>
using namespace std;

int main()
{
    double loan, // Loan amount
        rate, // Annual interest rate
        monthlyrate, // Monthly interest rate
        years, // Years of loan
        n, // Number of years
        term, // Used to calculate payment
        payment; // Monthly payment
    int numpayments; // Number of payments

    // Get loan information:
    cout << "Loan amount: $";
    cin >> loan;
    cout << "Annual interest rate (entered as a decimal): ";
    cin >> rate;
    cout << "Number of years: ";
    cin >> years;

    // Calculate monthly payment
    numpayments = static_cast<int>(12 * years);
    monthlyrate = rate / 12.0;
    term = pow(1 + monthlyrate, numpayments);
    payment = (loan * monthlyrate * term) / (term - 1.0);
```
```

```
32 // Display monthly payment.
33 cout << "Monthly payment: $" << payment << endl;
34
36 // Display report header.
37 cout << endl;
38 cout << setw(7) << "Month" << setw(13) << "Interest" << setw(13) << "Balance" << endl;
39 cout << setw(7) << "-----" << setw(13) << "--------" << setw(13) << "-------" << endl;
40 cout << setw(7) << 0 << setw(13) << "$0.00" << setw(13) << loan << endl;
41 cout << "-----" << setw(13) << "--------" << setw(13) << "-------" << endl;
42 balance = loan; // Remaining balance starts out as full loan amount
43
44 // Produce a listing for each month
45 for (int month = 1; month <= numpayments; month++)
46 {
47 double monthlyInterest,
48 principal;
49 // Amount of payment that pays interest
50 // Amount of payment that lowers the balance
51 // Calculate amount paid for this month's interest and principal
52 monthlyInterest = balance * monthlyrate;
53 if (month < numpayments) // If not the final month
54 {
55 principal = payment - monthlyInterest; // Rest of payment goes
56 // to principal
57 }
58 else // It's the last month so
59 {
60 principal = balance; // Pay off final balance
61 payment = balance + monthlyInterest;
```
```

```
    // Calculate new loan balance
    // principal reduces the
    balance = balance - principal;
    // balance, not the whole payment
    // single payment

    // Display month, interest, principal, and balance
    cout << setw(7) << month << setw(13) << monthlyInterest
         << setw(13) << principal << setw(13) << balance << endl;
}
return 0;
```
```

## Program Output with Example Input Shown in Bold

Loan amount: 12000(Enter)
Annual interest rate: 0.1(Enter)
Years of loan: 3(Enter)
Monthly payment: $100.00

| Month | Interest | Principal | Balance |
| :--- | :--- | :--- | :--- |
| 1 | 8.00 | 56.33 | 11043.67 |
| 2 | 8.28 | 91.75 | 10951.92 |
| 3 | 8.71 | 91.29 | 10860.63 |
| 4 | 8.15 | 91.85 | 10768.78 |
| 5 | 5.69 | 99.31 | 1111.65 |
| 6 | 4.74 | 95.26 | 611.39 |
| 7 | 4.58 | 95.42 | 515.97 |
| 8 | 3.41 | 100.59 | 415.38 |
| 9 | 2.76 | 102.24 | 313.14 |
| 10 | 2.06 | 102.94 | 210.20 |
| 11 | 1.08 | 103.92 | 101.28 |
| 12 | 0.49 | 103.49 | 0.00 |

NOTE: You might have noticed in the output that for common months, such as months 5 and 6, the interest amount plus the principal amount does not add up to the monthly payment amount. Also, for some months, the previous balance minus the principal paid does not exactly equal the new balance. These problems are due to round-off error, which occurs because a computer stores values internally with limited precision, and the precision of the value it displays may differ. Do not worry about this for now. You will learn later how to deal with this.

## Testing the Program

Testing the program has been left as an exercise for you to do. Use what you learned in Section 5.14 about developing good test cases to develop a set of cases you can use to test Program 5-18. The program runs correctly except for one special case, when it fails. The program design failed to take into account one possibility, and this causes it to behave differently than it handles other data. Try to come up with input data for a test case that reveals the error. Then, once you have identified the problem, see if you can revise the program to fix it. A corrected version of Program 5-18 can be found on the student CD in the folder of the Chapter 5 programs folder on the student CD.

## Lightning Lanes Case Study

The following additional case study, which contains applications of material introduced in Chapter 5, can be found on the student CD.

On Tuesday afternoons, Lightning Lanes Bowling Alley runs a special class to teach children to bowl. Each lane has an instructor who works with a team of four student bowlers and instructs them as they bowl three lines (i.e., games). The management of Lightning Lanes has asked you to develop a program that will report each student's average score, whether they improved over the course of the three weeks, and the average score for all students who bowled the previous week. In this way, the students can see how much they are improving. The program will use looping structures and data validation techniques learned in Chapter 5.

## 5.16 Tying It All Together: What a Colorful World

In Chapter 5's Tying It All Together section we'll take a look at how to use the looping constructs
