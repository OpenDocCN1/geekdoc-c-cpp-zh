```
for (int i = 0; i < length / 2; i++)
    if (str[i] != str[length - 1 - i])
        return false;
return true;
}
```

# EXAMPLE 6-7 (CABLE COMPANY)

Chapter 4 contains a program to calculate the bill for a cable company. In that program, all of the programming instructions are packed in the function main. Here, we rewrite the same program using user-defined functions, further illustrating structured programming.

Because there are two types of customers, residential and business, the program contains two separate functions: one to calculate the bill for residential customers and one to calculate the bill for business customers. Both functions calculate the billing amount and then return the billing amount to the function main. The function main prints the amount due. Let us call the function that calculates the residential bill residential and the function that calculates the business bill business. The formulas to calculate the bills are the same as before.

Function residential: To compute the residential bill, you need to know the number of premium channels to which the customer subscribes. Based on the number of premium channels, you can calculate the billing amount. After calculating the billing amount, the function returns the billing amount using the return statement. The following four steps describe this function:

+   a. Prompt the user for the number of premium channels.
+   b. Read the number of premium channels.
+   c. Calculate the amount due.
+   d. Return the amount due.

This function contains a statement to prompt the user to enter the number of premium channels (Step a) and a statement to read the number of premium channels (Step b). Other items needed to calculate the billing amount, such as the cost of basic service connection and bill processing fees, are defined as named constants (before the definition of the function main). Therefore, to calculate the billing amount, this function does not need to get any value from the function main. This function, therefore, has no parameters.

From the previous discussion, it follows that the function residential requires local variables to store both the number of premium channels and the billing amount. This function needs only these two local variables to calculate the billing amount: