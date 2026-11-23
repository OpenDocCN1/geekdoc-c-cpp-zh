```
cout << "(4) List all employees" << endl;
cout << "(5) List all current employees" << endl;
cout << "(6) List all previous employees" << endl;
cout << "(0) Quit" << endl;
cout << endl;
cout << "---> ";
cin >> selection;
return selection;
}
```

Code snippet from EmployeeDBUserInterface.cpp

The doHire() function gets the new employee's name from the user and tells the database to add the employee. It handles errors somewhat gracefully by outputting a message and continuing.

```
void doHire(Database& inDB)
{
    string firstName;
    string lastName;
    cout << "First name? ";
    cin >> firstName;
    cout << "Last name? ";
    cin >> lastName;
    try {
        inDB.addEmployee(firstName, lastName);
    } catch (const std::exception&) {
        cerr << "Unable to add new employee!" << endl;
    }
}
```

Code snippet from EmployeeDBUserInterface.cpp

doFire() and doPromote() both ask the database for an employee by their employee number and then use the public methods of the Employee object to make changes.

```
void doFire(Database& inDB)
{
    int employeeNumber;
    cout << "Employee number? ";
    cin >> employeeNumber;
    try {
        Employee& emp = inDB.getEmployee(employeeNumber);
        emp.fire();
        cout << "Employee " << employeeNumber << " terminated." << endl;
    } catch (const std::exception&) {
        cerr << "Unable to terminate employee!" << endl;
    }
}
void doPromote(Database& inDB)
{
    int employeeNumber;
    int raiseAmount;
```