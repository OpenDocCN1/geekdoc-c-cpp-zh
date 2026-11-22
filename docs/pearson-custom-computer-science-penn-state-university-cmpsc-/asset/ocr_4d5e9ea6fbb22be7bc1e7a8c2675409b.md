# Program 18 (continued)

```
cin >> months;
charges = months * CHILD;
cout << "The total charges are $" << charges << endl;
}
else if (choice == SENIOR_CHOICE)
{
    cout << "For how many months? ";
    cin >> months;
    charges = months * SENIOR;
    cout << "The total charges are $" << charges << endl;
}
else if (choice == QUIT_CHOICE)
{
    cout << "Program ending.\n";
}
else
{
    cout << "The valid choices are 1 through 4. Run the\n"
    << "program again and select one of those.\n";
}
return 0;
}
```

# Program Output with Example Input Shown in Bold

Health Club Membership Menu
1. Standard Adult Membership
2. Child Membership
3. Senior Citizen Membership
4. Quit the Program
Enter your choice: 3 [Enter]
For how many months? 6 [Enter]
The total charges are $180.00

# Let's take a closer look at the program:

+   - Lines 10-12 define the following variables:
+       - The choice variable will hold the user's menu choice.
+       - The months variable will hold the number of months of health club membership.
+       - The charges variable will hold the total charges.
+   - Lines 15-17 define named constants for the monthly membership rates for adult, senior citizen, and child memberships.
+   - Lines 20-23 define named constants for the menu choices.
+   - Lines 26-32 display the menu and get the user's choice.
+   - Line 35 sets the numeric output formatting for floating point numbers.
+   - Lines 38-67 is an if/else if statement that determines the user's menu choice in the following manner:
+       - If the user selected 1 from the menu (adult membership), the statements in lines 40-43 are executed.