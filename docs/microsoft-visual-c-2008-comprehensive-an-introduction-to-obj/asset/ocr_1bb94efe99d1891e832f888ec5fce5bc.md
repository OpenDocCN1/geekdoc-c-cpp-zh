```
public double LoanAmount
{
    set
    {
        if(value < MINIMUM_LOAN)
            loanAmount = MINIMUM_LOAN;
        else
            loanAmount = value;
    }
    get
    {
        return loanAmount;
    }
}
```

+   4. Within the BankLoan class, change the access modifier of loanAmount from private to protected. You do so to enable the CarLoan child class to change the loanAmount to 0 if a car year is older than 2006. If the child class had to use the public property to change the loan value, the value would become equal to MINIMUM_LOAN instead of 0.

+   5. Within the CarLoan class, add two new constants to hold the earliest year for which car loans will be given and the lowest allowed loan number.
+   
+   private const int EARLIEST_YEAR = 2006;
+   private const int LOWEST_INVALID_NUM = 1000;

+   6. Also within the CarLoan class, replace the existing auto-implemented Year property with one that contains coded get and set accessors. The Year property set accessor not only sets the year field, it sets loanAmount to 0 when a car's year is less than 2006.
+   
+   public int Year
+   {
+       set
+       {
+           if(value < EARLIEST_YEAR)
+           {
+               year = value;
+               loanAmount = 0;
+           }
+           else
+               year = value;
+       }
+       get
+       {
+           return year;
+       }
+   }

If loanAmount was private in the parent BankLoan class, you would not be able to set its value in the child CarLoan class, as you do here. You could use the public property