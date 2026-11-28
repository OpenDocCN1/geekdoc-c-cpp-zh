# Public Member Functions

Table 7-3 lists the public member functions in the class.

| Function | Description |
| :--- | :--- |
| constructor | Takes arguments to be initially stored in the `balance` and `intRate` members. The default value for the balance is zero and the default value for the interest rate is 0.045. |
| makeDeposit | Takes a `double` argument that is the amount of the deposit. This argument is added to `balance`. |
| withdraw | Takes a `double` argument that is the amount of the withdrawal. This value is subtracted from the balance, unless the withdrawal amount is greater than the balance. If this happens, the function reports an error. |
| calcInterest | Takes no arguments. This function calculates the amount of interest for the current period, stores this value in the interest member, and then adds it to the balance member. |
| getBalance | Returns the current balance (stored in the `balance` member). |
| getInterest | Returns the interest earned for the current period (stored in the `interest` member). |
| getTransactions | Returns the number of transactions for the current period (stored in the `transactions` member). |

# The Class Declaration

The following listing shows the class declaration.

**Contents of Account.h**

```
```cpp
// Account.h is the Account class specification file.
class Account
{
   private:
      double balance;
      double intRate;
      double interest;
      int transactions;
   public:
      // Constructor
      Account(double rate = 0.045, double bal = 0.0)
      {
         balance = bal; intRate = rate;
         interest = 0.0; transactions = 0;
      }
      void makeDeposit(double amount)
      {
         balance += amount;
         transactions++;
      }
      bool withdraw(double amount); // Defined in account.cpp
```
```