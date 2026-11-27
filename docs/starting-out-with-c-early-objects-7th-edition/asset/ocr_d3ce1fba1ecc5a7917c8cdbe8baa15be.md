```
* then called. *
void makeDeposit(account account)
{
    double dollars;
    cout << "Enter the amount of the deposit: ";
    cin >> dollars;
    account.makeDeposit(dollars);
}

* This function accepts a reference to an Account object. *
* It displays a menu and gets the user's selection. *
* The selection is returned as an int. *
void withdraw(account &account)
{
    double dollars;
    cout << "Enter the amount of the withdrawal: ";
    cin >> dollars;
    if (account.withdraw(dollars))
        cout << "ERROR: withdrawal amount too large.\n";
}
```

# Program Output with Example Input Shown in Bold

+   Note
+   1) Display the balance.
+   2) Display the number of transactions
+   3) Display the interest earned for this period
+   4) Make a deposit