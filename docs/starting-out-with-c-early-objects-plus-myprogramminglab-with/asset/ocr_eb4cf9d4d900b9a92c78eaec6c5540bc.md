# Program 5-25 (continued)

```
// Display report header
cout << endl;
cout << setw(5) << "Month" << setw(10) << "Interest";
cout << setw(10) << "Principal" << setw(9) << "Balance" << endl;
cout << "-----------------------------------------\n";
balance = loan; // Remaining balance starts out as full loan amount
// Produce a listing for each month
for (int month = 1; month <= numPayments; month++)
{
   double moInterest, // Amount of pmt that pays interest
          principal; // Amount of pmt that lowers the balance
   // Calculate amount paid for this month's interest and principal
   moInterest = moInterestRate * balance; // Calculate interest first
   if (month != numPayments) // If not the final month
      principal = payment - moInterest; // Rest of pmt goes
   // to principal
   else // It's the last month so
   { // pay exact final balance
      principal = balance;
      payment = balance + moInterest;
   }
   // Calculate new loan balance
   balance -= principal; // Only principal reduces the
   // balance, not the whole pmt
   // Display this month's payment figures
   cout << setw(4) << month << setw(10) << moInterest;
   cout << setw(10) << principal << setw(10) << balance << endl;
}
return 0;
}
```

# Program Output with Example Input Shown in Bold

Loan amount: $1200[Enter]
Annual interest rate (entered as a decimal): .08[Enter]
Years of loan: 1[Enter]
Monthly payment: $104.39

| Month | Interest | Principal | Balance |
|---|---|---|---|
| 1 | 8.00 | 96.39 | 1103.61 |
| 2 | 7.36 | 97.03 | 1006.59 |
| 3 | 6.71 | 97.68 | 908.91 |
| 4 | 6.06 | 98.33 | 810.58 |
| 5 | 5.40 | 98.98 | 711.60 |
| 6 | 4.74 | 99.64 | 611.96 |
| 7 | 4.08 | 100.31 | 511.65 |
| 8 | 3.41 | 100.98 | 410.68 |
| 9 | 2.74 | 101.65 | 309.03 |
| 10 | 2.06 | 102.33 | 206.70 |
| 11 | 1.38 | 103.01 | 103.69 |
| 12 | 0.69 | 103.69 | 0.00 |