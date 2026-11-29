# Adding the Constructor to Class Account's UML Class Diagram

The UML class diagram of Fig. 4.10 models class Account of Fig. 4.8, which has a constructor with a string accountName parameter. The UML models constructors as operations in the third compartment of a class diagram. To distinguish a constructor from the class's other operations, the UML requires that the word “constructor” be enclosed in guillemets (« and ») and placed before the constructor’s name. It's customary to list constructors before other operations in the third compartment. In Fig. 4.14, you'll see a class diagram with both a constructor and an operation in the third compartment.

![](bbox=[0.34, 0.265, 0.66, 0.345])

Fig. 4.10 | UML class diagram for Account class of Fig. 4.8.

# 4.9 Account Class with a Balance; Processing Monetary Amounts

In this section, we'll declare an Account class that maintains an Account's balance in addition to its name. Most account balances are not whole numbers (such as 0, –22 and 1024), rather they're numbers that include a decimal point, such as 99.99 or –20.15. For this reason, class Account represents the account balance using type decimal, which is designed to precisely represent numbers with decimal points, specifically monetary amounts.

# 4.9.1 Account Class with a decimal Instance Variable

A typical bank services many accounts, each with its own balance, so our next Account class (Fig. 4.11) maintains a bank account's

+   - name—as the auto-implemented Name property (line 6)—and
+   - balance—as the private decimal instance variable balance (line 7) and a corresponding public Balance property (lines 17–32). We use a fully implemented Balance property here so we can ensure that the set accessor's argument is valid before assigning it to the balance instance variable.

A decimal instance variable is initialized to zero by default. Every instance (i.e., object) of class Account contains its own name and balance.

```
1 // Fig. 4.13: Account.cs
2
3 // Account class with a balance and a Deposit method.
4
5 class Account
6 {
```

Fig. 4.11 | Account class with a decimal instance variable balance and a Balance property and Deposit method that each perform validation. (Part 1 of 2.)