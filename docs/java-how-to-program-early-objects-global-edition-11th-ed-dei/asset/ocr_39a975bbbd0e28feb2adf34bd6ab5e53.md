```
// method required to carry out contract with interface Payable
@Override
public double getPaymentAmount() {
   return getQuantity() * getPricePerItem(); // calculate total cost
}
}
}
```

# Fig. 10.12 | Invoice class that implements Payable. (Part 2 of 2).

Line 4 indicates that class Invoice implements interface Payable. Like all classes, class Invoice also *implicitly* extends Object. Class Invoice implements the one abstract method in interface Payable—method getPaymentAmount is declared in lines 49–52. The method calculates the total payment required to pay the invoice. The method multiplies the values of quantity and pricePerItem (obtained through the appropriate get methods) and returns the result. This method satisfies the implementation requirement for this method in interface Payable—we’ve fulfilled the *interface contract* with the compiler.

A Class Can Extend Only One Other Class But Can Implement Many Interfaces Java does not allow subclasses to inherit from more than one superclass, but it allows a class to inherit from one superclass and implement as many interfaces as it needs. To implement more than one interface, use a comma-separated list of interface names after keyword implements in the class declaration, as in:

```
public class ClassName extends SuperclassName implements FirstInterface,
   SecondInterface, ...
```

> **Software Engineering Observation 10.9**
> All objects of a class that implements multiple interfaces have the is-a relationship with each implemented interface type.

Class ArrayList (Section 7.16) is one of many Java API classes that implement multiple interfaces. For example, ArrayList implements interface Iterable, which enables the enhanced for statement to iterate over an ArrayList’s elements. ArrayList also implements interface List (Section 16.6), which declares the common methods (such as add, remove and contains) that you can call on any object that represents a list of items.

# 10.9.4 Modifying Class Employee to Implement Interface Payable

We now modify class Employee to implement interface Payable (Fig. 10.13). This class declaration is identical to that of Fig. 10.4 with two exceptions:

+   - Line 4 of Fig. 10.13 indicates that class Employee now implements Payable.
+   - Line 38 implements interface Payable’s getPaymentAmount method.

Notice that getPaymentAmount simply calls Employee’s abstract method earnings. At execution time, when getPaymentAmount is called on an object of an Employee subclass, getPaymentAmount calls that subclass’s concrete earnings method, which knows how to calculate earnings for objects of that subclass type.