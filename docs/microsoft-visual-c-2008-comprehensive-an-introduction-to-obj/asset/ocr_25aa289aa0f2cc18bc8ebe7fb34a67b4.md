then within the CommissionEmployee class you can call base.GetGreeting() to access the base class version of the method. Figure 8-14 shows an application that uses the method with a CommissionEmployee object. Figure 8-15 shows the output.

```
using System;
public class DemoSalesperson2
{
    public static void Main()
    {
        CommissionEmployee salesperson = new CommissionEmployee();
        salesperson.EmpNum = 345;
        Console.WriteLine(salesperson.GetGreeting());
    }
}
```

# Figure 8-14 The DemoSalesperson2 program

![](bbox=[0.02, 0.39, 0.39, 0.51])

# Figure 8-15 Output of the DemoSalesperson2 program

In Figure 8-13, the child class method uses the keyword new to eliminate a compiler warning. Then, within the GetGreeting() method, the parent's version is called. The returned string is stored in the greeting variable, and then an "I work on commission." statement is added to it before the complete message is returned to the calling program. By overriding the base class method in the child class, the duplicate typing to create the first part of the message was eliminated. Additionally, if the first part of the message is altered in the future, it will be altered in only one place—in the base class.

# TWO TRUTHS AND A LIE: ACCESSING BASE CLASS METHODS FROM A DERIVED CLASS

+   1. If you want to use a parent class method within a subclass, you can just use the method name if the method has not been overridden in the child class.
+   2. If you want to use a parent class method within a subclass, and the child class has overridden the method, you can use the keyword base to access the parent class method.
+   3. If you have overridden a base class method in a derived class, you can no longer use the base class version.

The first statement is A2. You can use a parent class method that has been overridden in a subclass by using the base keyword.