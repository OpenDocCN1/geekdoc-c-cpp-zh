# Constructors in Derived Classes

A derived class does not inherit the constructors of its base class. However, when defining a constructor for the derived class, you can and should include a call to a constructor of the base class (within the initialization section of the constructor definition). If you do not include a call to a constructor of the base class, then the default (zero-argument) constructor of the base class will automatically be called when the derived class constructor is called.

# PITFALL Use of Private Member Variables from the Base Class

An object of the class HourlyEmployee (Displays 15.4 and 15.6) inherits a member variable called name from the class Employee. (Displays 15.2 and 15.3). For example, the following code would set the value of the member variable name of the object joe to "Josephine". (This code also sets the member variable ssn to "123-45-6789" and both the wage_rate and hours to 0.)

```
HourlyEmployee joe("Josephine", "123-45-6789", 0, 0);
```

If you want to change joe.name to "Mighty-Joe", you can do so as follows:

```
joe.set_name("Mighty-Joe");
```

But you must be a bit careful about how you manipulate inherited member variables such as name. The member variable name of the class HourlyEmployee was inherited from the class Employee, but the member variable name is a private member variable in the definition of the class Employee. That means that name can be directly accessed only within the definition of a member function in the class Employee. A member variable (or member function) that is private in a base class is not accessible by name in the definition of a member function for any other class, not even in a member function definition of a derived class. Thus, although the class HourlyEmployee does have a member variable named name (inherited from the base class Employee), it is illegal to directly access the member variable name in the definition of any member function in the class definition of HourlyEmployee.

For example, the following are the first few lines from the body of the member function HourlyEmployee::print_check (taken from Display 15.6):

```
void HourlyEmployee::print_check( )
{
    set_net_pay(hours * wage_rate);
    cout << "\n_______________________________\n";
    cout << "Pay to the order of " << get_name( ) << endl;
    cout << "The sum of " << get_net_pay( ) << " Dollars\n";
```