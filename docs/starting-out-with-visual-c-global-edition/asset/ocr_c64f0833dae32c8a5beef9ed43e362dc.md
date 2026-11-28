+   9.8 How do you make a property read only?
+   9.9 What will happen if you try to assign a value to a read-only property?
+   9.10 What is stale data?

# # 9.3 Parameterized Constructors and Overloading

**CONCEPT:** A constructor that accepts arguments is known as a parameterized constructor. A class can have multiple versions of the same method, which are known as overloaded methods.

Constructors can accept arguments in the same way as other methods. A constructor that accepts arguments is known as a parameterized constructor because it has parameter variables. When a class has a parameterized constructor, you can pass initialization values to the constructor when you create an object. In Tutorial 9-3, you write a class that simulates a bank account. The class's constructor will accept an argument that specifies the account's starting balance.

# ## Tutorial 9-3: Creating and Using the BankAccount Class

![](bbox=[0.13, 0.47, 0.2, 0.57])

In this tutorial, you will write a class named `BankAccount` that simulates a bank account. When you create an instance of the class, you pass the account's starting balance as an argument to the constructor. The class will have a `Deposit` method that adds an amount to the balance and a `Withdraw` method that subtracts an amount from the balance. The class will also have a read-only `Balance` property that reports the account's balance.

The `BankAccount` class is part of the **Account Simulator** application, which has already been started for you. Figure 9-15 shows the application's form. When the completed application runs, it creates a `BankAccount` object with a starting balance of $1,000.00. The balance is displayed in the `balanceLabel` control. If you want to make a deposit, you can enter the amount into the `depositTextBox` and click the `Deposit` button. If you want to make a withdrawal, you can enter the amount into the `withdrawTextBox` and click the `Withdraw` button. Each time you perform one of these actions, the new account balance is displayed.

# **Figure 9-15** The Account Simulator application's form

![](bbox=[0.25, 0.71, 0.9, 0.95])