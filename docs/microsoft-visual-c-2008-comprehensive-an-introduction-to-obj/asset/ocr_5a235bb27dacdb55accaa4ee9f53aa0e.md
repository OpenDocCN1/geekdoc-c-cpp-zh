![](bbox=[0.02, 0.1, 0.47, 0.21])

Figure 8-38 Output of the DemoBankLoan program

# EXTENDING A CLASS

Next, you will create a class named CarLoan. A CarLoan “is a” type of BankLoan. As such, it has all the attributes of a BankLoan, but it also has the year and make of the car that the customer is using as collateral for the loan. Therefore, CarLoan is a subclass of BankLoan.

To create the CarLoan class that extends the BankLoan class:

+   1. Save the DemoBankLoan.cs file as **DemoCarLoan.cs**. Change the DemoBankLoan class name to DemoCarLoan. Position your cursor after the closing brace for the BankLoan class, press **Enter** to start a new line, and begin the definition of the CarLoan class. It extends BankLoan and contains two fields: year and make.

```
class CarLoan : BankLoan
{
    private int year;
    private string make;
}
```

+   2. Include properties for the fields you created in Step 1.

```
public int Year {get; set;}
public string Make {get; set;}
```

+   3. Add a closing curly brace for the class. Save the program, compile it, and correct any errors.

+   4. Modify the DemoBankLoan class to include a CarLoan object. First, change the name of the class from DemoBankLoan to DemoCarLoan.

+   5. Within the Main() method, just after the declaration of the BankLoan object, declare a CarLoan as follows:

```
CarLoan aCarLoan = new CarLoan();
```

+   6. After the three property assignments for the BankLoan object, insert five assignment statements for the CarLoan object.

```
aCarLoan.LoanNumber = 3358;
aCarLoan.LastName = "Jansen";
aCarLoan.LoanAmount = 20000.00;
aCarLoan.Make = "Ford";
aCarLoan.Year = 2005;
```