The setters and getters provide the only public way of modifying or querying those values. The data members are directly initialized here inside the class definition instead of in a constructor. By default, new employees have no name, an employee number of -1, the default starting salary, and a status of not hired.

# Employee.cpp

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