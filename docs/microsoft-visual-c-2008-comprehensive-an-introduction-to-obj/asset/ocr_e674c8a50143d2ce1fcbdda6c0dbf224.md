# UNDERSTANDING HOW A DERIVED CLASS OBJECT “IS AN” INSTANCE OF THE BASE CLASS

Every derived class object “is a” specific instance of both the derived class and the base class. In other words, myCar “is a” Car as well as a Vehicle, and myDog “is a” Dog as well as a Mammal. You can assign a derived class object to an object of any of its superclass types. When you do, C# makes an implicit conversion from derived class to base class.

NOTE C# also makes implicit conversions when casting one data type to another. For example, in the statement double money = 10;, the value 10 is implicitly converted (or cast) to a double.

NOTE When a derived class object is assigned to its ancestor’s data type, the conversion can more specifically be called an implicit reference conversion. This term is more accurate because it emphasizes the difference between numerical conversions and reference objects. When you assign a derived class object to a base class type, the object is treated as though it had only the characteristics defined in the base class.

For example, when a CommissionEmployee class inherits from Employee, an object of either type can be passed to a method that accepts an Employee parameter. In Figure 8-16, an Employee is passed to DisplayGreeting() in the first shaded statement, and a CommissionEmployee is passed in the second shaded statement. Each is referred to as emp within the method, and each is used correctly, as shown in Figure 8-17.

```
using System;
public class DemoSalesperson3
{
   public static void Main()
   {
      Employee clerk = new Employee();
      CommissionEmployee salesperson = new CommissionEmployee();
      clerk.EmpNum = 234;
      salesperson.EmpNum = 345;
      DisplayGreeting(clerk);
      DisplayGreeting(salesperson);
   }
   public static void DisplayGreeting(Employee emp)
   {
      Console.WriteLine("Hi there from #" + emp.EmpNum);
      Console.WriteLine(emp.GetGreeting());
   }
}
```

Figure 8-16 The DemoSalesperson3 program