# TWO TRUTHS AND A LIE: OVERRIDING BASE CLASS METHODS

+   1. When you override a parent class method in a child class, the methods have the same name.
+   2. When you override a parent class method in a child class, the methods have the same parameter list.
+   3. When you override a parent class method in a child class, and you use the child class method, the parent class method executes first, followed by the child class method.

# ACCESSING BASE CLASS METHODS FROM A DERIVED CLASS

A derived class can contain a method with the same name and arguments as a method in its parent class; when this happens, using the derived class method overrides the parent class method. In some situations, you might want to use the parent class method within a subclass. If so, you can use the keyword base to access the parent class method. For example, recall the GetGreeting() method that appears in the Employee class in Figure 8-6. If its child, CommissionEmployee, also contains a GetGreeting() method, as shown in Figure 8-13,

```
public class CommissionEmployee : Employee
{
   private double commissionRate;
   public double CommissionRate
   {
      get
      {
         return commissionRate;
      }
      set
      {
         commissionRate = value;
         empSal = 0;
      }
   }

   new public string GetGreeting()
   {
      string greeting = base.GetGreeting();
      greeting += "\nI work on commission.";
      return greeting;
   }
}
```