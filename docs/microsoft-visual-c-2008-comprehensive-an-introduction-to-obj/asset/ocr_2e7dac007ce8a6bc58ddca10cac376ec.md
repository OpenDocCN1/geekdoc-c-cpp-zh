```
```java
public class Employee
{
   private int empNum;
   protected double empSal;
   public int EmpNum {get; set;}
   public double EmpSal
   {
      get
      {
         return empSal;
      }
      set
      {
         if(value < 15000)
            empSal = 15000;
         else
            empSal = value;
      }
   }
   public string GetGreeting()
   {
      string greeting = "Hello. I am employee #" + EmpNum;
      return greeting;
   }
}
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
}
```
```

The protected empSal field is accessible in the child class.

Figure 8-6 Employee class with a protected field and CommissionEmployee class