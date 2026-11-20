```
// six-argument constructor
public BasePlusCommissionEmployee(String firstName, String lastName,
   String socialSecurityNumber, double grossSales,
   double commissionRate, double baseSalary) {
   super(firstName, lastName, socialSecurityNumber,
      grossSales, commissionRate);

   // if baseSalary is invalid throw exception
   if (baseSalary < 0.0) {
      throw new IllegalArgumentException("Base salary must be >= 0.0");
   }

   this.baseSalary = baseSalary;
}

// set base salary
public void setBaseSalary(double baseSalary) {
   if (baseSalary < 0.0) {
      throw new IllegalArgumentException("Base salary must be >= 0.0");
   }

   this.baseSalary = baseSalary;
}

// return base salary
public double getBaseSalary() {return baseSalary;}

// calculate earnings
@Override
public double earnings() {return getBaseSalary() + super.earnings();}

// return String representation of BasePlusCommissionEmployee
@Override
public String toString() {
   return String.format("%s %s%n%s: %.2f", "base-salaried",
      super.toString(), "base salary", getBaseSalary());
}
}
```

Fig. 9.11 | BasePlusCommissionEmployee class inherits from CommissionEmployee and accesses the superclass's private data via inherited public methods. (Part 2 of 2)

**Class BasePlusCommissionEmployee's earnings Method**
Method earnings (lines 36–37) overrides class CommissionEmployee's earnings method (Fig. 9.10, lines 70–72) to calculate a base-salaried commission employee's earnings. The new version specifies the portion of the earnings based on commission alone by calling CommissionEmployee's earnings method with super.earnings() (line 37 of Fig. 9.11), then adds the base salary to this value to calculate the total earnings. Note the syntax used to invoke an overridden superclass method from a subclass—place the keyword super and a dot (.) before the superclass method name. This method invocation is a good software engineering practice—if a method performs all or some of the actions needed by another method, call that method rather than duplicate its code. By having BasePlusCom-