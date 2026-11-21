7. Following the `WriteLine()` statement that displays the `BankLoan` object data, insert two `WriteLine()` statements that display the `CarLoan` object's data.

```
Console.WriteLine("Loan #{0} for {1} is for {2}",
aCarLoan.LoanNumber, aCarLoan.LastName,
aCarLoan.LoanAmount.ToString("C2"));
```

```
Console.WriteLine("Loan #{0} is for {1} {2}",
aCarLoan.LoanNumber, aCarLoan.Year,
aCarLoan.Make);
```

8. Save the program, then compile and execute it. The output looks like Figure 8-39. The CarLoan object correctly uses its own fields and properties as well as those of the parent BankLoan class.

![](bbox=[0.2, 0.35, 0.65, 0.48])

Figure 8-39 Output of the DemoCarLoan program

# USING BASE CLASS MEMBERS IN A DERIVED CLASS

In the previous sections, you created `BankLoan()` and `CarLoan()` classes and objects. Suppose the bank adopts new rules as follows:

+   » No regular loan will be made for less than $5000.
+   » No car loan will be made for any car older than model year 2006.
+   » Although BankLoans might have larger loan numbers, CarLoans will have loan numbers that are no more than three digits. If a larger loan number is provided, the program will use only the last three digits for the loan number.

# To implement the new CarLoan rules:

+   1. Open the DemoCarLoan.cs file and immediately save it as **DemoCarLoan2.cs**. Also change the class name from DemoCarLoan to DemoCarLoan2.

+   2. Within the `BankLoan` class, add a new constant that represents the minimum loan value.
+   
+   ```csharp
+   public const double MINIMUM_LOAN = 5000;
+   ```

+   3. Replace the auto-implemented property for `LoanAmount` in the `BankLoan` class with standard `get` and `set` accessors as follows. This change ensures that no loan is made for less than the minimum allowed value.