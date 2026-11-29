```
// Fig. 12.5: SalariedEmployee.cs
// SalariedEmployee class that extends Employee.
using System;

public class SalariedEmployee : Employee
{
   private decimal weeklySalary;

   // four-parameter constructor
   public SalariedEmployee(string firstName, string lastName,
      string socialSecurityNumber, decimal weeklySalary)
      : base(firstName, lastName, socialSecurityNumber)
   {
      WeeklySalary = weeklySalary; // validate salary
   }

   // property that gets and sets salaried employee's salary
   public decimal WeeklySalary
   {
      get
      {
         return weeklySalary;
      }
      set
      {
         if (value < 0) // validation
         {
            throw new ArgumentOutOfRangeException(nameof(value),
               value, $"{nameof(WeeklySalary)} must be >= 0'");
         }

         weeklySalary = value;
      }
   }

   // calculate earnings; override abstract method Earnings in Employee
   public override decimal Earnings() => WeeklySalary;

   // return string representation of SalariedEmployee object
   public override string ToString() =>
      $"salaried employee: {base.ToString()}\n" +
      $"weekly salary: {WeeklySalary:C}";
}
```

# Fig. 12.5 | SalariedEmployee class that extends Employee.

SalariedEmployee method ToString (lines 40–42) overrides Employee’s version. If class SalariedEmployee did not override ToString, SalariedEmployee would have inherited the Employee version. In that case, SalariedEmployee’s ToString method would simply return the employee’s full name and social security number, which does not adequately represent a SalariedEmployee.

To produce a complete SalariedEmployee string representation, the derived class’s ToString method returns “salaried employee: ,” followed by the base-class Employee-