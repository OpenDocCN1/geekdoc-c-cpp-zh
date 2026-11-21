Figure 6-8 shows a complete program called UseTaxMethod. It uses the DisplaySalesTax() method twice, first with a variable argument, and then with a constant argument. The program's output appears in Figure 6-9.

```
using System;
public class UseTaxMethod
{
    public static void Main()
    {
        double myPurchase = 12.99;
        DisplaySalesTax(myPurchase);
        DisplaySalesTax(35.67);
    }
    public static void DisplaySalesTax(double saleAmount)
    {
        double tax;
        const double RATE = 0.07;
        tax = saleAmount * RATE;
        Console.WriteLine("The tax on {0} is {1}",
            saleAmount.ToString("C"), tax.ToString("C"));
    }
}
```

Figure 6-8 Complete program using the DisplaySalesTax() method two times

![](bbox=[0.02, 0.605, 0.48, 0.755])

Figure 6-9 Output of the UseTaxMethod program

> Now that you have seen how to write methods that accept an argument, you might guess that when you write Console.WriteLine("Hello") , the header for the called method is similar to public void WriteLine(string s). You might not know the parameter name the creators of C# have chosen, but you do know the method's return type, name, and parameter type. (If you use the IntelliSense feature of Visual Studio, you can discover the parameter name. See Appendix C for more details.)