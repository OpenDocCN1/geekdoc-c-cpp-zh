# DISPLAY 15.5 Implementation for the Derived Class HourlyEmployee (part 2 of 2)

```
void HourlyEmployee::print_check( )
{
   set_net_pay (hours * wage_rate);
   cout << "\n";
   cout << "Pay to the order of " << get_name( ) << endl;
   cout << "The sum of " << get_net_pay( ) << " Dollars\n";
   cout << "\n";
   cout << "Check Stub: NOT NEGOTIABLE\n";
   cout << "\n";
   cout << "Employee Number: " << get_ssn( ) << endl;
   cout << "Hourly Employee. \nHours worked: " << hours
   << " Rate: " << wage_rate << " Pay: " << get_net_pay( ) << endl;
}
}//employeeesswitch
```

We have chosen to set_net_pay as part of the print_check function since that is the question. But note that C++ allows us to drop the const in the function print_check when we redefine it in a derived class.

member function definition, simply list it in the class definition and give it a new definition, just as you would do with a member function that is added in the derived class. This is illustrated by the redefined function print_check( ) of the class HourlyEmployee (Displays 15.3 and 15.5).

# Parent and Child Classes

When discussing derived classes, it is common to use terminology derived from family relationships. A base class is often called a parent class. A derived class is then called a child class. This makes the language of inheritance very smooth. For example, we can say that a child class inherits member variables and member functions from its parent class. This analogy is often carried one step further. A class that is a parent of a parent of another class (or some other number of "parent of" iterations) is often called an ancestor class. If class A is an ancestor of class B, then class B is often called a descendant of class A.