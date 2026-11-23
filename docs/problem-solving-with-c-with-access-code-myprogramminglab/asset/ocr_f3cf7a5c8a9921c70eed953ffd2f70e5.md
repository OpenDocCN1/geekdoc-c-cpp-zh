# DISPLAY 10.6 Class with Constructors (part 3 of 3)

```
if ((dollars < 0) || (rate < 0))
{
    cout << "Illegal values for money or interest rate.\n";
    exit(1);
}
balance = dollars;
interest_rate = rate;
}
BankAccount::BankAccount( ) : balance(0), interest_rate(0.0)
{
    //Body intentionally empty
}
```

<Definitions of the other member functions are the same as in Display 10.5.

# Screen Output

```
account1 initialized as follows:
Account balance $100.00
Interest rate 2.30%
account2 initialized as follows:
Account balance $0.00
Interest rate 0.00%
account1 reset to the following:
Account balance $999.99
Interest rate 5.50%
```

# Constructor

A constructor is a member function of a class that has the same name as the class. A constructor is called automatically when an object of the class is declared. Constructors are used to initialize objects. A constructor must have the same name as the class of which it is a member.

The constructor with no parameters in Display 10.6 deserves some extra discussion since it contains something we have not seen before. For reference, we reproduce the defining of the constructor with no parameters: