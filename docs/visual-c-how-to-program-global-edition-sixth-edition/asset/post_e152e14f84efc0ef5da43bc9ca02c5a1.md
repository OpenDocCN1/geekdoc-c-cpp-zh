
implements interface IPayable. We then modify class Employee such that it also implements interface IPayable.

Classes Invoice and Employee both represent things for which the company must be able to calculate a payment amount. Both classes implement IPayable, so an app can invoke method GetPaymentAmount on Invoice objects and Employee objects alike. This enables the polymorphic processing of Invoices and Employees required for our company's accounts-payable app.

### Good Programming Practice 12.1
By convention, the name of an interface begins with I (e.g., IPayable). This helps distinguish interfaces from classes, improving code readability.

### Good Programming Practice 12.2
When declaring a method in an interface, choose a name that describes the method's purpose in a general manner, because the method may be implemented by a broad range of unrelated classes.

## UML Diagram Containing an Interface

The UML class diagram in Fig. 12.10 shows the interface and class hierarchy used in our accounts-payable app. The hierarchy begins with interface IPayable. The UML distinguishes an interface from a class by placing the word "interface" in guillemets (« and ») above the interface name. The UML expresses the relationship between a class and an interface through a realization. A class is said to "realize," or implement, an interface. A class diagram models a realization as a dashed arrow with a hollow arrowhead pointing from the class implementing to the interface. The diagram in Fig. 12.10 indicates that classes Invoice and Employee each realize (i.e., implement) interface IPayable. As in the class diagram of Fig. 12.2, class Employee appears in italics, indicating that it's an abstract class. Concrete class SalariedEmployee extends Employee and inherits its base class's realization relationship with interface IPayable. Figure 12.10 could include Section 12.5's entire Employee class hierarchy—to keep the forthcoming example small, we did not include classes HourlyEmployee, CommissionEmployee and BasePlusCommissionEmployee.

![](img/0bb58a0bf8cd9ce396869b1f2d921360_535_0.png)

Fig. 12.10 | IPayable interface and class hierarchy UML class diagram.

## 12.7.2 Declaring Interface IPayable

The declaration of interface IPayable begins in Fig. 12.11 at line 3. Interface IPayable contains public abstract method GetPaymentAmount (line 5). The method cannot be explicitly declared public or abstract. Interfaces can have any number of members and interface methods can have parameters.

```csharp
// Fig. 12.11: IPayable.cs
// IPayable interface declaration.
public interface IPayable
{
   decimal GetPaymentAmount(); // calculate payment; no implementation
}
```

![](img/0bb58a0bf8cd9ce396869b1f2d921360_536_0.png)

## 12.7.3 Creating Class Invoice

We now create class Invoice (Fig. 12.12) to represent a simple invoice that contains billing information for one kind of part. The class contains properties PartNumber (line 7), PartDescription (line 8), Quantity (lines 23–39) and PricePerItem (lines 42–58) that indicate the part number, the description of the part, the quantity of the part ordered and the price per item. Class Invoice also contains a constructor (lines 13–20) and a ToString method (lines 61–63) that returns a string representation of an Invoice object. The set accessors of properties Quantity and PricePerItem ensure that quantity and pricePerItem are assigned only nonnegative values.

```csharp
// Fig. 12.12: Invoice.cs
// Invoice class implements IPayable.
using System;

public class Invoice : IPayable
{
   public string PartNumber { get; }
   public string PartDescription { get; }
   private int quantity;
   private decimal pricePerItem;

   // four-parameter constructor
   public Invoice(string partNumber, string partDescription, int quantity,
      decimal pricePerItem)
   {
      PartNumber = partNumber;
      PartDescription = partDescription;
      Quantity = quantity; // validate quantity
      PricePerItem = pricePerItem; // validate price per item
   }

// property that gets and sets the quantity on the invoice
public int Quantity
{
   get
   {
      return quantity;
   }

   set
   {
      if (value < 0) // validation
      {
         throw new ArgumentOutOfRangeException(nameof(value),
         value, $"{nameof(Quantity)} must be >= 0");
      }

      quantity = value;
   }
}

// property that gets and sets the price per item
public decimal PricePerItem
{
   get
   {
      return pricePerItem;
   }

   set
   {
      if (value < 0) // validation
      {
         throw new ArgumentOutOfRangeException(nameof(value),
         value, $"{nameof(PricePerItem)} must be >= 0");
      }

      pricePerItem = value;
   }
}

// return string representation of Invoice object
public override string ToString() =>
   $"Invoice:\npart number: {PartNumber}\n{PartDescription}\n" +
   $"{quantity} quantity x {pricePerItem:C}";

// method required to carry out contract with interface IPayable
public decimal GetPaymentAmount() => Quantity * PricePerItem;
}
```

Fig. 12.12 | Invoice class implements IPayable. (Part 2 of 2).

Line 5 indicates that class Invoice implements interface IPayable. Like all classes, class Invoice also implicitly inherits from class object. All objects of a class can implement multiple interfaces, in which case they have the is-a relationship with each implemented interface type.

To implement more than one interface, use a comma-separated list of interface names after the colon (:) in the class declaration, as in

```csharp
public class ClassName : BaseClassName, FirstInterface, SecondInterface, ...
```

When a class inherits from a base class and implements one or more interfaces, the class declaration must list the base class name before any interface names.

### Software Engineering Observation 12.6
C# does not allow derived classes to inherit from more than one base class, but it does allow a class to inherit from a base class and implement any number of interfaces.

Class Invoice implements the one method in interface IPayable—method GetPaymentAmount is declared in line 66. The method calculates the amount required to pay the invoice. The method multiplies the values of quantity and pricePerItem (obtained through the appropriate properties) and returns the result. This method satisfies the implementation requirement for the method in interface IPayable—we've fulfilled the interface contract with the compiler.

## 12.7.4 Modifying Class Employee to Implement Interface IPayable

We now modify class Employee to implement interface IPayable (Fig. 12.13). This class declaration is identical to that of Fig. 12.4 with two exceptions:

- Line 3 of Fig. 12.13 indicates that class Employee now implements interface IPayable.
- Line 27 implements interface IPayable's GetPaymentAmount method.

Notice that GetPaymentAmount simply calls Employee's abstract method Earnings. At execution time, when GetPaymentAmount is called on an object of an Employee derived class, GetPaymentAmount calls that class's concrete Earnings method, which knows how to calculate earnings for objects of that derived class type.

```csharp
// Fig. 12.13: Employee.cs
// Employee abstract base class that implements interface IPayable.
public abstract class Employee : IPayable
{
   public string FirstName { get; }
   public string LastName { get; }
   public string SocialSecurityNumber { get; }

   // three-parameter constructor
   public Employee(string firstName, string lastName,
      string socialSecurityNumber)
   {
      FirstName = firstName;
      LastName = lastName;
      SocialSecurityNumber = socialSecurityNumber;
   }

// return string representation of Employee object, using properties
public override string ToString() => $"{FirstName} {LastName}\n" +
    $"social security number: {SocialSecurityNumber}";
// abstract method overridden by derived classes
public abstract decimal Earnings(); // no implementation here
// implementing GetPaymentAmount here enables the entire Employee
// class hierarchy to be used in an app that processes IPayables
public decimal GetPaymentAmount() => Earnings();
}
```

Fig. 12.13 | Employee abstract base class that implements interface IPayable. (Part 1 of 2)

Fig. 12.13 Employee abstract base class that implements interface IPayable. (Part 2 of 2)

## Derived Classes of Employee and Interface IPayable

When a class implements an interface, the same is-a relationship as inheritance applies. Class Employee implements IPayable, so we can say that an Employee is an IPayable, and thus any object of an Employee derived class also is an IPayable. So, if we update the class hierarchy in Section 12.5 with the new Employee class in Fig. 12.13, then SalariedEmployees, HourlyEmployees, CommissionEmployees and BasePlusCommissionEmployees are all IPayable objects. Just as we can assign the reference of a SalariedEmployee derived-class object to a base-class Employee variable, we can assign the reference of a SalariedEmployee object (or any other Employee derived-class object) to an IPayable variable. Invoice implements IPayable, so an Invoice object also is an IPayable object, and we can assign the reference of an Invoice object to an IPayable variable.

### Software Engineering Observation 12.7
Inheritance and interfaces are similar in their implementation of the is-a relationship. An object of a class that implements an interface may be thought of as an object of that interface type. An object of any derived class of a class that implements an interface also can be thought of as an object of the interface type.

### Software Engineering Observation 12.8
The is-a relationship that exists between base classes and derived classes, and between interfaces and the classes that implement them, holds when passing an object to a method. When a method parameter receives an argument of a base class or interface type, the method polymorphically processes the object received as an argument.

## 12.7.5 Using Interface IPayable to Process Invoices and Employees Polymorphically

PayableInterfaceTest (Fig. 12.14) illustrates that interface IPayable can be used to process a set of Invoices and Employees polymorphically in a single app. Lines 12–16 create a List<IPayable> named payableObjects and initialize it with four new objects—two Invoice objects (lines 13–14) and two SalariedEmployee objects (lines 15–16). These assignments are allowed because an Invoice is an IPayable, a SalariedEmployee is an Employee and an Employee is an IPayable. Lines 22–28 use a foreach statement to process each IPayable object in payableObjects polymorphically, displaying the object as a string, along with the payment due. Line 25 implicitly invokes method ToString using
