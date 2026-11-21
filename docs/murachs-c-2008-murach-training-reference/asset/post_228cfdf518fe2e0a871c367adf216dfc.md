
## Complete the code for the forms

- 4. Add another class named RetailCustomer that inherits the Customer class and adds a string property named HomePhone. Like the WholesaleCustomer class, the RetailCustomer class should provide a default constructor and a constructor that accepts four parameters, and it should override the GetDisplayText method so the phone number is added to the end of the string like this: Joanne Smith, jsmith@amaco.com ph: (559) 555-1234

- 5. Complete the event handlers for the Click events of the Save buttons on the Add Wholesale Customer and Add Retail Customer forms so they create a new customer of the appropriate type using the data entered by the user.

- 6. Complete the event handlers for the Click events of the Add Wholesale and Add Retail buttons on the Customer Maintenance form. These methods should create an instance of the appropriate Add Customer form and then call its GetNewCustomer method. The Customer object that's returned should be saved in a local variable of type Customer. Then, if the returned value isn't nullptr, the customer should be added to the customer list. Since this changes the list, this should cause the data to be saved to disk and the list box to be updated, but that should be done by the HandleChange event handler.

- 7. Run the application to make sure it works. If you're going to continue with the next exercise, leave the solution open. Otherwise, close it.

## Exercise 14-2 Modify the CustomerList class to inherit the List<> class

This exercise builds on the Customer Maintenance application you created in exercise 14-1 by modifying the CustomerList class so it inherits the .NET Framework's List<> class.

- 1. If it isn't already opened, open the project in the C:\C++ 2008\Chapter 14\CustomerMaintenance directory.

- 2. Modify the CustomerList class so it inherits the List<Customer^> class instead of using a private List<Customer^> variable to hold the customer list. To do that, you can delete the Count method because it's provided by the base class. You can use the new keyword to hide some of the methods in the base class so you can use the ones that are already in this CustomerList class. And you can use the base class name to refer to the base class whenever that's necessary. As you do this step, you may want to use figure 14-12 as a guide.

- 3. Modify the FillCustomerListBox method of the Customer Maintenance form so it fills the list box using a for each statement instead of a for statement.

- 4. Run the application and test it to be sure it works properly.

## How to work with interfaces and generics

This chapter starts by showing you how to use interfaces. Interfaces are similar to abstract classes, but they have several advantages that make them easier to create and more flexible to use. Then, this chapter shows you how to use generics so you can code your own collections that work like the generic collections from the .NET Framework presented in chapter 8. Along the way, you’ll learn how to work with the generic interfaces that are used with generic collections.

- How to work with interfaces ............ 434
  - An introduction to interfaces ............ 434
  - Some of the interfaces defined by the .NET Framework ............ 436
  - How to create an interface ............ 438
  - How to implement an interface ............ 440
  - A Product class that implements the ICloneable interface ............ 442
  - How to use an interface as a parameter ............ 444
- How to work with generics ............ 446
  - How to code a class that defines a generic collection ............ 446
  - Some of the generic interfaces defined by the .NET Framework ............ 450
  - How to implement the IComparable<> interface ............ 452
  - How to use constraints ............ 454
- Perspective............................ 456

## How to work with interfaces

C++ supports a special type of coding element known as an *interface*. In the topics that follow, you'll learn how to work with interfaces.

### An introduction to interfaces

An interface is similar to an abstract class as shown in figure 15-1. Abstract classes and interfaces can both include one or more members that aren't implemented. In the case of an abstract class, the implementation for these members must be provided by any derived class that inherits the abstract class. Similarly, the implementation for the members of an interface must be included in any class that *implements* the interface. The difference is that an interface can't include an implementation for any of its members, but an abstract class can.

Although a C++ class can inherit only one class (abstract or not), it can implement more than one interface. The examples in this figure show how a simple interface is declared and implemented by a class. The first example shows the declaration for a custom interface named IDisplayable. This interface includes a single method named GetDisplayText that allows an object to return a string that can be used to display the object. Any class that implements the IDisplayable interface must provide an implementation of the GetDisplayText method.

The second example shows a simplified version of a Product class that implements the IDisplayable interface. Here, you can see that the class statement for the Product class lists IDisplayable as an interface that's implemented by the class. Then, the class provides an implementation of the GetDisplayText method that returns a string that contains all three fields of the Product class.

The third example shows that a Product object that implements the IDisplayable interface can be stored in a variable of the IDisplayable type. In other words, an object created from a Product class that implements the IDisplayable interface is both a Product object and an IDisplayable object. As a result, you can use this object anywhere an IDisplayable object is expected.

In this figure, the interface name begins with the capital letter I. Although that's not a requirement, it's a coding convention that's followed by all the interfaces in the .NET Framework, and it helps you distinguish between interfaces and classes. So when you create your own interfaces, we recommend that you follow this coding convention.

### The IDisplayable interface

```
interface class IDisplayable
{
    String^ GetDisplayText(String^ sep);
};
```

### A Product class that implements the IDisplayable interface

```
public ref class Product : IDisplayable
{
public: String^ Code;
public: String^ Description;
public: double Price;

public: Product(String^ Code, String^ Description, double Price)
{
    this->Code = Code;
    this->Description = Description;
    this->Price = Price;
}

public: String^ GetDisplayText(String^ sep)
{
    return this->Code + sep + this->Description
    + sep + this->Price.ToString("c");
}
};
```

### Code that uses the IDisplayable interface

```
IDisplayable^ product = gcnew Product("C508", "Murach's C# 2008", 54.5);
MessageBox::Show(product->GetDisplayText("\n"), "IDisplayable Interface");
```

### A comparison of interfaces and abstract classes

- Both interfaces and abstract classes provide signatures for properties and methods that a class must implement.

- All of the members of an interface are abstract. In contrast, an abstract class can implement some or all of its members.

- Although a class can inherit only one class (including abstract classes), it can implement more than one interface.

### Description

- An interface consists of a set of signatures for one or more methods, properties, indexers, or events. An interface doesn't provide an implementation for any of its members. Instead, it indicates what members must be defined by any class that implements the interface.

- By convention, interface names begin with the letter I to distinguish them from classes.

- To implement an interface, a class must name the interface on the class declaration, and it must provide an implementation for every member of the interface.
