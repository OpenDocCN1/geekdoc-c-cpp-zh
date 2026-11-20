ward—in Section 9.4, we assign a superclass reference to a superclass variable, and a subclass reference to a subclass variable. Then we demonstrate the relationship between subclasses and superclasses (i.e., the is-a relationship) by assigning a subclass reference to a superclass variable. This program uses classes CommissionEmployee and BasePlusCommissionEmployee from Fig. 9.10 and Fig. 9.11, respectively.

```
// Fig. 10.1: PolymorphismTest.java
// Assigning superclass and subclass references to superclass and
// subclass variables.

public class PolymorphismTest
{
   public static void main( String[] args )
   {
      // assign superclass reference to superclass variable
      CommissionEmployee commissionEmployee = new CommissionEmployee(
         "Sue", "Jones", "222-22-2222", 10000, .06 );

      // assign subclass reference to subclass variable
      BasePlusCommissionEmployee basePlusCommissionEmployee =
         new BasePlusCommissionEmployee(
         "Bob", "Lewis", "333-33-3333", 5000, .04, 300 );

      // invoke toString on superclass object
      System.out.printf( "%s %s\n\n%s\n",
         "Call CommissionEmployee's toString with superclass reference ",
         "to superclass object,", commissionEmployee.toString() );

      // invoke toString on subclass object using subclass variable
      System.out.printf( "%s %s\n\n%s\n",
         "Call BasePlusCommissionEmployee's toString with subclass",
         "reference to subclass object,",
         basePlusCommissionEmployee.toString() );

      // invoke toString on subclass object using superclass variable
      CommissionEmployee commissionEmployee2 =
         basePlusCommissionEmployee;

      System.out.printf( "%s %s\n\n%s\n",
         "Call BasePlusCommissionEmployee's toString",
         "with superclass reference to subclass object,",
         commissionEmployee2.toString() );
   } // end main
} // end class PolymorphismTest
```

Call CommissionEmployee's toString with superclass reference to superclass object:

commission employee: Sue Jones
social security number: 222-22-2222
gross sales: 10000.00
commission rate: 0.06

**Fig. 10.1 |** Assigning superclass and subclass references to superclass and subclass variables. (Part 1 of 2).