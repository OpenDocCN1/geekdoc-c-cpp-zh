
### EXAMPLE

```
BankAccount::BankAccount(int dollars, int cents,
                   double rate)
         : balance(dollars + 0.01*cents), interest_rate(rate)
{
    if ((dollars < 0) || (cents < 0) || (rate < 0))
    {
        cout <<
            "Illegal values for money or interest rate.\n";
        exit(1);
    }
}
```

Notice that the initializing values can be given in terms of the constructor parameters.

### Calling a Constructor

A constructor is called automatically when an object is declared, but you must give the arguments for the constructor when you declare the object. A constructor can also be called explicitly in order to create a new object for a class variable.

### SYNTAX (for an object declaration when you have constructors)

```
Class_Name Object_Name(Arguments_for_Constructor);
```

### EXAMPLE

```
BankAccount account1(100, 2.3);
```

### SYNTAX (for an explicit constructor call)

```
Object = Constructor_Name(Arguments_For_Constructor);
```

### EXAMPLE

```
account1 = BankAccount(200, 3.5);
```

A constructor must have the same name as the class of which it is a member. Thus, in the syntax descriptions above, Class_Name and Constructor_Name are the same identifier.

Initializers can also be specified if the object is created as a dynamic variable.

```
BankAccount *myAcct; myAcct = new BankAccount(300, 4.2);
```

### PROGRAMMING TIP Always Include a Default Constructor

C++ does not always generate a default constructor for the classes you define. If you give no constructor, the compiler will generate a default constructor that does nothing. This constructor will be called if class objects are declared. On the other hand, if you give at least one constructor definition for a class, then the C++ compiler will generate no other constructors. Every time you declare an object of that type, C++ will look for an appropriate constructor definition to use. If you declare an object without using arguments for the constructor, C++ will look for a default constructor, and if you have not defined a default constructor, none will be there for it to find. For example, suppose you define a class as follows:

```
class SampleClass
{
public:
   SampleClass(int parameter1, double parameter2);
      Constructor that requires two arguments
   void doStuff();
private:
   int data1;
   double data2;
};
```

You should recognize the following as a legal way to declare an object of type SampleClass and call the constructor for that class:

```
SampleClass my_object(7, 7.7);
```

However, you may be surprised to learn that the following is illegal:

```
SampleClass your_object;
```

The compiler interprets this declaration as including a call to a constructor with no arguments, but there is no definition for a constructor with zero arguments. You must either add two arguments to the declaration of your_object or add a constructor definition for a constructor with no arguments.

A constructor that can be called with no arguments is called a default constructor, since it applies in the default case where you declare an object without specifying any arguments. Since it is likely that you will sometimes want to declare an object without giving any constructor arguments, you should always include a default constructor. The following redefined version of SampleClass includes a default constructor:

```
class SampleClass
{
public:
SampleClass(int parameter1, double parameter2);
SampleClass(); Default constructor
void do_stuff();
private:
int data1; <---
double data2;
};
```

If you redefine the class SampleClass in this manner, then the previous declaration of your_object would be legal.

If you do not want the default constructor to initialize any member variables, you can simply give it an empty body when you implement it. The following constructor definition is perfectly legal. It does nothing when called except make the compiler happy:

```
SampleClass::SampleClass()
{
//Do nothing.
}
```

Note that if a class is created as a dynamic variable using the new operator then the default constructor is invoked.

### PITFALL Constructors with No Arguments

If a constructor for a class called BankAccount has two formal parameters, you declare an object and give the arguments to the constructor as follows:

```
BankAccount account1(100, 2.3);
```

To call the constructor with no arguments, you would naturally think that you would declare the object as follows:

```
BankAccount account2(); // THIS WILL CAUSE PROBLEMS.
```

After all, when you call a function that has no arguments, you include a pair of empty parentheses. However, this is wrong for a constructor. Moreover, it may not produce an error message, since it does have an unintended meaning. The compiler will think that this code is the function declaration for a function called account2 that takes no arguments and returns a value of type BankAccount.

Do not include parentheses when you declare an object and want C++ to use the constructor with no arguments. The correct way to declare account2 using the constructor with no arguments is as follows:

```
BankAccount account2;
```

However, if you explicitly call a constructor in an assignment statement, you do use the parentheses. If the definitions and declarations are as in Display 10.6, then the following will set the account balance for account1 to $0.00 and set the interest rate to 0.0%:

```
account1 = BankAccount();
```

### Constructors with No Arguments

When you declare an object and want the constructor with zero arguments to be called, you do not include any parentheses. For example, to declare an object and pass two arguments to the constructor, you might do the following:

```
BankAccount account1(100, 2.3);
```

However, if you want the constructor with zero arguments to be used, declare the object as follows:

```
BankAccount account1;
```

You do not declare the object as follows:

```
BankAccount account1(); //INCORRECT DECLARATION
```

(The problem is that this syntax declares a function named account1 that returns a BankAccount object and has no parameters.)

## SELF-TEST EXERCISES

22. Suppose your program contains the following class definition (along with definitions of the member functions):

```
class YourClass
{
public:
    YourClass(int new_info, char more_new_info);
    YourClass();
    void do_stuff();
private:
    int information;
    char more_information;
};
```

Which of the following are legal?

- YourClass an_object(42, 'A');
- YourClass another_object;
- YourClass yet_another_object();
- an_object = YourClass(99, 'B');
- an_object = YourClass();
- an_object = YourClass;

23. How would you change the definition of the class DayOfYear in Display 10.4 so that it has two versions of an (overloaded) constructor? One version should have two int formal parameters (one for the month and one for the day) and should set the private member variables to represent that month and day. The other should have no formal parameters and should set the date represented to January 1. Do this without using a constructor initialization section in either constructor.

24. Redo the previous exercise, but this time use a constructor initialization section to initialize all member functions in each constructor.

## 10.3 ABSTRACT DATA TYPES

> We all know — the Times knows — but we pretend we don't.
> VIRGINIA WOOLF, Monday or Tuesday

A data type, such as the type int, has certain specified values, such as 0, 1, -1, 2, and so forth. You tend to think of the data type as being these values, but the operations on these values are just as important as the values. Without the operations, you could do nothing of interest with the values. The
