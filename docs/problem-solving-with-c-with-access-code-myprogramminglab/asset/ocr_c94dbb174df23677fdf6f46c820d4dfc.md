```
double BankAccount::get_balance()
{
    return balance;
}

double BankAccount::get_rate()
{
    return interest_rate;
}

//Uses iostream:
// void BankAccount::output(ostream& outs)
{
    outs.setf(ios::fixed);
    outs.setf(ios::showpoint);
    outs.precision(2);
    outs << "Account balance $ " << balance << endl;
    outs << "Interest rate " << interest_rate << " %" << endl;
}
```

Stream parameter that can be replaced either with cout or with a file output stream

# Sample Dialogue

```
Start of Test:
account1 initial statement:
Account balance $123.99
Interest rate 3.00%
account1 with new setup:
Account balance $100.00
Interest rate 5.00%
account1 after update:
Account balance $105.00
Interest rate 5.00%
account2:
Account balance $105.00
Interest rate 5.00%
```

```
{
    account1.balance = account1.balance +
    account1.fraction(account1.interest_rate) * account1.balance;
}
```

Notice that the call to the member function fraction is handled in the same way in this regard as the references to the member variables.