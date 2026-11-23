
We will discuss one possible way to get around this restriction on private member variables of the base class in the subsection entitled “The protected Qualifier” a bit later in this chapter.

## PITFALL Private Member Functions Are Effectively Not Inherited

As we noted in the previous Pitfall section, a member variable (or member function) that is private in a base class is not directly accessible outside of the interface and implementation of the base class, not even in a member function definition for a derived class. Note that private member functions are just like private variables in terms of not being directly available. But in the case of member functions, the restriction is more dramatic. A private variable can be accessed indirectly via an accessor or mutator member function. A private member function is simply not available. It is just as if the private member function were not inherited.

This should not be a problem. Private member functions should just be used as helping functions, and so their use should be limited to the class in which they are defined. If you want a member function to be used as a helping member function in a number of inherited classes, then it is not just a helping function, and you should make the member function public.

## The protected Qualifier

As you have seen, you cannot access a private member variable or private member function in the definition or implementation of a derived class. There is a classification of member variables and functions that allows them to be accessed by name in a derived class but not anyplace else, such as in some class that is not a derived class. If you use the qualifier protected, rather than private or public, before a member variable or member function of a class, then for any class or function other than a derived class, the effect is the same as if the member variable were labeled private; however, in a derived class the variable can be accessed by name.

For example, consider the class HourlyEmployee that was derived from the base class Employee. We were required to use accessor and mutator member functions to manipulate the inherited member variables in the definition of HourlyEmployee::print_check. If all the private member variables in the class Employee were labeled with the keyword protected instead of private, the definition of HourlyEmployee::print_check in the derived class Employee could be simplified to the following:

```
void HourlyEmployee::print_check( )
//Only works if the member variables of Employee are marked
//protected instead of private.
{
 net_pay = hours * wage_rate;
 cout << "\n\n_______________________\n";
 cout << "Pay to the order of " << name << endl;
 cout << "The sum of " << net_pay << " Dollars\n";
 cout << "____________________________\n";
 cout << "Check Stub: NOT NEGOTIABLE\n";
 cout << "Employee Number: " << ssn << endl;
 cout << "Hourly Employee: \n hours worked: " << hours
 << " Rate: " << wage_rate << " Pay: " << net_pay
 << endl;
 cout << "____________________________\n";
}
```

In the derived class HourlyEmployee, the inherited member variables name, net_pay, and ssn can be accessed by name, provided they are marked as protected (as opposed to private) in the base class Employee. However, in any class that is not derived from the class Employee, these member variables are treated as if they were marked private.

Member variables that are protected in the base class act as though they were also marked protected in any derived class. For example, suppose you define a derived class PartTimeHourlyEmployee of the class HourlyEmployee. The class PartTimeHourlyEmployee inherits all the member variables of the class HourlyEmployee, including the member variables that HourlyEmployee inherits from the class Employee. So, the class PartTimeHourlyEmployee will have the member variables net_pay, name, and ssn. If these member variables were marked protected in the class Employee, then they can be used by name in the definitions of functions of the class PartTimeHourlyEmployee. Except for derived classes (and derived classes of derived classes, etc.), a member variable that is marked protected is treated the same as if it were marked private.

We include a discussion of protected member variables primarily because you will see them used and should be familiar with them. Many, but not all, programming authorities say it is bad style to use protected member variables. They say it compromises the principle of hiding the class implementation and that all member variables should be marked private. If all member variables are marked private, the inherited member variables cannot be accessed by name in derived class function definitions. However, this is not as bad as it sounds. The inherited private member variables can be accessed indirectly by invoking inherited functions that either read or change the private inherited variables. Since authorities differ, you will have to make your own decision on whether or not to use protected members.

> **Protected Members**
> 
> If you use the qualifier protected, rather than private or public, before a member variable of a class, then for any class or function other than a derived class (or a derived class of a derived class, etc.), the situation is the same as if the member variable were labeled private. However, in the definition of a member function of a derived class, the variable can be accessed by name. Similarly, if you use the qualifier protected before a member function of a class, then for any class or function other than a derived class (or a derived class of a derived class, etc.), that is the same as if the member function were labeled private. However, in the definition of a member function of a derived class the protected function can be used. Inherited protected members are inherited in the derived class as if they were marked protected in the derived class. In other words, if a member is marked as protected in a base class, then it can be accessed by name in the definitions of all descendant classes, not just in those classes directly derived from the base class.

## SELF-TEST EXERCISES

- 1. Is the following program legal (assuming appropriate #include and using directives are added)?
  ```
  void show_employee_data(const Employee object);
  int main()
  {
      HourlyEmployee joe("Mighty Joe",
      "123-45-6789", 20.50, 40);
      SalariedEmployee boss("Mr. Big Shot",
      "987-65-4321", 10050.50);
      show_employee_data(joe);
      show_employee_data(boss);
      return 0;
  }
  void show_employee_data(const Employee object)
  {
      cout << "Name: " << object.get_name() << endl;
      cout << "Social Security Number: "
      << object.get_ssn() << endl;
  }
  ```

- 2. Give a definition for a class SmartBut that is a derived class of the base class Smart, which we provide for you here. Do not bother with #include directives or namespace details.

```
class Smart
{
public:
    Smart( );
    void print_answer( ) const;
protected:
    int a;
    int b;
};
```

This class should have an additional data field, crazy, that is of type bool, one additional member function that takes no arguments and returns a value of type bool, and suitable constructors. The new function is named is_crazy. You do not need to give any implementations, just the class definition.

- 3. Is the following a legal definition of the member function is_crazy in the derived class SmartBut discussed in Self-Test Exercise 2? Explain your answer. (Remember, the question asks if it is legal, not if it is a sensible definition.)

```
bool SmartBut::is_crazy( ) const
{
    if (a > b)
        return false;
    else
        return true;
}
```

## Redefinition of Member Functions

In the definition of the derived class HourlyEmployee (Display 15.4), we gave the declarations for the new member functions set_rate, get_rate, set_hours, and get_hours. We also gave the function declaration for only one of the member functions inherited from the class Employee. The inherited member functions whose function declarations were not given (such as set_name and set_ssn) are inherited unchanged. They have the same definition in the class HourlyEmployee as they do in the base class Employee. When you define a derived class like HourlyEmployee, you list only the function declarations for the inherited member functions whose definitions you want to change to have a different definition in the derived class. If you look at the implementation of the class HourlyEmployee, given in Display 15.6, you will see that we have redefined the inherited member function print_check. The class SalariedEmployee also gives a new definition to the member function print_check, as shown in Display 15.7. Moreover, the two classes give different definitions from each other. The function print_check is redefined in the derived classes.
