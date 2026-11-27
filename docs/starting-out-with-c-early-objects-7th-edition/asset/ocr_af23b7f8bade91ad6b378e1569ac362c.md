```
// Validate and process the menu choice
if (choice >= 1 && choice <= 3)
{
    // Set the monthly membership rate.
    switch (choice)
    {
        case 1: rate = ADULT_RATE;
        break;
        case 2: rate = CHILD_RATE;
        break;
        case 3: rate = SENIOR_RATE;
        break;
    }
    // Display the monthly charges.
    cout << fixed << showpoint << setprecision(2);
    cout << "The total charges are $ "
         << charges << endl;
}
else if (choice == 4)
{
    cout << "The valid choices are 1 through 4.\n";
    cout << "Run the program again and select one of these.\n";
}
return 0;
}
```

# Program Output with Example Input Shown in Bold

Health Club Membership Menu

+   1. Standard Adult Membership
+   2. Child Membership
+   3. Senior Citizen Membership
+   4. Quit the Program

Enter your choice: 2[Enter]
For how many months? 4[Enter]
The total charges are $120.00

# Checkpoint

4.34 Explain why you cannot convert the following if/else if statement into a switch statement.

```
if (score == 100)
    grade = 'A';
else if (score >= 90)
    grade = 'B';
else if (score >= 80)
    grade = 'C';
```