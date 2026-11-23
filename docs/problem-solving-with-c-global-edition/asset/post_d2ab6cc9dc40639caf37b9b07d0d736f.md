
## DISPLAY 15.4 Interface for the Derived Class HourlyEmployee (part 2 of 2)

```cpp
20     void print_check( );
21     private:
22         double wage_rate;
23         double hours;
24     };
25 } // employeessavitch
26
26 #endif // HOURLY_EMPLOYEE_H
```

You only list the declaration of an inherited member function if you want to change the definition of the function.

## DISPLAY 15.5 Interface for the Derived Class SalariedEmployee

```cpp
//This is the header file salariedemployee.h.
//This is the interface for the class SalariedEmployee.
#ifndef SALARIEDEMPLOYEE_H
#define SALARIEDEMPLOYEE_H

#include <string>
#include "employee.h"

using namespace std;

namespace employeessavitch
{
    class SalariedEmployee : public Employee
    {
    public:
        SalariedEmployee( );
        SalariedEmployee (string the_name, string the_ssn,
                          double the_weekly_salary);
        double get_salary( ) const;
        void set_salary(double new_salary);
        void print_check( );
    private:
        double salary; //weekly
    };
} // employeessavitch
#endif // SALARIEDEMPLOYEE_H
```

base class to the first line of the class definition, as in the following (from Display 15.4):

```cpp
class HourlyEmployee : public Employee
{
```

By using the keyword public the derived class (such as HourlyEmployee) automatically receives all the public member variables and member functions of the base class (such as Employee). We can also add additional member variables and member functions to the derived class.

The definition of the class HourlyEmployee does not mention the member variables name, ssn, and net_pay, but every object of the class HourlyEmployee has member variables named name, ssn, and net_pay. These member variables are inherited from the class Employee. The class HourlyEmployee declares two additional member variables named wage_rate and hours. Thus, every object of the class HourlyEmployee has five member variables named name, ssn, net_pay, wage_rate, and hours. Note that the definition of a derived class (such as HourlyEmployee) only lists the added member variables. The member variables defined in the base class are not mentioned. They are provided automatically to the derived class.

Just as it inherits the member variables of the class Employee, the class HourlyEmployee inherits all the member functions from the class Employee. So, the class HourlyEmployee inherits the member functions get_name, get_ssn, get_net_pay, set_name, set_ssn, set_net_pay, and print_check from the class Employee.

In addition to the inherited member variables and member functions, a derived class can add new member variables and new member functions. The new member variables and the declarations for the new member functions are listed in the class definition. For example, the derived class HourlyEmployee adds the two member variables wage_rate and hours, and it adds the new member functions named set_rate, get_rate, set_hours, and get_hours. This is shown in Display 15.4. Note that you do not give the declarations of the inherited member functions except for those whose definitions you want to change, which is the reason we list only the member function print_check from the base class Employee. For now, do not worry about the details of the constructor definition for the derived class. We will discuss constructors in the next subsection.

In the implementation file for the derived class, such as the implementation of HourlyEmployee in Display 15.6, you give the definitions of all the added member functions. Note that you do not give definitions for the inherited member functions unless the definition of the member function is changed in the derived class, a point we discuss next.

The definition of an inherited member function can be changed in the definition of a derived class so that it has a meaning in the derived class that is different from what it is in the base class. This is called redefining the inherited member function. For example, the member function print_check() is redefined in the definition of the derived class HourlyEmployee. To redefine a

## DISPLAY 15.6 Implementation for the Derived Class HourlyEmployee (part 1 of 2)

```cpp
//This is the file: hourlyemployee.cpp
//This is the implementation for the class HourlyEmployee.
//The interface for the class HourlyEmployee is in
//the header file hourlyemployee.h.
#include <string>
#include <iostream>
#include "hourlyEmployee.h"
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
```

## DISPLAY 15.6 Implementation for the Derived Class HourlyEmployee (part 2 of 2)

We have chosen to set_net_pay as part of the print_check function since that is the question. But note that C++ allows us to drop the const in the function print_check when we redefine it in a derived class.

```cpp
void HourlyEmployee::print_check( )
{
   set_net_pay (hours * wage_rate);
}
cout << "\n";
cout << "Pay to the order of " << get_name( ) << endl;
cout << "The sum of " << get_net_pay( ) << " Dollars\n";
cout << "============================================\n";
cout << "Check Stub: NOT NEGOTIABLE\n";
cout << "Employee Number: " << get_ssn( ) << endl;
cout << "Hourly Employee. \nHours worked: " << hours
     << endl;
cout << "Rate: " << wage_rate << " Pay: " << get_net_pay( )
     << "\n";
}
} // employeessavitch
```

member function definition, simply list it in the class definition and give it a new definition, just as you would do with a member function that is added in the derived class. This is illustrated by the redefined function print_check( ) of the class HourlyEmployee (Displays 15.4 and 15.6). SalariedEmployee is another example of a derived class of the class Employee. The interface for the class SalariedEmployee is given in Display 15.5. An object declared to be of type SalariedEmployee has all the member functions and member variables of Employee and the new members given in the definition of the class SalariedEmployee. This is true even though the class SalariedEmployee lists none of the inherited variables and only lists one function from the class Employee, namely, the function print_check, which will have its definition changed in SalariedEmployee. The class SalariedEmployee, nonetheless, has the three member variables name, ssn, and net_pay, as well as the member variable salary. Notice that you do not have to declare the member variables and member functions of the class Employee, such as name and set_name, in order for a SalariedEmployee to have these members. The class SalariedEmployee gets these inherited members automatically without the programmer doing anything.

Note that the class Employee has all the code that is common to the two classes HourlyEmployee and SalariedEmployee. This saves you the trouble of writing identical code two times, once for the class HourlyEmployee and once for the class SalariedEmployee. Inheritance allows you to reuse the code in the class Employee.

## Inherited Members

A derived class automatically has all the member variables and all the ordinary member functions of the base class. (As discussed later in this chapter, there are some specialized member functions, such as constructors, that are not automatically inherited.) These members from the base class are said to be **inherited**. These inherited member functions and inherited member variables are, with one exception, not mentioned in the definition of the derived class, but they are automatically members of the derived class. As explained in the text, you do mention an inherited member function in the definition of the derived class if you want to change the definition of the inherited member function.

Employee. The interface for the class SalariedEmployee is given in Display 15.5. An object declared to be of type SalariedEmployee has all the member functions and member variables of Employee and the new members given in the definition of the class SalariedEmployee. This is true even though the class SalariedEmployee lists none of the inherited variables and only lists one function from the class Employee, namely, the function print_check, which will have its definition changed in SalariedEmployee. The class SalariedEmployee, nonetheless, has the three member variables name, ssn, and net_pay, as well as the member variable salary. Notice that you do not have to declare the member variables and member functions of the class Employee, such as name and set_name, in order for a SalariedEmployee to have these members. The class SalariedEmployee gets these inherited members automatically without the programmer doing anything.

Note that the class Employee has all the code that is common to the two classes HourlyEmployee and SalariedEmployee. This saves you the trouble of writing identical code two times, once for the class HourlyEmployee and once for the class SalariedEmployee. Inheritance allows you to reuse the code in the class Employee.

## Constructors in Derived Classes

A constructor in a base class is not inherited in the derived class, but you can invoke a constructor of the base class within the definition of a derived class constructor, and that is all you need or normally want. A constructor for a derived class uses a constructor from the base class in a special way. A constructor for the base class initializes all the data inherited from the base class. Thus, a constructor for a derived class begins with an invocation of a constructor for the base class.

There is a special syntax for invoking the base class constructor that is
