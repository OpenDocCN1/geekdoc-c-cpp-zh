# Program 14-3 (continued)

```
// Get the main office's budget request.
// Note that no instances of the Budget class have been defined.
cout << "Enter the main office's budget request: ";
cin >> mainOfficeRequest;
Budget::mainOffice(mainOfficeRequest);

Budget divisions[NUM_DIVISIONS]; // An array of Budget objects.

// Get the budget requests for each division.
// (for count = 0; count < NUM_DIVISIONS; count++)
{
    double budgetAmount;
    cout << "Enter the budget request for division ";
    cout << (count + 1) << ": ";
    cin >> budgetAmount;
    divisions[count].addBudget(budgetAmount);
}

// Display the budget requests and the corporate budget.
cout << fixed << showpoint << setprecision(2);
cout << "\nHere are the division budget requests:\n";
for (count = 0; count < NUM_DIVISIONS; count++)
{
    cout << "\nDivision " << (count + 1) << " << "\t$";
    cout << divisions[count].getDivisionBudget() << endl;
}
cout << "\n\tTotal Budget Requests:\t$ ";
cout << divisions[0].getCorpBudget() << endl;

return 0;
}
```

# Program Output with Example Input Shown in Bold

Enter the main office's budget request: 100000 [Enter]
Enter the budget request for division 1: 100000 [Enter]
Enter the budget request for division 2: 200000 [Enter]
Enter the budget request for division 3: 300000 [Enter]
Enter the budget request for division 4: 400000 [Enter]

Here are the division budget requests:
Division 1 $ 100000.00
Division 2 $ 200000.00
Division 3 $ 300000.00
Division 4 $ 400000.00
Total Requests (including main office): $ 1100000.00

Notice in line 17 the statement that calls the static function mainOffice:

```
Budget::mainOffice(amount);
```

Calls to static member functions do not use the regular notation of connecting the function name to an object name with the dot operator. Instead, static member functions are called by connecting the function name to the class name with the scope resolution operator.