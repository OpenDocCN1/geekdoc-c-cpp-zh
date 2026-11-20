```
"social security number", socialSecurityNumber,
"gross sales", grossSales, "commission rate", commissionRate,
"base salary", baseSalary);
}
}
```

Fig. 9.6 | BasePlusCommissionEmployee class represents an employee who receives a base salary in addition to a commission. (Part 3 of 3)

Class BasePlusCommissionEmployee does not specify "extends Object" in line 4, so the class implicitly extends Object. Also, class CommissionEmployee's constructor (lines 12–33 of Fig. 9.4), class BasePlusCommissionEmployee's constructor invokes class Object's default constructor implicitly, as noted in the comment in line 16 of Fig. 9.6. Class BasePlusCommissionEmployee's earnings method (lines 89–91) returns the result of adding the BasePlusCommissionEmployee's base salary to the product of the commission rate and the employee's gross sales. Class BasePlusCommissionEmployee overrides Object method toString to return a String containing the BasePlusCommissionEmployee's information. Once again, we use format specifier %.2f to format the gross sales, commission rate and base salary with two digits of precision to the right of the decimal point (line 97).

# Testing Class BasePlusCommissionEmployee

Figure 9.7 tests class BasePlusCommissionEmployee. Lines 7–9 create a BasePlusCommissionEmployee object and pass "Bob", "Lewis", "333-33-3333", 5000, .04 and 300 to the constructor as the first name, last name, social security number, gross sales, commission rate and base salary, respectively. Lines 14–25 use BasePlusCommissionEmployee's get methods to retrieve the values of the object's instance variables for output. Line 27 invokes the object's setBaseSalary method to change the base salary. Method setBaseSalary (Fig. 9.6, lines 77–83) ensures that instance variable baseSalary is not assigned a negative value. Line 31 of Fig. 9.7 invokes method toString explicitly to get the object's String representation.

```
// Fig. 9.7: BasePlusCommissionEmployeeTest.java
// BasePlusCommissionEmployee test program.

public class BasePlusCommissionEmployeeTest {
   public static void main(String[] args) {
      // instantiate BasePlusCommissionEmployee object
      BasePlusCommissionEmployee employee =
         new BasePlusCommissionEmployee(
         "Bob", "Lewis", "333-33-3333", 5000, .04, 300);

      // get base-salaried commission employee data
      System.out.printf(
         "Employee information obtained by get methods:%n");
      System.out.printf("%s %s%n", "First name is",
         employee.getFirstName());
}
```

Fig. 9.7 | BasePlusCommissionEmployee test program. (Part 1 of 2).