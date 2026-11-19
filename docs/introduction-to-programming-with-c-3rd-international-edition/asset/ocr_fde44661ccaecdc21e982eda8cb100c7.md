```
// Find the number of one dollars
int numberOfOneDollars = remainingAmount / 100;
remainingAmount = remainingAmount % 100;
// Find the number of quarters in the remaining amount
int numberOfQuarters = remainingAmount / 25;
remainingAmount = remainingAmount % 25;
// Find the number of dimes in the remaining amount
int numberOfDimes = remainingAmount / 10;
remainingAmount = remainingAmount % 10;
// Find the number of nickels in the remaining amount
int numberOfNickels = remainingAmount / 5;
remainingAmount = remainingAmount % 5;
// Find the number of pennies in the remaining amount
int numberOfPennies = remainingAmount;
// Display results
cout << "Your amount " << amount << " consists of " << endl
     << "\t" << numberOfOneDollars << " dollars" << endl
     << "\t" << numberOfQuarters << " quarters" << endl
     << "\t" << numberOfDimes << " dimes" << endl
     << "\t" << numberOfNickels << " nickels" << endl
     << "\t" << numberOfPennies << " pennies" << endl;
return 0;
}
```

Enter an amount in double, for example 11.56: 11.56 [Enter]
Your amount 11.56 consists of
11 dollars
2 quarters
0 dimes
1 nickels
1 pennies

| Variables | Line# | 9 | 11 | 14 | 15 | 18 | 19 | 22 | 23 | 26 | 27 | 30 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| amount | | 11.56 | | | | | | | | | | |
| remainingAmount | | | 1156 | 56 | | 6 | | 6 | | | 1 | |
| numberOfOneDollars | | | | 11 | | | | | | | | |
| numberOfQuarters | | | | | | 2 | | | | | | |
| numberOfDimes | | | | | | | | 0 | | | | |
| numberOfNickels | | | | | | | | | | 1 | | |
| numberOfPennies | | | | | | | | | | | | 1 |

The variable `amount` stores the amount entered from the keyboard (lines 7-9). This variable should not be changed, because the amount has to be used at the end of the program to display the results. The program introduces the variable `remainingAmount` (line 11) to store the changing `remainingAmount`.