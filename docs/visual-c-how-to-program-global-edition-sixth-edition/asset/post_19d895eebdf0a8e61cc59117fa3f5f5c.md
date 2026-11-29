
the names of instance variables grossSales and commissionRate, then we’d have to do so for all occurrences in which a derived class directly references base-class instance variables grossSales and commissionRate. In such a case, the software is said to be fragile or brittle, because a small change in the base class can “break” derived-class implementation. You should be able to change the base-class implementation while still providing the same services to the derived classes. Of course, if the base-class services change, we must reimplement our derived classes.

Software Engineering Observation 11.4 Declaring base-class instance variables private (as opposed to protected) enables the base-class implementation of these instance variables to change without affecting derived-class implementations.

## 11.4.5 CommissionEmployee-BasePlusCommissionEmployee Inheritance Hierarchy Using private Instance Variables

We now reexamine our hierarchy, this time using the best software engineering practices.

### Base Class CommissionEmployee

Class CommissionEmployee (Fig. 11.10) once again declares instance variables grossSales and commissionRate as private (lines 10–11). Methods Earnings (lines 65) and ToString (lines 68–72) no longer directly access these instance variables—rather they use properties GrossSales and CommissionRate to access the data. If we decide to change the instance-variable names, the Earnings and ToString declarations will not require modification—only the bodies of the properties GrossSales and CommissionRate that directly manipulate the instance variables will need to change. These changes occur solely within the base class—no changes to the derived class are needed. Localizing the effects of changes like this is a good software engineering practice. Derived class BasePlusCommissionEmployee (Fig. 11.11) inherits from CommissionEmployee and can access the private base-class members via the inherited public properties.

```csharp
// Fig. 11.10: CommissionEmployee.cs
// CommissionEmployee class represents a commission employee.

using System;

public class CommissionEmployee
{
   public string FirstName { get; }
   public string LastName { get; }
   public string SocialSecurityNumber { get; }

   private decimal grossSales; // gross weekly sales
   private decimal commissionRate; // commission percentage

   // five-parameter constructor
   public CommissionEmployee(string firstName, string lastName,
      string socialSecurityNumber, decimal grossSales,
      decimal commissionRate)
   {
      // implicit call to object constructor occurs here
      FirstName = firstName;
      LastName = lastName;
      SocialSecurityNumber = socialSecurityNumber;
      GrossSales = grossSales; // validates gross sales
      CommissionRate = commissionRate; // validates commission rate
   }

   // property that gets and sets commission employee's gross sales
   public decimal GrossSales
   {
      get
      {
         return grossSales;
      }

      set
      {
         if (value < 0) // validation
         {
            throw new ArgumentOutOfRangeException(nameof(value),
               value, $"{nameof(GrossSales)} must be >= 0");
         }

         grossSales = value;
      }
   }

   // property that gets and sets commission employee's commission rate
   public decimal CommissionRate
   {
      get
      {
         return commissionRate;
      }

      set
      {
         if (value < 0 || value > 1) // validation
         {
            throw new ArgumentOutOfRangeException(nameof(value),
               value, $"{nameof(CommissionRate)} must be > 0 and < 1");
         }

         commissionRate = value;
      }
   }

   // calculate commission employee's pay
   public virtual decimal Earnings() => CommissionRate * GrossSales;

   // return string representation of CommissionEmployee object
   public override string ToString() =>
      $"commission employee: {FirstName} {LastName}\n" +
      $"social security number: {SocialSecurityNumber}\n" +
      $"gross sales: {GrossSales:C}\n" +
      $"commission rate: {CommissionRate:F2}";
}
```

Fig. 11.10 | CommissionEmployee class represents a commission employee. (Part 3 of 3)

### Derived Class BasePlusCommissionEmployee

Class BasePlusCommissionEmployee (Fig. 11.11) has several changes to its method implementations that distinguish it from the version in Fig. 11.9. Methods Earnings (Fig. 11.11, line 43) and ToString (lines 46–47) each invoke property BaseSalary's get accessor to obtain the base salary value, rather than accessing baseSalary directly. If we decide to rename instance variable baseSalary, only the body of property BaseSalary will need to change.

```csharp
// Fig. 11.11: BasePlusCommissionEmployee.cs
// BasePlusCommissionEmployee inherits from CommissionEmployee and has
// controlled access to CommissionEmployee's private data via
// its public properties.
using System;

public class BasePlusCommissionEmployee : CommissionEmployee
{
   private decimal baseSalary; // base salary per week

   // six-parameter derived-class constructor
   public BasePlusCommissionEmployee(string firstName, string lastName,
      string socialSecurityNumber, decimal grossSales,
      decimal commissionRate, decimal baseSalary)
      : base(firstName, lastName, socialSecurityNumber,
         grossSales, commissionRate)
   {
      BaseSalary = baseSalary; // validates base salary
   }

   // property that gets and sets
   // BasePlusCommissionEmployee's base salary
   public decimal BaseSalary
   {
      get
      {
         return baseSalary;
      }
      set
      {
         if (value < 0) // validation
         {
            throw new ArgumentOutOfRangeException(nameof(value),
               value, $"{nameof(BaseSalary)} must be >= 0");
         }
         baseSalary = value;
      }
   }

   // calculate earnings
   public override decimal Earnings() => BaseSalary + base.Earnings();

   // return string representation of BasePlusCommissionEmployee
   public override string ToString() =>
      $"base-salaried {base.ToString()}\nbase salary: {BaseSalary:C}";
}
```

Fig. 11.11 | BasePlusCommissionEmployee inherits from CommissionEmployee and has access to CommissionEmployee's private data via its public properties. (Part 2 of 2)

### BasePlusCommissionEmployee Method Earnings

Class BasePlusCommissionEmployee's Earnings method (Fig. 11.11, line 43) overrides class CommissionEmployee's Earnings method (Fig. 11.10, line 65) to calculate the earnings of a BasePlusCommissionEmployee. The new version provides the portion of the employee's earnings based on commission alone by calling CommissionEmployee's Earnings method with the expression base.Earnings() (Fig. 11.11, line 43), then adds the base salary to this value to calculate the total earnings of the employee. Note the syntax used to invoke an overridden base-class method from a derived class—place the keyword base and the member access operator (.) before the base-class method name. This method invocation is a good software engineering practice—by having BasePlusCommissionEmployee's Earnings method invoke CommissionEmployee's Earnings method to calculate part of a BasePlusCommissionEmployee object's earnings, we avoid duplicating the code and reduce code-maintenance problems.

> **Common Programming Error 11.3**
> 
> When a base-class method is overridden in a derived class, the derived-class version often calls the base-class version to do a portion of the work. Failure to prefix the base-class method name with the keyword base and the member access operator (.) operator when referencing the base class's method from the derived-class version causes the derived-class method to call itself, creating infinite recursion.

### BasePlusCommissionEmployee Method ToString

Similarly, BasePlusCommissionEmployee's ToString method (Fig. 11.11, lines 46–47) overrides CommissionEmployee's (Fig. 11.10, lines 68–72) to return a string representation that's appropriate for a base-salaried commissioned employee. The new version creates part of BasePlusCommissionEmployee string representation (i.e., the string "commission employee" and the values of CommissionEmployee's data) by calling CommissionEmployee's ToString method with the expression base.ToString() (Fig. 11.11, line 47) and incorporating the result into the string returned by the derived class's ToString method, which includes the base salary.
