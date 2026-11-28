# Figure F-6

PersonInfo
- customerName : string
- customerAddress : string
- customerCity : string
- customerState : string
- customerZip : string
+ PersonInfo(name : string, address : string, city : string, state : string, zip : string)
+ getName() : string
+ getAddress() : string
+ getCity() : string
+ getState() : string
+ getZip() : string

Suppose we also have the `BankAccount` class shown in Figure F-7, which holds the balance of a bank account, and can perform operations such as making deposits and withdrawals.

# Figure F-7

BankAccount
- balance : double
- interestRate : double
- interest : double
+ BankAccount(startBalance : double, intRate : double) :
+ deposit(amount : double) : void
+ withdraw(amount : double) : void
+ addInterest() : void
+ getBalance() : double
+ getInterest() : double