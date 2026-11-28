# Program 11-2 (continued)

```
// Display the budget request for each division
cout << setprecision(2);
cout << showpoint << fixed;
cout << "\nHere are the division budget requests:\n";
for (int count = 0; count < N_DIVISIONS; count++)
{
    cout << "Division " << (count + 1) << "\t$ ";
    cout << divisions[count].getDivBudget() << endl;
}
// Display the total budget request
cout << "Total Budget Requests:\t$ ";
cout << divisions[0].getCorpBudget() << endl;
return 0;
}
```

# Program Output with Example Input Shown in Bold

```
Enter the budget request for division 1: 102000[Enter]
Enter the budget request for division 2: 201000[Enter]
Enter the budget request for division 3: 570000[Enter]
Enter the budget request for division 4: 100100[Enter]
Here are the division budget requests:
Division 1	$ 102000.00
Division 2	$ 201000.00
Division 3	$ 570000.00
Division 4	$ 100100.00
Total Budget Requests:	$ 973100.00
```

> NOTE: Static member variables furnish a good example of the distinction between C++ declarations and C++ definitions. A declaration provides information about the existence and type of a variable or function. A definition provides all the information contained in a declaration, and in addition, causes memory to be allocated for the variable or function being defined. Static member variables must be declared inside the class and defined outside of it.

In general, we can divide the member variables and functions of a class into two groups: instance members and static members. An instance member is one whose use must be associated with a particular instance of the class. In particular, an instance variable of a class must be accessed through a specific instance of its class, and an instance member function must be called through a specific instance of its class.

In contrast, the use of a static member variable, or the call of a static member function, does not need to be associated with any instance. Only the class of the static member needs to be specified.

# Static Member Functions

A member function of a class can be declared static by prefixing its declaration with the key word static. Here is the general form:

```
static <return type><function name>(<parameter list>)
```