When you use a series of WriteLine() statements to display a list of variable values, the values are not right-aligned as you normally expect numbers to be. For example, the following code produces the unaligned output shown in Figure 2-8:

```
```csharp
int num1 = 4, num2 = 56, num3 = 789;
Console.WriteLine("{0}", num1);
Console.WriteLine("{0}", num2);
Console.WriteLine("{0}", num3);
```
```

![](bbox=[0.07, 0.25, 0.52, 0.38])

# Figure 2-8 Displaying values with different numbers of digits without using field sizes

If you use a second number within the curly braces in a format string, you can specify alignment and field size. For example, the following code produces the output shown in Figure 2-9. The output created by each WriteLine() statement is right-aligned in a field that is five characters wide.

```
```csharp
int num1 = 4, num2 = 56, num3 = 789;
Console.WriteLine("{0, 5}", num1);
Console.WriteLine("{0, 5}", num2);
Console.WriteLine("{0, 5}", num3);
```
```

![](bbox=[0.07, 0.65, 0.52, 0.8])

# Figure 2-9 Displaying values with different numbers of digits using field sizes

> By default, numbers are right-aligned in their fields. If you use a negative value for the field size in a Write() or WriteLine() statement, the value displayed will be left-aligned in the field.

Format strings can become very long. However, when you include any string in a statement in a program, you cannot extend it across multiple lines by pressing Enter. If you do, you will receive an error message: ‘Newline in constant’ Instead, if you want to break a long