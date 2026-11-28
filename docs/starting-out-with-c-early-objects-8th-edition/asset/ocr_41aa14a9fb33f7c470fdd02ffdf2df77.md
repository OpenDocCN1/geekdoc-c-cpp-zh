Notice on lines 29 and 30 of Program 7-6 how the two sale objects are defined.

```
Sale cashier1(.06);
Sale cashier2;
```

There is a pair of parentheses after the name cashier1 to hold the value being sent to the 1-parameter constructor. However, there are no parentheses after the name cashier2, which sends no arguments. In C++ when an object is defined using the default constructor, instead of passing arguments, there must not be any parentheses.

```
Sale cashier2(); // Wrong!
Sale cashier2; // Correct
```

# Default Constructors

The sale class needed a default constructor to handle tax-free sales. Other classes may appear not to need one—for example, if objects created from them are always expected to pass arguments to the constructors. Yet, any time you design a class that will have constructors, it is considered good programming practice to include a default constructor. If you do not have one, and the program tries to create an object without passing any arguments, it will not compile. This is because there must be a constructor to create an object. In order to create an object that passes no arguments, there must be a constructor that expects no arguments—a default constructor. If the programmer doesn’t write any constructors for a class, the compiler automatically creates a default constructor for it. However, when the programmer writes one or more constructors, even ones that all have parameters, the compiler does not create a default constructor. So it is the responsibility of the programmer to do this.

A class may have many constructors, but can only have one default constructor. This is because if multiple functions have the same name, the compiler must be able to determine from their parameter lists which one is being called at any given time. It uses the number and type of arguments passed to the function to determine which of the overloaded functions to invoke. Because there can be only one function with the class name that is able to accept no arguments, there can be only one default constructor.

Normally, as in the sale class, default constructors have no parameters. However, it is possible to have a default constructor with parameters if all of its parameters have default values, so that it can be called with no arguments. It would be an error to create one constructor that accepts no arguments and another that has arguments but allows default values for all of them. This would essentially create two “default” constructors. The following class declaration illegally does this.

```
class Sale // Illegal declaration!
{
 private:
 double taxRate;

 public:
 Sale() // Default constructor with no arguments
 { taxRate = 0.05; }

 Sale(double r = 0.05) // Default constructor with a default argument
 { taxRate = r; }

 double calcSaleTotal(double cost)
 { double total = cost + cost * taxRate;
 return total;
 }
};
```