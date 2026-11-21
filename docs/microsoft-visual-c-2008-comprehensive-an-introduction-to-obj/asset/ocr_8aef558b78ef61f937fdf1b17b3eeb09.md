However, the following call results in output stating that “The tax on $0.10 is $20.00”, which is clearly incorrect.

```
DisplaySalesTax(0.10, 200.00);
```

> NOTE
> A declaration for a method that receives two or more arguments must include a separate parameter type for each parameter, even if the parameters have the same type.

Figure 6-11 shows a complete program that calls the DisplaySalesTax() method two times. Figure 6-12 shows the output.

```
using System;
public class UseTaxMethod2
{
    public static void Main()
    {
        double myPurchase = 239.11;
        double myRate = 0.10;
        DisplaySalesTax(myPurchase, myRate);
        DisplaySalesTax(16.55, 0.02);
    }
    public static void DisplaySalesTax(double saleAmount,
        double taxRate)
    {
        double tax;
        tax = saleAmount * taxRate;
        Console.WriteLine("The tax on {0} at {1} is {2}",
        saleAmount.ToString("C"),
        taxRate.ToString("P"), tax.ToString("C"));
    }
}
```

Figure 6-11 The UseTaxMethod2 program

![](bbox=[0.02, 0.76, 0.47, 0.9])

Figure 6-12 Output of the UseTaxMethod2 program