
## Don't Use Type Tests

Some programmers use specific type tests in order to implement behavior that varies with each class:

```
if isinstance(q, ChoiceQuestion) : # Don't do this.
    # Do the task the ChoiceQuestion way:
elif isinstance(q, Question) :
    # Do the task the Question way:
```

This is a poor strategy. If a new class such as NumericQuestion is added, then you need to revise all parts of your program that make a type test, adding another case:

```
elif isinstance(q, NumericQuestion) :
    # Do the task the NumericQuestion way.
```

In contrast, consider the addition of a class NumericQuestion to our quiz program. Nothing needs to change in that program because it uses polymorphism, not type tests.

Whenever you find yourself trying to use type tests in a hierarchy of classes, reconsider and use polymorphism instead. Declare a method doTheTask in the superclass, override it in the subclasses, and call

```
q.doTheTask()
```

## Developing an Inheritance Hierarchy

When you work with a set of classes, some of which are more general and others more specific, you want to organize them into an inheritance hierarchy. This enables you to process objects of different classes in a uniform way.

## Problem Statement

- Simulate a bank that offers customers the following account types:
- A savings account that earns interest. The interest compounds monthly and is computed on the minimum monthly balance.
- A checking account that has no interest, gives you three free withdrawals per month, and charges a $1 transaction fee for each additional withdrawal.

The program will manage a set of accounts of both types, and it should be structured so that other account types can be added without affecting the main processing loop. Supply a menu

```
Deposit | Withdraw | Month end | Quit
```

For deposits and withdrawals, query the account number and amount. Print the balance of the account after each transaction.

In the “Month end” command, accumulate interest or clear the transaction counter, depending on the type of the bank account. Then print the balance of all accounts.

## Step 1 List the classes that are part of the hierarchy.

In our case, the problem description yields two classes: SavingsAccount and CheckingAccount. Of course, you could implement each of them separately. But that would not be a good idea because the classes would have to repeat common functionality, such as updating an account balance. We need another class that can be responsible for that common functionality. The problem statement does not explicitly mention such a class. Therefore, we need to discover it. Of course, in this case, the solution is simple. Savings accounts and checking accounts are special cases of a bank account. Therefore, we will introduce a common superclass BankAccount.

## Step 2 Organize the classes into an inheritance hierarchy.

Draw an inheritance diagram that shows super- and subclasses. Here is one for our example:

![](img/750b92790cdabe8df976962ba8bc905d_554_0.png)

## Step 3 Determine the common responsibilities.

In Step 2, you will have identified a class at the base of the hierarchy. That class needs to have sufficient responsibilities to carry out the tasks at hand. To find out what those tasks are, write pseudocode for processing the objects.

- For each user command
- If it is a deposit or withdrawal
  - Deposit or withdraw the amount from the specified account.
  - Print the balance.
- If it is month end processing
  - For each account
    - Call month end processing.
    - Print the balance.

From the pseudocode, we obtain the following list of common responsibilities that every bank account must carry out:

- Deposit money.
- Withdraw money.
- Get the balance.
- Carry out month end processing.

## Step 4 Decide which methods are overridden in subclasses.

For each subclass and each of the common responsibilities, decide whether the behavior can be inherited or whether it needs to be overridden. Be sure to declare any methods that are inherited or overridden in the base of the hierarchy.

```
## A bank account has a balance and a mechanism for applying interest or fees at
# the end of the month.
#
class BankAccount :
    ## Constructs a bank account with zero balance.
    #
    def __init__(self) :
        ...
    ## Makes a deposit into this account.
    # @param amount the amount of the deposit
    #
    def deposit(self, amount) :
```

```
## Makes a withdrawal from this account, or charges a penalty if
# sufficient funds are not available.
# @param amount the amount of the withdrawal
def withdraw(self, amount) :
    ...

## Carries out the end of month processing that is appropriate
# for this account.
def monthEnd(self) :
    ...

## Gets the current balance of this bank account.
# @return the current balance
def getBalance(self) :
    ...
```

The SavingsAccount and CheckingAccount classes both override the monthEnd method. The SavingsAccount class must also override the withdraw method to track the minimum balance. The CheckingAccount class must update a transaction count in the withdraw method.

## Step 5 Define the public interface of each subclass.

Typically, subclasses have responsibilities other than those of the superclass. List those, as well as the methods that need to be overridden. You also need to specify how the objects of the subclasses should be constructed.

In this example, we need a way of setting the interest rate for the savings account. In addition, we need to specify constructors and overridden methods.

```
## A savings account earns interest on the minimum balance.
class SavingsAccount(BankAccount) :
    ## Constructs a savings account with a zero balance.
    def __init__(self) :
        ...
```

```
## Sets the interest rate for this account.
# @param rate the monthly interest rate in percent
def setInterestRate(rate) :
    ...
```

```
# These methods override superclass methods.
def withdraw(self, amount) :
    ...

def monthEnd(self) :
    ...
```

```
## A checking account has a limited number of free deposits and withdrawals.
class CheckingAccount(BankAccount) :
    ## Constructs a checking account with a zero balance.
    def __init__(self) :
        ...
```

```
# These methods override superclass methods.
def withdraw(self, amount) :
    ...
def monthEnd(self) :
    ...
```

## Step 6 Identify instance variables.

List the instance variables for each class. If you find an instance variable that is common to all classes, be sure to define it in the base of the hierarchy.
All accounts have a balance. We define the instance variable _balance in the BankAccount superclass that stores that value as a float.
The SavingsAccount class needs to store the interest rate. It also needs to store the minimum monthly balance, which must be updated by all withdrawals. These will be stored as floating-point values in the instance variables _interestRate and _minBalance.
The CheckingAccount class needs to count the withdrawals, so that the charge can be applied after the free withdrawal limit is reached. We define the instance variable _withdrawals in the CheckingAccount subclass for that value.

## Step 7 Implement constructors and methods.

The methods of the BankAccount class update or return the balance.

```python
class BankAccount :
    def __init__(self) :
        self._balance = 0.0
    def deposit(self, amount) :
        self._balance = self._balance + amount
    def withdraw(self, amount) :
        self._balance = self._balance - amount
    def getBalance(self) :
        return self._balance
```

At the level of the BankAccount superclass, we can say nothing about end of month processing because it depends on the type of account. Thus, this method will have to be implemented by each subclass to carry out the processing appropriate for that type of account. We choose to make that method do nothing:

```
def monthEnd(self) :
    return
```

It would also be appropriate to have this method raise the NotImplementedError exception. That would indicate that the method is abstract (see Special Topic 10.4) and should be overridden in a subclass:

```
def monthEnd(self) :
    raise NotImplementedError
```

In the withdraw method of the SavingsAccount class, the minimum balance is updated. Note the call to the superclass method:

```
def withdraw(self, amount) :
    super().withdraw(amount)
    balance = self.getBalance()
    if balance < self._minBalance :
        self._minBalance = balance
```
