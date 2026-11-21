# Access to a Redefined Base Function

Suppose you redefine a function so that it has a different definition in the derived class from what it had in the base class. The definition that was given in the base class is not completely lost to the derived class objects. However, if you want to invoke the version of the function given in the base class with an object in the derived class, you need some way to say "use the definition of this function as given in the base class (even though I am an object of the derived class)." The way you say this is to use the scope resolution operator with the name of the base class. An example should clarify the details.

Consider the base class Employee (Display 15.2) and the derived class HourlyEmployee (Display 15.4). The function print_check( ) is defined in both classes. Now suppose you have an object of each class, as in

```
Employee jane;
HourlyEmployee sally_h;
```

Then

```
jane.print_check ();
```

uses the definition of print_check given in the class Employee, and

```
sally_h.print_check ();
```

uses the definition of print_check given in the class HourlyEmployee.

But, suppose you want to invoke the version of print_check given in the definition of the base class Employee with the derived class object sally_h as the calling object for print_check. You do that as follows:

```
sally_h.Employee::print_check ();
```

Of course, you are unlikely to want to use the version of print_check given in the particular class Employee, but with other classes and other functions, you may occasionally want to use a function definition from a base class with a derived class object. An example is given in Self-Test Exercise 6.

# SELF-TEST EXERCISES

+   4. The class SalariedEmployee inherits both of the functions get_name and print_check (among other things) from the base class Employee, yet only the function declaration for the function print_check is given in the definition of the class SalariedEmployee. Why isn't the function declaration for the function get_name given in the definition of SalariedEmployee?

+   5. Give a definition for a class TitledEmployee that is a derived class of the base class SalariedEmployee given in Display 15.5. The class