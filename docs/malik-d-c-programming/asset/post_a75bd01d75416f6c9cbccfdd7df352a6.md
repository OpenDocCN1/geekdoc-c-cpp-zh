
The definition of the class employeeType is:

```cpp
#include "personType.h"

class employeeType: public personType
{
public:
    virtual void print() const = 0;
    //Function to output employee's data.

    virtual double calculatePay() const = 0;
    //Function to calculate and return the wages.
    //Postcondition: Pay is calculated and returned

    void setId(long id);
    //Function to set the salary.
    //Postcondition: personId = id;

    long getId() const;
    //Function to retrieve the id.
    //Postcondition: returns personId

    employeeType(string first = "", string last = "",
                 long id = 0);
    //Constructor with parameters
    //Sets the first name, last name, payRate, and
    //hoursWorked according to the parameters. If
    //no value is specified, the default values are
    //assumed.
    //Postcondition: firstName = first;
    //             lastName = last; personId = id;
    //

private:
    long personId; //stores the id
};
```

The definitions of the constructor and functions of the class employeeType that are not pure virtual are:

```cpp
void employeeType::setId(long id)
{
    personId = id;
}

long employeeType::getId() const
{
    return personId;
}

employeeType::employeeType(string first, string last, long id)
    : personType(first, last)
{
    personId = id;
}
```

The definition of the class fullTimeEmployee is:

```cpp
#include "employeeType.h"

class fullTimeEmployee: public employeeType
{
public:
    void set(string first, string last, long id,
             double salary, double bonus);
    //Function to set the first name, last name,
    //id, and salary according to the parameters.
    //Postcondition: firstName = first; lastName = last;
    //               personId = id; empSalary = salary;
    //               empBonus = bonus;
    //
    void setSalary(double salary);
    //Function to set the salary.
    //Postcondition: empSalary = salary;

    double getSalary();
    //Function to retrieve the salary.
    //Postcondition: returns empSalary

    void setBonus(double bonus);
    //Function to set the bonus.
    //Postcondition: empBonus = bonus;

    double getBonus();
    //Function to retrieve the bonus.
    //Postcondition: returns empBonus;

    void print() const;
    //Function to output the first name, last name,
    //and the wages.
    //Postcondition: Outputs
    //
    //               Id: firstName lastName
    //               Wages: $$$.$$

    double calculatePay() const;
    //Function to calculate and return the wages.
    //Postcondition: Pay is calculated and returned

    fullTimeEmployee(string first = "", string last = "",
                     long id = 0, double salary = 0,
                     double bonus = 0);
    //Constructor with default parameters.
    //Sets the first name, last name, id, salary, and
    //bonus according to the parameters. If
    //no value is specified, the default values are
    //assumed.
    //Postcondition: firstName = first; lastName = last;
    //               personId = id; empSalary = salary;
    //               empBonus = bonus;

private:
    double empSalary;
    double empBonus;
};
```

The definitions of the constructor and functions of the class fullTimeEmployee are:

```cpp
void fullTimeEmployee::set(string first, string last,
                           long id,
                           double salary, double bonus)
{
    setName(first, last);
    setId(id);
    empSalary = salary;
    empBonus = bonus;
}

void fullTimeEmployee::setSalary(double salary)
{
    empSalary = salary;
}

double fullTimeEmployee::getSalary()
{
    return empSalary;
}

void fullTimeEmployee::setBonus(double bonus)
{
    empBonus = bonus;
}

double fullTimeEmployee::getBonus()
{
    return empBonus;
}

void fullTimeEmployee::print() const
{
    cout << "Id: " << getId() << endl;
    cout << "Name: ";
    personType::print();
    cout << endl;
    cout << "Wages: $" << calculatePay() << endl;
}

double fullTimeEmployee::calculatePay() const
{
    return empSalary + empBonus;
}

fullTimeEmployee::fullTimeEmployee(string first, string last,
                                   long id, double salary,
                                   double bonus)
    : employeeType(first, last, id)
{
    empSalary = salary;
    empBonus = bonus;
}
```

The definition of the class partTimeEmployee is:

```cpp
#include "employeeType.h"

class partTimeEmployee: public employeeType
{
public:
    void set(string first, string last, long id, double rate,
             double hours);
    //Function to set the first name, last name, id,
    //payRate, and hoursWorked according to the
    //parameters.
    //Postcondition: firstName = first; lastName = last;
    //               personId = id;
    //               payRate = rate; hoursWorked = hours
    //

    double calculatePay() const;
    //Function to calculate and return the wages.
    //Postcondition: Pay is calculated and returned.

    void setPayRate(double rate);
    //Function to set the salary.
    //Postcondition: payRate = rate;

    double getPayRate();
    //Function to retrieve the salary.
    //Postcondition: returns payRate;

    void setHoursWorked(double hours);
    //Function to set the bonus.
    //Postcondition: hoursWorked = hours

    double getHoursWorked();
    //Function to retrieve the bonus.
    //Postcondition: returns empBonus;

    void print() const;
    //Function to output the id, first name, last name,
    //and the wages.
    //Postcondition: Outputs
    //               ID: firstName lastName
    //               Wages: $$$$.$$

    partTimeEmployee(string first = "", string last = "",
                     long id = 0, double rate = 0, double hours = 0);
    //Constructor with parameters
    //Sets the first name, last name, payRate, and
    //hoursWorked according to the parameters. If
    //no value is specified, the default values are
    //assumed.
    //Postcondition: firstName = first; lastName = last;
    //               personId = id, payRate = rate;
    //               hoursWorked = hours;
    //

private:
    double payRate; //stores the pay rate
    double hoursWorked; //stores the hours worked
};
```

The definitions of the constructor and functions of the class partTimeEmployee are:

```cpp
void partTimeEmployee::set(string first, string last, long id,
                           double rate, double hours)
{
    setName(first, last);
    setId(id);
    payRate = rate;
    hoursWorked = hours;
}

void partTimeEmployee::setPayRate(double rate)
{
    payRate = rate;
}

double partTimeEmployee::getPayRate()
{
    return payRate;
}

void partTimeEmployee::setHoursWorked(double hours)
{
    hoursWorked = hours;
}

double partTimeEmployee::getHoursWorked()
{
    return hoursWorked;
}

void partTimeEmployee::print() const
{
    cout << "ID: " << getId() << endl;
    cout << "Name: ";
    personType::print();
    cout << endl;
    cout << " Wages: $" << calculatePay() << endl;
}

double partTimeEmployee::calculatePay() const
{
    return (payRate * hoursWorked);
}

//constructor
partTimeEmployee::partTimeEmployee(string first, string last,
                                   long id,
                                   double rate, double hours)
    : employeeType(first, last, id)
{
    payRate = rate;
    hoursWorked = hours;
}
```

The following function main tests these classes:

```cpp
#include <iostream>
#include "partTimeEmployee.h"
#include "fullTimeEmployee.h"

int main()
{
    fullTimeEmployee newEmp("John", "Smith", 75, 56000, 5700);
    partTimeEmployee tempEmp("Bill", "Nielson", 275, 15.50, 57);

    newEmp.print();
    cout << endl;
    tempEmp.print();

    return 0;
}
```

### Sample Run

```
Id: 75
Name: John Smith
Wages: $61700

Id: 275
Name: Bill Nielson
Wages: $883.5
```

The preceding output is self-explanatory. We leave the details as an exercise.

## Array-Based Lists

A previous section of this chapter discussed how to use pointers to create dynamic arrays. Chapter 8 briefly explained how loops can be used to process elements stored in an array. Moreover, the previous sections of this chapter discussed abstract classes. Using these features, this section discusses how to use arrays to manipulate lists. Let us first make the following definition.

**List:** A collection of elements of the same type.

The **length** of a list is the number of elements in the list. Some of the operations performed on a list are as follows:

- 1. Create the list. The list is initialized to an empty state.
- 2. Determine whether the list is empty.
- 3. Determine whether the list is full.
- 4. Find the size of the list.
- 5. Destroy, or clear, the list.
- 6. Determine whether an item is the same as a given list element.
- 7. Insert an item in the list at the specified location.
- 8. Remove an item from the list at the specified location.
- 9. Replace an item at the specified location with another item.
- 10. Retrieve an item from the list at the specified location.
- 11. Search the list for a given item.

The list we create can be sorted or unsorted. However, the algorithms to implement certain operations are the same whether the list is sorted or unsorted. For example, a list, sorted or unsorted, is empty if the length of the list is empty. However, the search algorithms for sorted and unsorted lists are typically different. Therefore, next we create the abstract class that implements some of these operations. We will separately describe the classes to create sorted and unsorted lists. However, we must first decide how to store the list in the computer's memory.

Because all the elements of a list are of the same type, an effective, convenient, and a common way to process a list is to store it in an array. Initially, the size of the array is, holding the list elements is usually larger than the number of elements in the list so that, at a later stage, the list can grow to a specific size. Thus, we must know how full the array is, that is, we must keep track of the number of list elements stored in the array. Now, C++ allows the programmer to create dynamic arrays. Therefore, we will leave it for the user to specify the size of the array. The size of the array can be specified when a list object is declared. It follows that, in order to maintain and process the list in an array, we need the following three variables:
