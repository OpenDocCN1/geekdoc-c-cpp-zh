
## DISPLAY 15.1 Interface for the Base Class Employee

```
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
}//employeessavitch
#endif //EMPLOYEE_H
```

saying that the derived class inherits the member variables and member functions.

The interface files with the class definitions of two derived classes of the class Employee are given in Displays 15.3 (HourlyEmployee) and 15.4 (SalariedEmployee). We have placed the class Employee and the two derived classes in the same namespace. C++ does not require that they be in the same namespace, but since they are related classes, it makes sense to put them there. We will first discuss the derived class HourlyEmployee given in Display 15.3.

Note that the definition of a derived class begins like any other class definition but adds a colon, the reserved word public, and the name of the

## DISPLAY 15.2 Implementation for the Base Class Employee (part 1 of 2)

```
//This is the file: employee.cpp.
//This is the implementation for the class Employee.
//The interface for the class Employee is in the header file employee.h.
#include <string>
#include <cstddef>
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

## DISPLAY 15.2 Implementation for the Base Class Employee (part 2 of 2)

```
41     void Employee::set_net_pay (double new_net_pay)
42     {
43         net_pay = new_net_pay;
44     }
45
46     void Employee::print_check( ) const
47     {
48         cout << "\nERROR: print_check FUNCTION CALLED FOR AN \n"
49             << "UNDIFFERENTIATED EMPLOYEE. Aborting the program.\n"
50             << "Check with the author of the program about this bug.\n";
51         exit(1);
52     }
53 }//employeessavitch
```

## DISPLAY 15.3 Interface for the Derived Class HourlyEmployee (part 1 of 2)

```
1    //This is the header file hourlyemployee.h.
2    //This is the interface for the class HourlyEmployee.
3    #ifndef HOURLYEMPLOYEE_H
4    #define HOURLYEMPLOYEE_H
5
6    #include <string>
7    #include "employee.h"
8
9    using namespace std;
10   namespace employeessavitch
11   {
12

13   class HourlyEmployee : public Employee
14   {
15       public:
16           HourlyEmployee( );
17           HourlyEmployee(string the_name, string the_ssn,
18                          double the_wage_rate, double the_hours);
19           void set_rate(double new_wage_rate);
20           double get_rate( ) const;
21           void set_hours(double hours_worked);
22           double get_hours( ) const;
```

## DISPLAY 15.3 Interface for the Derived Class HourlyEmployee (part 2 of 2)

```
20 void print_check( );
21 private:
22 double wage_rate;
23 double hours;
24 };
25 //employeessavitch
26 #endif //HOURLYEMPLOYEE_H
```

> You only list the declaration of an inherited member function if you want to change the definition of the function.

## DISPLAY 15.4 Interface for the Derived Class SalariedEmployee

```
1 //This is the header file salariedemployee.h.
2 //This is the interface for the class SalariedEmployee.
3 #ifndef SALARIEDEMPLOYEE_H
4 #define SALARIEDEMPLOYEE_H
5
6 #include <string>
7 #include "employee.h"
8
9 using namespace std;
10

11 namespace employeessavitch
12 {
13 class SalariedEmployee : public Employee
14 {
15 public:
16 SalariedEmployee( );
17 SalariedEmployee (string the_name, string the_ssn,
18 double the_weekly_salary);
19 double get_salary( ) const;
20 void set_salary(double new_salary);
21 void print_check( );
22 private:
23 double salary;//weekly
24 };
25 //employeessavitch
26 #endif //SALARIEDEMPLOYEE_H
```

base class to the first line of the class definition, as in the following (from Display 15.3):

```
class HourlyEmployee : public Employee
{
```

The derived class (such as HourlyEmployee) automatically receives all the member variables and member functions of the base class (such as Employee) and can add additional member variables and member functions.

The definition of the class HourlyEmployee does not mention the member variables name, ssn, and net_pay, but every object of the class HourlyEmployee has member variables named name, ssn, and net_pay. These member variables are inherited from the class Employee. The class HourlyEmployee declares two additional member variables named wage_rate and hours. Thus, every object of the class HourlyEmployee has five member variables named name, ssn, net_pay, wage_rate, and hours. Note that the definition of a derived class (such as HourlyEmployee) only lists the added member variables. The member variables defined in the base class are not mentioned. They are provided automatically to the derived class.

Just as it inherits the member variables of the class Employee, the class HourlyEmployee inherits all the member functions from the class Employee. So, the class HourlyEmployee inherits the member functions get_name, get_ssn, get_net_pay, set_name, set_ssn, set_net_pay, and print_check from the class Employee.

In addition to the inherited member variables and member functions, a derived class can add new member variables and new member functions. The new member variables and the declarations for the new member functions are listed in the class definition. For example, the derived class HourlyEmployee adds the two member variables wage_rate and hours, and it adds the new member functions named set_rate, get_rate, set_hours, and get_hours. This is shown in Display 15.3. Note that you do not give the declarations of the inherited member functions except for those whose definitions you want to change, which is the reason we list only the member function print_check from the base class Employee. For now, do not worry about the details of the constructor definition for the derived class. We will discuss constructors in the next subsection.

In the implementation file for the derived class, such as the implementation of HourlyEmployee in Display 15.5, you give the definitions of all the added member functions. Note that you do not give definitions for the inherited member functions unless the definition of the member function is changed in the derived class, a point we discuss next.

The definition of an inherited member function can be changed in the definition of a derived class so that it has a meaning in the derived class that is different from what it is in the base class. This is called redefining the inherited member function. For example, the member function print_check( ) is redefined in the definition of the derived class HourlyEmployee. To redefine a

## DISPLAY 15.5 Implementation for the Derived Class HourlyEmployee (part 1 of 2)

```
//This is the file: hourlyemployee.cpp
//This is the implementation for the class HourlyEmployee.
//The interface for the class HourlyEmployee is in
//the header file hourlyemployee.h.
#include <string>
#include <iostream>
#include "hourlyemployee.h"
using namespace std;

namespace employeessavitch
{
    HourlyEmployee::HourlyEmployee( ) : Employee( ), wage_rate(0), hours(0)
    {
        //deliberately empty
    }

    HourlyEmployee::HourlyEmployee(string the_name, string the_number,
        double the_wage_rate, double the_hours)
        : Employee(the_name, the_number), wage_rate(the_wage_rate), hours(the_hours)
    {
        //deliberately empty
    }

    void HourlyEmployee::set_rate(double new_wage_rate)
    {
        wage_rate = new_wage_rate;
    }

    double HourlyEmployee::get_rate( ) const
    {
        return wage_rate;
    }

    void HourlyEmployee::set_hours(double hours_worked)
    {
        hours = hours_worked;
    }

    double HourlyEmployee::get_hours( ) const
    {
        return hours;
    }
