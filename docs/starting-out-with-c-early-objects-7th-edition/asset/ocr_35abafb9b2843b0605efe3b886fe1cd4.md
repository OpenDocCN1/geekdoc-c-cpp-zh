```
32 // Display monthly payment.
33 cout << "Monthly payment: $" << payment << endl;
34
35 cout << "Monthly payment: $" << payment << endl;
36 // Display report header.
37 cout << endl;
38 cout << setw(7) << "Month" << setw(13) << "Interest" << setw(13) << "Balance" << endl;
39 cout << setw(7) << "-----" << setw(13) << "--------" << setw(13) << "-------" << endl;
40 cout << setw(7) << 0 << setw(13) << "$0.00" << setw(13) << loan << endl;
41 cout << "-----" ...
42 balance = loan; // Remaining balance starts out as full loan amount
43
44 // Produce a listing for each month
45 for (int month = 1; month <= numPayments; month++)
46 {
47 double monthlyInterest,
48 principal;
49 // Amount of get that pays interest
50 // Amount of get that lowers the balance
51 // Calculate amount paid for this month's interest and principal
52 monthlyInterest = balance * monthlyInterestRate;
53 if (month < numPayments) // If not the final month
54 {
55 principal = payment - monthlyInterest; // Rest of get goes
56 // to principal
57 }
58 else // It's the last month so
59 {
60 principal = balance; // Pay off final balance
61 payment = balance + monthlyInterest;
```