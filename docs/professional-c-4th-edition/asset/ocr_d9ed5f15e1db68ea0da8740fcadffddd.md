```
```cpp
break;
default:
    cerr << "Unknown command. " << endl;
    break;
}
return 0;
}
```
```

The `displayMenu()` function outputs the menu and gets input from the user. One important note is that this code assumes that the user will "play nice" and type a number when a number is requested. When you read about I/O in Chapter 13, you will learn how to protect against bad input.

```
```cpp
int displayMenu()
{
    int selection;
    cout << endl;
    cout << "--- Employee Database ---" << endl;
    cout << "1) Hire a new employee" << endl;
    cout << "2) Fire an employee" << endl;
    cout << "3) Promote an employee" << endl;
    cout << "4) List all employees" << endl;
    cout << "5) List all current employees" << endl;
    cout << "6) List all former employees" << endl;
    cout << "0) Quit" << endl;
    cout << endl;
    cout << "---->";
    cin >> selection;
    return selection;
}
```
```

The `doHire()` function gets the new employee's name from the user and tells the database to add the employee.

```
```cpp
void doHire(Database& db)
{
    string firstName;
    string lastName;

    cout << "First name? ";
    cin >> firstName;
    cout << "Last name? ";
    cin >> lastName;

    db.addEmployee(firstName, lastName);
}
```
```