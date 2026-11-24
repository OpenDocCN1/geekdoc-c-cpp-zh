# Programming Tip 2.4

# Don't Wait to Convert

When obtaining numerical values from input, you should convert the string representation to the corresponding numerical value immediately after the input operation.

Obtain the string and save it in a temporary variable that is then converted to a number by the next statement. Don't save the string representation and convert it to a numerical value every time it's needed in a computation:

```
unitPrice = input("Enter the unit price: ")
price = float(unitPrice)  # Bad style
price = 12 * float(unitPrice)  # Bad style
```

It is bad style to repeat the same computation multiple times. And if you wait, you could forget to perform the conversion.

Instead, convert the string input immediately to a number:

```
unitPriceInput = input("Enter the unit price: ")
unitPrice = float(unitPriceInput)  # Do this immediately after reading the input
price1 = unitPrice
price2 = 12 * unitPrice
```

Or, even better, combine the calls to input and float in a single statement:

```
unitPrice = float(input("Enter the unit price: "))
```

The string returned by the input function is passed directly to the float function, not saved in a variable.

# HOW TO 2.1

# Writing Simple Programs

This How To shows you how to turn a problem statement into pseudocode and, ultimately, a Python program.

**Python Statement** Write a program that simulates a vending machine. A customer selects an item for purchase and inserts a bill into the vending machine. The vending machine dispenses the purchased item and gives change. Assume that all item prices are multiples of 25 cents, and the machine gives all change in dollar coins and quarters. Your task is to compute how many coins of each type to return.

# Step 1

Understand the problem: What are the inputs? What are the desired outputs?

+   - In this problem, there are two inputs:
+     - The denomination of the bill that the customer inserts
+     - The price of the purchased item

![](bbox=[0.56, 0.75, 0.88, 0.93])

A vending machine takes bills and gives change in coins.