```
// Get the starting account information.
printf("Enter your starting balance.\n");
scanf("%lf", &balance);
printf("What is the interest rate it accrues, as a percent?\n");
scanf("%lf", &perc);

// Read in the user's choice.
printf("\n");
menu();
scanf("%d", &ans);

// Continue until the user wants to quit.
while (ans != QUIT) {
    // Execute the appropriate choice.
    if (ans == DEPOSIT)
        deposit(&balance);
    else if (ans == WITHDRAW)
        withdraw(&balance);
    else if (ans == GETBAL)
        printf("Your current balance is $%.2f.\n", balance);
    else if (ans == INTEREST)
        accrue_interest(&balance, perc);
    // Print out a message for invalid selections.
    else if (ans != QUIT)
        printf("Invalid menu choice, please try again.\n");

    // Read in the user's next choice.
    printf("\n");
    menu();
    scanf("%d", &ans);
}
return 0;

// Pre-condition: ptrBal is pointing to a variable storing an amount
// of money rate is a percentage representing the rate
// of return for the account for a single year.
// Post-condition: the variable ptrBal points to will be changed to
// reflect the accruing interest for one year,
// according to rate.
void accrue_interest(double *ptrBal, double rate) {
    *ptrBal = *ptrBal*(1 + rate/100.0);
}

// Pre-condition: acct_bal is the current bank balance.
// Post-condition: The bank balance will be adjusted according
```