There is a hidden responsibility as well. We need to be able to find out how much money is in the account.

**Get balance.**

# Step 2 Specify the public interface.

We need to supply the public parameter variables and determine which methods are accessors and mutators.

To deposit or withdraw money, one needs to know the amount of the deposit or withdrawal:

```
```
def deposit(self, amount) :
def withdraw(self, amount) :
```
```

To add interest, one needs to know the interest rate that is to be applied:

```
```
def addInterest(self, rate) :
```
```

Clearly, all these methods are mutators because they change the balance.

Finally, we have

```
```
def getBalance(self) :
```
```

This method is an accessor because inquiring about the balance does not change it.

Now we move on to the constructor. The constructor should accept the initial balance of the account. But it can also be useful to allow for an initial zero balance using a default argument (see Special Topic 9.1).

Here is the complete public interface:

+   - Constructor

```
```
def __init__(self, initialBalance = 0.0) :
```
```

+   - Mutators

```
```
def deposit(self, amount) :
def withdraw(self, amount) :
def addInterest(self, rate) :
```
```

+   - Accessors

```
```
def getBalance(self) :
```
```

# Step 3 Document the public interface.

```
```
## A bank account has a balance that can be changed by deposits and withdrawals.
##
class BankAccount :
    # Constructs a bank account with a given balance.
    # @param initialBalance the initial account balance (default = 0.0)
    def __init__(self, initialBalance = 0.0) :
    # Deposits money into this account.
    # @param amount the amount to deposit
    def deposit(self, amount) :
    # Makes a withdrawal from this account, or charges a penalty if
    # sufficient funds are not available.
    # @param amount the amount of the withdrawal
    def withdraw(self, amount) :
    # Adds interest to this account.
    # @param rate the interest rate in percent
```
```