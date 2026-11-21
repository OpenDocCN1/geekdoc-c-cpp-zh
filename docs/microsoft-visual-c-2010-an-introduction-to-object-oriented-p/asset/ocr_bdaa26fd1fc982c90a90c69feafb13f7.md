# Writing Methods That Require a Single Argument

+   1. When you write the declaration for a method that accepts a parameter, you need to include the parameter's data type within the method header.
+   2. When you write the declaration for a method that accepts a parameter, you need to include the identifier of the argument that will be sent to the method within the method header.
+   3. When you write the declaration for a method that accepts a parameter, you need to include a local identifier for the parameter within the method header.

The false statement is #2. When you write the definition for a method, you include the data type and a local parameter name within the parentheses of the method header, but you do not include the name of any argument that will be sent from a calling method. After all, the method might be invoked any number of times with any number of different arguments.

# Writing Methods That Require Multiple Arguments

A method can require more than one argument. You can pass multiple arguments to a method by listing the arguments within the call to the method and separating them with commas. For example, rather than creating a DisplaySalesTax() method that multiplies an amount by 0.07, you might prefer to create a more flexible method to which you can pass two values—the value on which the tax is calculated and the tax percentage by which it should be multiplied. Figure 7-9 shows a method that uses two such arguments.

```
public static void DisplaySalesTax(double saleAmount, double taxRate)
{
   double tax;
   tax = saleAmount * taxRate;
   Console.WriteLine("The tax on {0} at {1} is {2}",
      saleAmount.ToString("C"),
      taxRate.ToString("P"), tax.ToString("C"));
}
```

Figure 7-9 The DisplaySalesTax() method that takes two arguments