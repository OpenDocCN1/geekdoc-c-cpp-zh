
```
theEmployee.setLastName(inLastName);
theEmployee.setEmployeeNumber(mNextEmployeeNumber++);
theEmployee.hire();
mEmployees.push_back(theEmployee);
return mEmployees[mEmployees.size()-1];
}
```

Code snippet from EmployeeDB\Database.cpp

Only one version of getEmployee() is shown. Both versions work in similar ways. The methods loop over all employees in mEmployees using an iterator and check to see if each Employee is a match for the information passed to the method. If no match is found, an error is output and an exception is thrown. If your compiler does not support the auto feature, you should replace auto with vector<Employee>::iterator.

```
Employee& Database::getEmployee(int inEmployeeNumber)
{
for (auto iter = mEmployees.begin();
iter != mEmployees.end(); ++iter) {
if (iter->getEmployeeNumber() == inEmployeeNumber)
return *iter;
}
cerr << "No employee with number " << inEmployeeNumber << endl;
throw exception();
}
```

Code snippet from EmployeeDB\Database.cpp

The display methods all use a similar algorithm. They loop through all employees and tell each employee to display itself to the console if the criterion for display matches. If your compiler does not support the auto feature, you should replace auto with vector<Employee>::const_iterator because these are const member functions.

```
void Database::displayAll() const
{
for (auto iter = mEmployees.begin();
iter != mEmployees.end(); ++iter) {
iter->display();
}
}
void Database::displayCurrent() const
{
for (auto iter = mEmployees.begin();
iter != mEmployees.end(); ++iter) {
if (iter->getIsHired())
iter->display();
}
}
```

Code snippet from EmployeeDB\Database.cpp

## DatabaseTest.cpp

A simple test for the basic functionality of the database follows:

```
#include <iostream>
#include "Database.h"
using namespace std;
using namespace Records;

int main()
{
    Database myDB;
    Employee& emp1 = myDB.addEmployee("Greg", "Wallis");
    emp1.fire();
    Employee& emp2 = myDB.addEmployee("Scott", "Kleper");
    emp2.setSalary(100000);
    Employee& emp3 = myDB.addEmployee("Nick", "Solter");
    emp3.setSalary(10000);
    emp3.promote();
    cout << "all employees: " << endl;
    cout << "-------------" << endl;
    myDB.displayAll();
    cout << endl;
    cout << "current employees: " << endl;
    cout << "-------------" << endl;
    myDB.displayCurrent();
    cout << endl;
    cout << "former employees: " << endl;
    cout << "-------------" << endl;
    myDB.displayFormer();
    return 0;
}
```

> Code snippet from EmployeeDB/DatabaseTest.cpp

## The User Interface

The final part of the program is a menu-based user interface that makes it easy for users to work with the employee database.

### UserInterface.cpp

The main() function is a loop that displays the menu, performs the selected action, then does it all again. For most actions, separate functions are defined. For simpler actions, like displaying employees, the actual code is put in the appropriate case.

```
#include <iostream>
#include <stdexcept>
#include "Database.h"
using namespace std;
using namespace Records;

int displayMenu();
void doHire(Database& inDB);
void doFire(Database& inDB);
void doPromote(Database& inDB);
void doDemote(Database& inDB);
int main()
{
    Database employeeDB;
    bool done = false;
    while (!done) {
        int selection = displayMenu();
        switch (selection) {
        case 1:
            doFire(employeeDB);
            break;
        case 2:
            doPromote(employeeDB);
            break;
        case 3:
            doDemote(employeeDB);
            break;
        case 4:
            employeeDB.displayAll();
            break;
        case 5:
            employeeDB.displayCurrent();
            break;
        case 6:
            employeeDB.displayFormer();
            break;
        case 0:
            done = true;
            break;
        default:
            cerr << "Unknown command." << endl;
        }
    }
    return 0;
}
```

Code snippet from EmployeeDBUserInterface.cpp

The displayMenu() function outputs the menu and gets input from the user. One important note is that this code assumes that the user will “play nice” and type a number when a number is requested. When you read about I/O in Chapter 15, you will learn how to protect against bad input.

![](img/54b594caaf7430c479dc1b5dd490a4e6_76_0.png)

```
int displayMenu()
{
    int selection;
    cout << endl;
    cout << "--- Employee Database ---" << endl;
    cout << "-------------------------" << endl;
    cout << "1) Hire a new employee" << endl;
    cout << "2) Fire an employee" << endl;
    cout << "3) Promote an employee" << endl;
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
    cout << "Employee number? ";
    cin >> employeeNumber;
    cout << "How much of a raise? ";
    cin >> raiseAmount;
    try
    {
        Employee emp = inDB.getEmployee(employeeNumber);
        emp.promote(raiseAmount);
    } catch (const std::exception&) {
        cerr << "Unable to promote employee!" << endl;
    }
}
```

Code snippet from EmployeeDBUserInterface.cpp

## Evaluating the Program

The preceding program covers a number of topics from the very simple to the more complex. There are a number of ways that you could extend this program. For example, the user interface does not expose all of the functionality of the Database or Employee classes. You could modify the UI to include those features. You could also change the Database class to remove fired employees from mEmployees.

If there are parts of this program that don't make sense, consult the preceding sections to review those topics. If something is still unclear, the best way to learn is to play with the code and try things out. For example, if you're not sure how to use the ternary operator, write a short main() function that tries it out.

## SUMMARY

Now that you know the fundamentals of C++, you are ready to become a professional C++ programmer. The following chapters will introduce you to several important design concepts. By covering design at a high-level without getting into too much actual code, you will gain an appreciation for good program design without getting bogged down in the syntax.

When you start getting deeper into the C++ language later in the book, refer to this chapter to brush up on parts of the language you may need to review. Going back to some of the sample code in this chapter may be all you need to see to bring a forgotten concept back to the forefront of your mind.

## Designing Professional C++ Programs

### WHAT'S IN THIS CHAPTER

- The definition of programming design
- The importance of programming design
- The aspects of design that are unique to C++
- The two fundamental themes for effective C++ design: abstraction and reuse
- The different types of code available for reuse
- The advantages and disadvantages of code reuse
- General strategies and guidelines for reusing code
- Open-source libraries
- The C++ standard library
- The specific components of C++ program design

Before writing a single line of code in your application, you should design your program. What data structures will you use? What classes will you write? This plan is especially important when you program in groups. Imagine sitting down to write a program with no idea what your coworker, who is working on the same program, is planning! In this chapter, we’ll teach you how to use the Professional C++ approach to C++ design.

Despite the importance of design, it is probably the most misunderstood and underused aspect of the software-engineering process. Too often programmers jump into applications without a clear plan: They design as they code. This approach inevitably leads to convoluted and overly complicated designs. It also makes the development, debugging, and maintenance tasks more
