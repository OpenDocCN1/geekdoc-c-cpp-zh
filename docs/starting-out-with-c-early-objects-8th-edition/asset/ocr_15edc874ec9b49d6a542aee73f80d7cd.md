```
24
25 void calcInterest()
26 {   interest = balance * intRate;
27     balance += interest;
28   }
29
30   double getBalance()
31   {   return balance;
32   }
33
34   double getInterest()
35   {   return interest;
36   }
37
38   int getTransactions()
39   {   return transactions;
40   }
41 };
```

# The withdraw Member Function

The only member function not defined inline in the class declaration is withdraw. The purpose of that function is to subtract the amount of a withdrawal from the balance member. If the amount to be withdrawn is greater than the current balance, however, no withdrawal is made. The function returns true if the withdrawal is made or false if there is not enough in the account.

# Contents of Account.cpp

```
1 // Account.cpp is the Account class function implementation file.
2 #include "Account.h"
3
4 bool Account::withdraw(double amount)
5 {
6   if (balance < amount)
7     return false;   // Not enough in the account
8   else
9   {
10    balance -= amount;
11    transactions++;
12    return true;
13   }
14 }
```

# The Class Interface

The balance, intRate, interest, and transactions member variables are private, so they are hidden from the world outside the class. This is because a programmer with direct access to these variables might unknowingly commit any of the following errors:

+   - A deposit or withdrawal might be made without the transactions member being incremented.
+   - A withdrawal might be made for more than is in the account. This will cause the balance member to have a negative value.