```
C:\examples\app>Ejb
Initializing jdb ...
> watch Account.balance
Deferring watch modification of Account.balance.
It will be set after the class is Loaded.
>
```

# Fig. E.18 | Setting a watch on Account's balance field.

ated with an initial balance of $50.00 and a reference to the Account object is assigned to the local variable object (line 9, Fig. E.1). Recall from Fig. 3.8 that when the constructor for this object runs, if parameter initialBalance is greater than 0.0, instance variable balance is assigned the value of parameter initialBalance. The debugger notifies you that the value of balance will be set to 50.0.

```
> run AccountTest
run AccountTest
Set uncaught java.lang.Throwable
Set deferred uncaught java.lang.Throwable
>
VM Started: Set deferred watch modification of Account.balance
Field (Account.balance) is 0.0, will be 50.0: "thread-main",
Account.<init>() , line=16 bci=17
16
this.balance = balance; // assign it to instance variable balance
main[1]
```

# Fig. E.19 | AccountTest stops when account is created and its balance field will be modified.

+   4. Adding money to the account. Type cont to continue executing the application. The application executes normally before reaching the code on line 15 of Fig. E.1 that calls Account method credit to raise the Account object's balance by a specified amount. The debugger notifies you that instance variable balance will change (Fig. E.20). Although line 15 of class AccountTest calls method deposit, line 23 (Fig. 3.8) in Account's method deposit actually changes the value of balance.

```
main[1] cont
> initial account balance: $50.00
adding 25.00 to account balance

Field (Account.balance) is 50.0, will be 75.0: "thread-main",
Account.deposit(), line=23 bci=13
23
balance = balance + depositAmount; // add it to the balance
main[1]
```

# Fig. E.20 | Changing the value of balance by calling Account method credit.