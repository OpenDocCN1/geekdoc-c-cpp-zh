# EXAMPLE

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

# Calling a Constructor

A constructor is called automatically when an object is declared, but you must give the arguments for the constructor when you declare the object. A constructor can also be called explicitly in order to create a new object for a class variable.

# SYNTAX (for an object declaration when you have constructors)

```
Class_Name Object_Name(Arguments_for_Constructor);
```

# EXAMPLE

```
BankAccount account1(100, 2.3);
```

# SYNTAX (for an explicit constructor call)

```
Object = Constructor_Name(Arguments_for_Constructor);
```

# EXAMPLE

```
account1 = BankAccount(200, 3.5);
```

A constructor must have the same name as the class of which it is a member. Thus, in the syntax descriptions above, Class_Name and Constructor_Name are the same identifier.

Initializers can also be specified if the object is created as a dynamic variable.

```
BankAccount *myAcct; myAcct = new BankAccount (300, 4.2);
```