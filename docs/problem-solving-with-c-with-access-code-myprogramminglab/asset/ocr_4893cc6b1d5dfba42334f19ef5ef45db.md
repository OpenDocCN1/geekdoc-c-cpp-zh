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