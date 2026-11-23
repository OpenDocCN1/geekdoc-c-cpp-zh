# DISPLAY 10.9 A SavingsAccount Derived Class (part 2 of 2)

```
39 }
40 set(new_dollars, new_cents, get_rate());
41
42 void SavingsAccount::withdraw(int dollars, int cents)
43 {
44 double balance = get_balance();
45 balance -= dollars;
46 balance -= (static_cast<double>(cents) / 100);
47 int new_dollars = static_cast<int>(balance);
48 int new_cents = static_cast<int>((balance - new_dollars) * 100);
49 set(new_dollars, new_cents, get_rate());
```

> The withdraw function subtracts the amount from the balance and changes the member variables via the set function

# Screen Output

Account balance $100.50
Interest rate 5.50%.
Depositing $10.25.
Account balance $110.75
Interest rate 5.50%
Withdrawing $11.80.
Account balance $98.95
Interest rate 5.50%

```
//Create a new CD with $1000, 6% interest, 180 days to maturity
CDAccountnewCD(1000, 0, 6.0, 180);
newCD.deposit(100.50);
days_to_maturity = newCD.get_days_to_maturity ();
//Returns 180
balance = newCD.get_balance ();
//Returns 1100.50
```

This short example has only scratched the surface of what is possible using inheritance. Additional details are described in Chapter 15. While it does take some effort to learn how to effectively design classes using inheritance, the effort will pay off in the long run. You will end up writing less code that is easier to understand and maintain than code that does not use inheritance.