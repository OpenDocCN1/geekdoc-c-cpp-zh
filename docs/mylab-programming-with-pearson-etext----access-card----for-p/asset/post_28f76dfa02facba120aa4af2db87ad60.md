
## DISPLAY 15.1 Example Inheritance Hierarchy for Home Automation Devices

![](img/5a11fc34633840a56950175c34ea4b9c_866_0.png)

An object of type DoorDevice or ThermostatDevice includes functions and variables defined in Device, such as model and serialNumber.

The status() function can be overridden. If a DoorDevice object is treated like a Device object, then calling status() will invoke DoorDevice's status() function, not Device's status() function. This is necessary when the Device class doesn't know what to return as a status and only the derived classes can return the information.

public string variable in the Device class. This saves us the work of redefining the code and variables from the Device class.

We can specify the status() function to behave a bit differently. When we define the same function in both the base and derived classes then we will see later in the chapter that we have two options: redefine the function or override the function. In this case we want to override the function. If we had an object thermostat of type ThermostatDevice, but then treat thermostat instead like it is of type Device (for example, by passing thermostat to a function where the parameter is defined to be of type Device), then invoking status() will call the definition associated with ThermostatDevice rather than the definition associated with Device. This behavior is important in this case because the Device class doesn't know what to return as the status! This topic is explored in more detail in section 15.3.

For another example where inheritance can be applied, consider the CD account in Chapter 10. We discussed how a CD account is a more specialized version of a savings account. By deriving the class CDAccount from SavingsAccount, we automatically inherit all of the SavingsAccount public functions and variables when we create a CDAccount object. C++ uses public in predefined classes as well. In using streams for file I/O, the predefined class ifstream is derived from the (predefined) class istream by adding member functions such as open and close. The stream cin belongs to the class of all input streams (that is, the class istream), but it does not belong to the class of input-file streams (that is, does not belong to ifstream), partly because it lacks the member functions open and close of the derived class ifstream.

## Derived Classes

Suppose we are designing a record-keeping program that has records for salaried employees and hourly employees. There is a natural hierarchy for grouping these classes. These are all classes of people who share the property of being employees.

Another subset consists of employees who are paid one subset of employees. Employees who are paid an hourly wage are one subset of employees. Another subset consists of employees who are paid a fixed wage each month or each week. Although the program may not need any type corresponding to the set of all employees, thinking in terms of the more general concept of employees can be useful. For example, all employees have names and Social Security numbers, and the member functions for setting and changing names and Social Security numbers will be the same for salaried and hourly employees.

Within C++ you can define a class called Employee that includes all employees, whether salaried or hourly, and then use this class to define classes for hourly employees and salaried employees. Displays 15.2 and 15.3 show one possible definition for the class Employee.

You can have an (undifferentiated) Employee object, but our reason for defining the class Employee is so that we can define derived classes for different kinds of employees. In particular, the function print_check will always have its definition changed in derived classes so that different kinds of employees can have different kinds of checks. This is reflected in the definition of the function print_check for the class Employee (Display 15.3). It makes little sense to print a check for such an (undifferentiated) Employee. We know nothing about this employee's salary details. Consequently, we implemented the function print_check of the class Employee so that the program stops with an error message if print_check is called for a base class Employee object. As you will see, derived classes will have enough information to redefine the function print_check to produce meaningful employee checks.

A class that is derived from the class Employee will automatically have all the member variables of the class Employee (name, ssn, and net_pay). A class that is derived from the class Employee will also have all the member functions of the class Employee, such as print_check, get_name, set_name, and the other member functions listed in Display 15.2. This is usually expressed by saying that the derived class inherits the member variables and member functions.

The interface files with the class definitions of two derived classes of class Employee are given in Displays 15.4 (HourlyEmployee) and 15.5 (SalariedEmployee). We have placed the class Employee and the two derived classes in the same namespace. C++ does not require that they be in the same namespace, but since they are related classes, it makes sense to put them there. We will first discuss the derived class HourlyEmployee given in Display 15.4.

Note that the definition of a derived class begins like any other class definition but adds a colon, the reserved word public, and the name of the

## DISPLAY 15.2 Interface for the Base Class Employee

```cpp
//This is the header file employee.h.
//This is the interface for the class Employee.
//This is primarily intended to be used as a base class to derive
//classes for different kinds of employees.
#ifndef EMPLOYEE_H
#define EMPLOYEE_H

#include <string>
using namespace std;

namespace employeessavitch
{
class Employee
{
public:
Employee( );
Employee(string the_name, string the_ssn);
string get_name( ) const;
string get_ssn( ) const;
double get_net_pay( ) const;
void set_name(string new_name);
void set_ssn(string new_ssn);
void set_net_pay(double new_net_pay);
void print_check( ) const;
private:
string name;
string ssn;
double net_pay;
};
} //employeessavitch
#endif //EMPLOYEE_H
```

## DISPLAY 15.3 Implementation for the Base Class Employee (part 1 of 2)

```cpp
//This is the file: employee.cpp.
//This is the implementation for the class Employee.
//The interface for the class Employee is in the header file employee.h.
#include <string>
#include <cstdlib>
#include <iostream>
#include "employee.h"
using namespace std;

namespace employeessavitch
{
Employee::Employee() : name("No name yet"), ssn("No number yet"), net_pay(0)
{
//deliberately empty
}

Employee::Employee(string the_name, string the_number)
: name(the_name), ssn(the_number), net_pay(0)
{
//deliberately empty
}

string Employee::get_name() const
{
return name;
}

string Employee::get_ssn() const
{
return ssn;
}

double Employee::get_net_pay() const
{
return net_pay;
}

void Employee::set_name(string new_name)
{
name = new_name;
}

void Employee::set_ssn(string new_ssn)
{
ssn = new_ssn;
}
```

## DISPLAY 15.3 Implementation for the Base Class Employee (part 2 of 2)

```cpp
void Employee::set_net_pay (double new_net_pay)
{
    net_pay = new_net_pay;
}

void Employee::print_check( ) const
{
    cout << "\nERROR: print_check FUNCTION CALLED FOR AN \n"
         << "UNDIFFERENTIATED EMPLOYEE. Aborting the program.\n"
         << "Check with the author of the program about this bug.\n";
    exit(1);
}
} //employeessavitch
```

## DISPLAY 15.4 Interface for the Derived Class HourlyEmployee (part 1 of 2)

```cpp
//This is the header file hourlyemployee.h.
//This is the interface for the class HourlyEmployee.

#ifndef HOURLYEMPLOYEE_H
#define HOURLYEMPLOYEE_H

#include <string>
#include "employee.h"

using namespace std;

namespace employeessavitch
{
    class HourlyEmployee : public Employee
    {
    public:
        HourlyEmployee( );
        HourlyEmployee(string the_name, string the_ssn,
                        double the_wage_rate, double the_hours);
        void set_rate(double new_wage_rate);
        double get_rate( ) const;
        void set_hours(double hours_worked);
        double get_hours( ) const;
```
