# Program 11-4 (continued)

```
// Create the division and auxiliary offices
Budget divisions[N_DIVISIONS];
Aux auxOffices[N_DIVISIONS];
cout << "\nEnter the budget requests for the divisions and "
     << " (their auxiliary offices as prompted:\n";
for (int count = 0; count < N_DIVISIONS; count++)
{
   double bud;
   cout << "Division " << (count + 1) << ": ";
   cin >> bud;
   divisions[count].addBudget(bud);
   cout << "Division " << (count + 1) << "'s auxiliary office: ";
   cin >> bud;
   auxOffices[count].addBudget(bud);
}
// Print the budgets
cout << setprecision(2);
cout << showpoint << fixed;
cout << "\nHere are the division budget requests:\n";
for (int count = 0; count < N_DIVISIONS; count++)
{
   cout << "\tDivision: " << (count + 1) << "\t\t$";
   cout << setw(7);
   cout << divisions[count].getDivBudget() << endl;
   cout << "\tAuxiliary Office of Division " << (count+1);
   cout << "\t\t$";
   cout << auxOffices[count].getDivBudget() << endl;
}
// Print total requests
cout << "\nTotal Requests (including main office): $";
cout << Budget::getCorpBudget() << endl;
return 0;
}
```

# Program Output with Example Input Shown in Bold

Enter the main office's budget request: 100000[Enter]
Enter the budget requests for the divisions and
their auxiliary offices as prompted:
Division 1: 100000[Enter]
Division 1's auxiliary office: 500000[Enter]
Division 2: 200000[Enter]
Division 2's auxiliary office: 40000[Enter]
Division 3: 300000[Enter]
Division 3's auxiliary office: 70000[Enter]
Division 4: 400000[Enter]
Division 4's auxiliary office: 65000[Enter]
(program output continues)