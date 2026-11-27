```
// Validate the menu selection.
while (choice < 1 || choice > 4)
{
    cout << "Please enter 1, 2, 3, or 4: ";
    cin >> choice;
}

if (choice != 4)
{
    // Get the number of months.
    cout << "For how many months? ";
    cin >> months;

    // Display the membership fees.
    switch (choice)
    {
        case 1: showFees(ADULT, months);
            break;
        case 2: showFees(CHILD, months);
            break;
        case 3: showFees(SENIOR, months);
    }
} while (choice != 4);

return 0;
}
//**************************************************************
// Definition of function showMenu which displays the menu. *
//**************************************************************

void showMenu()
{
    cout << "\n\t\tHealth Club Membership Menu\n\n";
    cout << "1. Standard Adult Membership\n";
    cout << "2. Child Membership\n";
    cout << "3. Senior Citizen Membership\n";
    cout << "4. Quit the Program\n\n";
    cout << "Enter your choice: ";
}
//**************************************************************
// Definition of function showFees. The memberRate parameter holds *
// the monthly membership rate and the months parameter holds the *
// number of months. The function displays the total charges. *
//**************************************************************

void showFees(double memberRate, int months)
{
    cout << "The total charges are $"
        << (memberRate * months) << endl;
}
```