```
40
   grossSales = value;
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
   public decimal Earnings() => commissionRate * grossSales;

   // return string representation of CommissionEmployee object
   public override string ToString() =>
      $"commission employee: {FirstName} {LastName}\n" +
      $"social security number: {SocialSecurityNumber}\n" +
      $"gross sales: {grossSales:C}\n" +
      $"commission rate: {commissionRate:F2}";
   }

```

# Fig. 11.4 | CommissionEmployee class represents a commission employee. (Part 2 of 2.)

# CommissionEmployee Class Overview

CommissionEmployee’s attributes include public, getter-only, auto-implemented properties FirstName, LastName and SocialSecurityNumber, and private instance variables grossSales and commissionRate. The class provides

+   - a constructor (lines 14–24)
+   - public properties (lines 27–62) to set and get grossSales and commissionRate, and
+   - expression-bodied methods Earnings (line 65) and ToString (lines 68–72).

Because instance variables grossSales and commissionRate are private, other classes cannot directly access these variables. Declaring instance variables as private and providing public properties to manipulate and validate them helps enforce good software engineering. The set accessors of properties GrossSales and CommissionRate validate their arguments before assigning the values to instance variables grossSales and commissionRate, respectively.