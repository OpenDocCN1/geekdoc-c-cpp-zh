```
Enter all, a12, a13, a21, a22, a23, a31, a32, a33:
1 2 0.5 1 0 5 1 4 5
Enter b1, b2, b3: 2 5 3
No solution
```

# **12.25 (New Account class)** An Account class was specified in Programming Exercise 9.3. Modify the Account class as follows:

+   - Assume that the interest rate is same for all accounts. So, the annualInterestRate property should be static.
+   - Add a new data field named name of the string type to store the name of the customer.
+   - Add a new constructor that constructs an account with the specified name, id, and balance.
+   - Add a new data field named transactions whose type is vector<Transaction> that stores the transaction for the accounts. Each vector is an instance of the Transaction class. The Transaction class is defined as shown in Figure 12.4.
+   - Modify the withdraw and deposit functions to add a transaction to the transactions vector.
+   - All other properties and functions are same as in Programming Exercise 9.3.

![](bbox=[0.108, 0.48, 0.755, 0.69])

FIGURE 12.4 The Transaction class describes a transaction for a bank account.

Write a test program that creates an Account with annual interest rate 1.5%, balance 1000, id 1122, and name George. Deposit $30, $40, $50 to the account and withdraw $5, $4, $2 from the account. Print account summary that shows account name, interest rate, balance, and all transactions.

# **12.26 (New Location class)** Revise Programming Exercise 10.17 to define the locateLargest function as

```
Location locateLargest(const vector<vector<double>> v);
```

Where v is vector representing a two-dimensional array. Write a test program that prompts the user to enter the number of rows and columns of a two-dimensional array and displays the location of the largest element in the array. A sample run is the same as in Programming Exercise 10.17.