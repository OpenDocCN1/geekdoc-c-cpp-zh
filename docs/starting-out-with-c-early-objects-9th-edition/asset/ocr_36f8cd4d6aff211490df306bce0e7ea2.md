Later in the program we might test the flag in the following way:

```
if (salesQuotaMet)
    cout << "You have met your sales quota!\n";
```

This code displays “You have met your sales quota!” if the bool variable salesQuotaMet
is true. Otherwise, it does not display anything. Notice that we did not have to use
the == operator to explicitly compare the salesQuotaMet variable with the value true.
The above code is equivalent to the following:

```
if (salesQuotaMet == true)
    cout << "You have met your sales quota!\n";
```

# Integer Flags

Integer variables may also be used as flags. This is because in C++ the value 0 is
considered false and any nonzero value is considered true. In the sales commission
program previously described, we could define the salesQuotaMet variable with the
following statement:

```
int salesQuotaMet = 0; // 0 means false
```

As before, we initialize the variable with 0, meaning false, because we do not yet know
if the sales quota has been met. After the sales have been calculated, we can use code
similar to the following:

```
if (sales >= QUOTA_AMOUNT)
    salesQuotaMet = 1; // 1 means true
```

Later in the program we could test the flag like this:

```
if (salesQuotaMet) // Any value other than 0 evaluates to true
    cout << "You have met your sales quota!\n";
```

This is equivalent to the following:

```
if (salesQuotaMet != 0)
    cout << "You have met your sales quota!\n";
```

# Checkpoint

+   4.5 Write an if statement that performs the following logic: If the value of variable
+   price is greater than 500, then assign 0.2 to the variable discountRate.

+   4.6 Write an if statement that multiplies payRate by 1.5 if hours is greater than 40.

+   4.7 Write an if statement that performs the following logic: If the variable sales is
+   greater than 50,000, then assign 0.25 to the commissionRate variable and assign
+   250 to the bonus variable.

+   4.8 TRUE or FALSE: Both of the following if statements perform the same
+   operation.

```
if (calls == 20)
    rate *= 0.5;
```

```
if (calls = 20)
    rate *= 0.5;
```