Notice that we only defined functions and data that specifically relate to savings accounts, in this case, functions to deposit and withdraw money. We don't need to redefine all of the variables and functions relating to bank accounts—such as storing the interest rate, dollars, cents, or defining the update() function—because those members will be inherited from the BankAccount class and are automatically created when we construct a SavingsAccount object. For example, if we create a SavingsAccount object, we could invoke the following functions:

```
```cpp
SavingsAccount account(100, 50, 5.5);
account.deposit(10,25);
account.output(cout);
```
```

In this example, inheritance allowed us to reuse code defined in the parent class from the context of the derived class. Moreover, if we later change one of BankAccount's functions—such as update()—then the new code automatically will be used from the context of its derived classes when the program is recompiled and linked. An implementation of the SavingsAccount class along with a main function to test the deposit and withdraw functions is given in Display 10.9. For simplicity, we have left verification out of the deposit and withdraw functions, for example, checking for negative amounts, but you should be able to add them easily with some if statements.

Once the SavingsAccount class is defined we can go one step further and derive more specialized classes from the SavingsAccount. For example, to define the CD account class we need a new private member variable to store the days until maturity and define functions to access this variable:

```
```cpp
class CDAccount : public SavingsAccount
{
    public:
    CDAccount(int dollars, int cents, double rate,
              int days_to_maturity);
    /*Other constructors would normally go here*/
    int get_days_to_maturity();
    //Returns the number of days until the CD matures
    void decrement_days_to_maturity();
    //Subtracts one from the days_to_maturity variable
    private:
    int days_to_maturity; //Days until the CD matures
};
```
```

Once again, we only defined functions and data that specifically relate to CD accounts, in this case, storing and manipulating the number of days to maturity. We don't need to redefine all of the variables and functions relating to bank accounts or savings accounts because those members will be inherited from the parent classes. For example, once the functions in the CDAccount class are implemented, we could invoke the following functions from the CDAccount object: