A declaration for a method that receives two or more arguments must list the type for each parameter separately, even if the parameters have the same type.

If two method parameters are of the same type—for example, two doubles—passing arguments to a method in the wrong order results in a logical error. If a method expects parameters of diverse types, then passing arguments in reverse order constitutes a syntax error.

In Figure 7-9, two parameters (`saleAmount` and `taxRate`) appear within the parentheses in the method header. A comma separates the parameters, and each parameter requires its own named type (in this case, both parameters are of type `double`) and an identifier. When you pass values to the method in a statement such as `DisplaySalesTax(myPurchase, localRate);`, the first value passed will be referenced as `saleAmount` within the method, and the second value passed will be referenced as `taxRate`. Therefore, it is very important that arguments be passed to a method in the correct order. The following call results in output stating that “The tax on $200.00 at 10.00% is $20.00”:

```
DisplaySalesTax(200.00, 0.10);
```

However, the following call results in output stating that “The tax on $0.10 at 20,000.00% is $20.00”, which is clearly incorrect.

```
DisplaySalesTax(0.10, 200.00);
```

You can write a method to take any number of parameters in any order. When you call the method, however, the arguments you send to it must match (in both number and type) the parameters listed in the method declaration. Thus, a method to compute an automobile salesperson’s commission might require arguments such as an integer value of a sold car, a `double` percentage commission rate, and a character code for the vehicle type. The correct method will execute only when three arguments of the correct types are sent in the correct order.

# & Writing Methods That Require Multiple Arguments

+   1. The following is a usable C# method header:
+   public static void MyMethod(double amt, sum)

+   2. The following is a usable C# method header:
+   private void MyMethod2(int x, double y)

+   3. The following is a usable C# method header:
+   static void MyMethod3(int id, string name, double rate)

The false statement is #1. In a method header, each parameter must have a data type, even if the data types for all the parameters are the same. The header in #2 does not contain the keyword static, but that is optional. Likely, the header in #3 does not contain an accessibility indicator, but that is optional as well.