You already have used the Message property to obtain information about an Exception. Another useful Exception property is the StackTrace property. When you catch an Exception, you can print the value of StackTrace to display a list of methods in the call stack so you can determine the location of the Exception.

The StackTrace property can be a useful debugging tool. When your program stops abruptly, it is helpful to discover in which method the Exception occurred. Often, you do not want to display a StackTrace property in a finished program; the typical end user has no interest in the cryptic messages that would be printed. However, while you are developing a program, using StackTrace can help you diagnose your program's problems.

# A CASE STUDY: USING StackTrace

As an example of when StackTrace can be useful, consider the Tax class in Figure 9-25. Suppose your company has created or purchased this class to make it easy to calculate tax rates on products sold. For simplicity, assume that only two tax rates are in effect—6% for sales of $20 or less and 7% for sales over $20. The Tax class would be useful for any programmer who wrote a program involving product sales, except for one flaw: in the shaded statement, the subscript is erroneously set to 2 instead of 1 for the higher tax rate. If this subscript is used with the taxRate array in the next statement, it will be out of bounds.

```
public class Tax
{
   private static double[] taxRate = {0.06, 0.07};
   private static double CUTOFF = 20.00;
   public static double DetermineTaxRate(double price)
   {
      int subscript;
      double rate;
      if(price <= CUTOFF)
         subscript = 0;
      else
         subscript = 2;
      rate = taxRate[subscript];
      return rate;
   }
}
```

Assume your company has also created a revised PriceList class, as shown in Figure 9-26. This class is similar to the one in Figure 9-20, except that it includes a tax calculation in the shaded statement.