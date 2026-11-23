The display() method uses the console output stream to display information about the current employee. Because this code is part of the `Employee` class, it *could* access data members, such as `mSalary`, directly instead of using the `getSalary()` accessor. However, it is considered good style to make use of accessors when they exist, even within the class.

```
void Employee::display() const
{
    cout << "Employee: " << getLastName() << ", " << getFirstName() << endl;
    cout << "-------------------------------------" << endl;
    cout << "(hired ? "Current Employee" : "Former Employee") << endl;
    cout << "Employee Number: " << getEmployeeNumber() << endl;
    cout << "Salary: $" << getSalary() << endl;
    cout << endl;
}
```

Code snippet from EmployeeDB/Employee.cpp

A number of accessors and setters perform the task of getting and setting values. Even though these methods seem trivial, it’s better to have trivial accessors and setters than to make your data members public. In the future, you may want to perform bounds checking in the `setSalary()` method, for example.

```
// Accessors and setters
void Employee::setFirstName(string inFirstName)
{
    mFirstName = inFirstName;
}
string Employee::getFirstName() const
{
    return mFirstName;
}
// ... other accessors and setters omitted for brevity
}
```

Code snippet from EmployeeDB/Employee.cpp

# EmployeeTest.cpp

As you write individual classes, it is often useful to test them in isolation. The following code includes a `main()` function that performs some simple operations using the `Employee` class. Once you are confident that the `Employee` class works, you should remove or comment out this file so that you don’t attempt to compile your code with multiple `main()` functions.

```
#include <iostream>
#include "Employee.h"
using namespace std;
using namespace Records;
int main()
{
    cout << "Testing the Employee class." << endl;
```