```
public string Name { get; set; } // auto-implemented property
private decimal balance; // instance variable

// Account constructor that receives two parameters
public Account(string accountName, decimal initialBalance)
{
    Name = accountName;
    Balance = initialBalance; // Balance's set accessor validates
}

// Balance property with validation
public decimal Balance
{
    get
    {
        return balance;
    }
    private set // can be used only within the class
    {
        // validate that the balance is greater than 0.0; if it's not,
        // instance variable balance keeps its prior value
        if (value > 0.0m) // m indicates that 0.0 is a decimal literal
        {
            balance = value;
        }
    }
}

// method that deposits (adds) only a valid amount to the balance
public void Deposit(decimal depositAmount)
{
    if (depositAmount > 0.0m) // if the depositAmount is valid
    {
        Balance = Balance + depositAmount; // add it to the balance
    }
}
```

Fig. 4.11 | Account class with a decimal instance variable balance and a Balance property and deposit method that each perform validation. (Part 2 of 2).

# Account Class Two-Parameter Constructor

It's common for someone opening an account to deposit money immediately, so the constructor (lines 10–14) now receives a second parameter—initialBalance of type decimal that represents the starting balance. Line 13 assigns initialBalance to the property Balance, invoking Balance's set accessor to ensure that the initialBalance argument is valid before assigning a value to the instance variable balance.

# Account Property Balance

Property Balance (lines 17–32) of type decimal provides a get accessor, which allows clients of the class to access a particular Account object's balance. The property also provides a set accessor.