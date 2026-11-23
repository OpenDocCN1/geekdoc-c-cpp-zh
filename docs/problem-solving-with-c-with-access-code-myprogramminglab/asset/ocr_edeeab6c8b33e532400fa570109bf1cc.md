**Redefining an Inherited Function**

A derived class inherits all the member functions (and member variables as well) that belong to the base class. However, if a derived class requires a different implementation for an inherited member function, the function may be redefined in the derived class. When a member function is redefined, you must list its declaration in the definition of the derived class even though the declaration is the same as in the base class. If you do not wish to redefine a member function that is inherited from the base class, then it is not listed in the definition of the derived class.

# DISPLAY 15.6 Implementation for the Derived Class SalariedEmployee (part 1 of 2)

```
1 //This is the file salariedemployee.cpp.
2 //This is the implementation for the class SalariedEmployee.
3 //The interface for the class SalariedEmployee is in
4 //the header file salariedemployee.h.
5 #include <iostream>
6 #include <string>
7 #include "salariedemployee.h"
8 using namespace std;
9 
10 namespace employeessavitch
11 {
12 SalariedEmployee::SalariedEmployee( ) : Employee( ), salary(0)
13 {
14 //deliberately empty
15 }
16 SalariedEmployee::SalariedEmployee(string the_name, string the_number,
17 double the_weekly_salary)
18 : Employee(the_name, the_number), salary(the_weekly_salary)
19 {
20 //deliberately empty
21 }
22 double SalariedEmployee::get_salary( ) const
23 {
24 return salary;
25 }
26 void SalariedEmployee::set_salary(double new_salary)
27 {
28 salary = new_salary;
29 }
```