
The setters and getters provide the only public way of modifying or querying those values. The data members are directly initialized here inside the class definition instead of in a constructor. By default, new employees have no name, an employee number of -1, the default starting salary, and a status of not hired.

## Employee.cpp

The first few lines of the module implementation file are as follows:

```
module Employee;
import std;
using namespace std;
```

The first line specifies for which module this source file is, followed by an import of std, and a using directive.

The constructor accepting a first and last name just sets the corresponding data members:

```
namespace Records {
Employee::Employee(const string& firstName, const string& lastName)
{
    m_firstName { firstName }, m_lastName { lastName }
}
}
```

The promote() and demote() member functions simply call setSalary() with a new value. The default values for the integer parameters are not repeated here; they are allowed only in a function declaration, not in a definition.

```
void Employee::promote(int raiseAmount)
{
    setSalary(getSalary() + raiseAmount);
}

void Employee::demote(int demeritAmount)
{
    setSalary(getSalary() - demeritAmount);
}
```

The hire() and fire() member functions just set the m_hired data member appropriately:

```
void Employee::hire() { m_hired = true; }
void Employee::fire() { m_hired = false; }
```

The display() member function uses println() to display information about the current employee. Because this code is part of the Employee class, it could access data members, such as m_salary, directly instead of using getters, such as getSalary(). However, it is considered good style to make use of getters and setters when they exist, even from within the class.

```
void Employee::display() const
{
    println("Employee: {}, {}", getLastName(), getFirstName());
    println("-----------------------------");
    println("{}", (isHired() ? "Current Employee" : "Former Employee"));
    println("Employee Number: {}", getEmployeeNumber());
    println("Salary: ${}", getSalary());
    println("");
}
```

Finally, a number of getters and setters perform the task of getting and setting values:

```
// Getters and setters
void Employee::setFirstName(const string& firstName) { m_firstName = firstName; }
const string& Employee::getFirstName() const { return m_firstName; }

void Employee::setLastName(const string& lastName) { m_lastName = lastName; }
const string& Employee::getLastName() const { return m_lastName; }

void Employee::setEmployeeNumber(int employeeNumber) {
    m_employeeNumber = employeeNumber;
}
int Employee::getEmployeeNumber() const { return m_employeeNumber; }

void Employee::setSalary(int salary) { m_salary = salary; }
int Employee::getSalary() const { return m_salary; }

bool Employee::isHired() const { return m_hired; }
}
```

Even though these member functions seem trivial, it's better to have trivial getters and setters than to make your data members public. For example, in the future, you may want to perform bounds checking in the setSalary() member function. Getters and setters also make debugging easier because you can insert a breakpoint in them to inspect values when they are retrieved or set. Another reason is that when you decide to change how you are storing the data in your class, you only need to modify these getters and setters, while other code using your class can remain untouched.

## EmployeeTest.cpp

As you write individual classes, it is often useful to test them in isolation. The following code includes a main() function that performs some simple operations using the Employee class. Once you are confident that the Employee class works, you should remove or comment out this file so that you don't attempt to compile your code with multiple main() functions.

```
import std;
import employee;

using namespace std;

using namespace Records;

int main()
{
    println("Testing the Employee class.");
    Employee emp { "Jane", "Doe" };
    emp.setFirstName("John");
    emp.setLastName("Doe");
    emp.setEmployeeNumber(71);
    emp.setSalary(50'000);
    emp.promote();
    emp.promote(50);
    emp.hire();
    emp.display();
}
```

Another and much better way to test individual classes is with unit testing, discussed in Chapter 30, “Becoming Adept at Testing.” Unit tests are small pieces of code to test specific functionality and that remain in the code base. All unit tests are frequently executed; for example, they can automatically be executed by your build system. The benefit of doing this is that if you make some changes to existing functionality, the unit tests will instantly warn you if you break something.

## The Database Class

The Database class is implemented next. It uses the std::vector class from the Standard Library to store Employee objects.

## Database.cppm

Here are the first few lines of the database.cppm module interface file:

```cpp
export module database;

import std;
import employee;

namespace Records {
    const int FirstEmployeeNumber { 1'000 };
}
```

Because the database will take care of automatically assigning an employee number to a new employee, a constant defines where the numbering begins.

Next, the Database class is defined and exported:

```cpp
export class Database
{
    public:
        Employee& addEmployee(const std::string& firstName,
                              const std::string& lastName);
        Employee& getEmployee(int employeeNumber);
        Employee& getEmployee(const std::string& firstName,
                              const std::string& lastName);
```

The database provides an easy way to add a new employee by providing a first and last name. For convenience, this member function returns a reference to the new employee. External code can also get an employee reference by calling the getEmployee() member function. Two overloads of this member function are declared. One allows retrieval by employee number. The other requires a first and last name.

Because the database is the central repository for all employee records, it has the following member functions to display all employees, the employees who are currently hired, and the employees who are no longer hired:

```cpp
void displayAll() const;
void displayCurrent() const;
void displayFormer() const;
```

Finally, the private data members are defined as follows:

```cpp
private:
    std::vector<Employee> m_employees;
    int m_nextEmployeeNumber { FirstEmployeeNumber };
};
```

The m_employees data member contains the Employee objects, while m_nextEmployeeNumber keeps track of what employee number is assigned to a new employee and is initialized with the FirstEmployeeNumber constant.

## Database.cpp

Here is the implementation of the addEmployee() member function:

```
module database;
import std;

using namespace std;

namespace Records {
Employee& Database::addEmployee(const string& firstName,
                                const string& lastName)
{
    Employee theEmployee{ firstName, lastName };
    theEmployee.setEmployeeNumber(m_nextEmployeeNumber++);
    theEmployee.hire();
    m_employees.push_back(theEmployee);
    return m_employees.back();
}

```

The addEmployee() member function creates a new Employee object, fills in its information, and adds it to the vector. The m_nextEmployeeNumber data member is incremented after its use so that the next employee will get a new number. The back() member function of vector returns a reference to the last element in the vector, which is the newly added employee.

One of the getEmployee() member functions is implemented as follows. The second overload is implemented similarly, hence not shown. They both loop over all employees in m_employees using a range-based for loop and check whether an Employee is a match for the information passed to the member function. An exception is thrown if no match is found. Notice the use of auto in the range-based for loop, because the loop doesn't want to work with copies of Employees but with references to the Employees in the m_employees vector.

```
Employee& Database::getEmployee(int employeeNumber)
{
    for (auto& employee : m_employees) {
        if (employee.getEmployeeNumber() == employeeNumber) {
            return employee;
        }
    }
    throw logic_error("No employee found.");
}

```

The following display member functions all use a similar algorithm: they loop through all employees and ask each employee to display itself to the console if the criterion for display matches.

```
void Database::displayAll() const
{
    for (const auto& employee : m_employees) { employee.display(); }
}

```
