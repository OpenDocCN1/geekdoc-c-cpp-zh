sales amount and a commission rate; set methods (lines 28–34 and 40–47) to assign valid new values to instance variables grossSales and commissionRate, respectively; get methods (lines 37 and 50) that retrieve the values of these instance variables; method earnings (lines 53–56) to calculate a CommissionEmployee’s earnings; and method toString (lines 59–65), which returns “commission employee: ” followed by the employee’s specific information. The constructor also passes the first name, last name and social security number to superclass Employee’s constructor (line 12) to initialize Employee’s private instance variables. Method toString calls superclass method toString (line 62) to obtain the Employee-specific information (i.e., first name, last name and social security number).

```
// Fig. 10.7: CommissionEmployee.java
// CommissionEmployee class extends Employee.

public class CommissionEmployee extends Employee {
   private double grossSales; // gross weekly sales
   private double commissionRate; // commission percentage

   // constructor
   public CommissionEmployee(String firstName, String lastName,
      String socialSecurityNumber, double grossSales,
      double commissionRate) {
      super(firstName, lastName, socialSecurityNumber);

      if (commissionRate <= 0.0 || commissionRate >= 1.0) // validate
         throw new IllegalArgumentException(
            "Commission rate must be > 0.0 and < 1.0");
      }

      if (grossSales < 0.0) // validate
         throw new IllegalArgumentException("Gross sales must be >= 0.0");
      }

      this.grossSales = grossSales;
      this.commissionRate = commissionRate;
   }

   // set gross sales amount
   public void setGrossSales(double grossSales) {
      if (grossSales < 0.0) // validate
         throw new IllegalArgumentException("Gross sales must be >= 0.0");
      }

      this.grossSales = grossSales;
   }

   // return gross sales amount
   public double getGrossSales() { return grossSales; }

   // set commission rate
   public void setCommissionRate(double commissionRate) {
      if (commissionRate <= 0.0 || commissionRate >= 1.0) // validate
```

Fig. 10.7 | CommissionEmployee class extends Employee. (Part 1 of 2)