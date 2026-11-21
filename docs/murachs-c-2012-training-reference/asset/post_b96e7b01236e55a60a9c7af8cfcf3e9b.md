
## How to work with sealed classes

In contrast to an abstract class that must be inherited, a sealed class is a class that can't be inherited. Because C# doesn't have to generate code that provides for inheritance and polymorphism when it compiles sealed classes, using them can result in a minor performance benefit. If you know that a class won't be used as a base class, then, you should consider creating a sealed class.

Figure 14-18 shows how to create and work with sealed classes, as well as sealed properties and methods. To create a sealed class, you include the sealed keyword in the class declaration as shown in the example at the top of this figure. Then, you add the members that are required by the class just as you do for any other class.

You can also seal selected properties and methods of a class by omitting the sealed keyword from the class declaration and coding it on just the properties and methods you want to seal. Then, you can use the class as a base class for other classes, but you can't override the sealed members. This is illustrated by the example in this figure.

This example uses three classes named A, B, and C. Class A is a base class that declares a virtual method named ShowMessage. Class B inherits class A and overrides the ShowMessage method. In addition, class B seals this method. Then, class C inherits class B and attempts to override the ShowMessage method. Because class B sealed the ShowMessage method, however, this results in a compiler error.

In most cases, an entire class will be sealed rather than specific methods or properties. Because of that, you won't have to worry about whether individual properties and methods of a class are sealed. If you ever encounter sealed properties or methods, however, you should now understand how they work.

Keep in mind too that it's often hard to know when someone else might want to inherit a class that you create. So you shouldn't seal a class unless you're certain that no one else will benefit by extending it.

### The class declaration for a sealed Book class

```
public sealed class Book : Product
```

### How sealed methods work

### A base class named A that declares a virtual method

```
public class A
{
    public virtual void ShowMessage()
    {
        MessageBox.Show("Hello from class A");
    }
}
```

### A class named B that inherits class A and overrides and seals its method

```
public class B : A
{
    public sealed override void ShowMessage()
    {
        MessageBox.Show("Hello from class B");
    }
}
```

### A class named C that inherits class B and tries to override its sealed method

```
public class C : B
{
    public override void ShowMessage() // Not allowed
    {
        MessageBox.Show("Hello from class C");
    }
}
```

### Description

- A sealed class is a class that can't be inherited. To create a sealed class, you code the sealed keyword in the class declaration.
- Sealing a class can result in a minor performance improvement for your application because the C# compiler doesn't have to allow for inheritance and polymorphism. As a result, it can generate more efficient code.
- You can also seal individual properties and methods. To create a sealed property or a sealed method, code the sealed keyword in the property or method declaration.
- You can only seal a property or method if the property or method overrides a member of the base class. This allows you to create a virtual member in a base class, and then seal it in a derived class so that any subclasses derived from that class can't override the member. This feature is rarely used in business applications.

## Perspective

Conceptually, this is probably the most difficult chapter in this book. Although the basic idea of inheritance isn't that difficult to understand, the complications of virtual members, overridden members, casting, and abstract and sealed classes are enough to make inheritance a difficult topic. So if you find yourself a bit confused right now, don't be disheartened. It will become clearer as you actually use the techniques you've learned here.

The good news is that you don't have to understand every nuance of how inheritance works to use it. In fact, you've used inheritance in every C# application you've written without even knowing it. Now that you've completed this chapter, though, you should have a better understanding of how the .NET Framework works, and you should have a greater appreciation for how much the Framework does on your behalf. In addition, you should have a better idea of how you can use inheritance to improve the design of your own classes.

Although it's not covered in this chapter, you may want to know about a feature of C# called extension methods. Just like when you use inheritance, you can use extension methods to add functionality to an existing type. Unlike inheritance, however, you don't have to create a new derived type to add that functionality. The .NET Framework 4 includes some extension methods, such as the ones that provide for the LINQ query operators you'll learn about in chapter 23. If you want to create your own extension methods, you can refer to Visual Studio help to find out how to do that.

## Terms

| inheritance | access modifier |
| --- | --- |
| derived class | protected member |
| child class | internal member |
| subclass | hiding |
| base class | polymorphism |
| parent class | abstract class |
| superclass | abstract method |
| overriding | abstract property |
| fully qualified name | sealed class |
| hash code | sealed property |
| garbage collector | sealed method |
| virtual member | |

## Exercise 14-1 Create a Customer Maintenance application that uses inheritance

In this exercise, you'll create a Customer Maintenance application that uses classes with the inheritance features presented in this chapter. This application works with two types of customers: retail customers and wholesale customers. Both customer types are derived from a Customer base class, both extend the Customer class by adding a property, and separate forms are used to add the two types of customers. To make this application easier to develop, we'll give you the starting forms and classes.

### The design of the Customer Maintenance form

![](img/02fb839fef7d0d6dbcc9389ed7c298da_478_0.png)

### The design of the Add Customer forms

![](img/02fb839fef7d0d6dbcc9389ed7c298da_478_1.png)

### Open the project and create the derived classes

- 1. Open the application in the C:\C# 2012\Chapter 14\CustomerMaintenance directory.
- 2. Display the Customer class and modify the GetDisplayText method so it's overridable.
- 3. Add a class named WholesaleCustomer that inherits the Customer class. This new class should add a string property named Company. It should also provide a default constructor and a constructor that accepts four parameters (first name, last name, email, and company) to initialize the class properties. This constructor should call the base class constructor to initialize the properties defined by that class. Finally, this class should override the GetDisplayText method to add the company name in parentheses to the end of the display string, as in this example: John Mendez, jmendez@msystem.com (Mendez Systems)
- 4. Add another class named RetailCustomer that inherits the Customer class and adds a string property named HomePhone. Like the WholesaleCustomer class, the RetailCustomer class should provide a default constructor and a constructor that accepts four parameters, and it should override the GetDisplayText method so the phone number is added to the end of the string like this:
Joanne Smith, jsmith@armaco.com ph: (559) 555-1234

### Complete the code for the forms

- 5. Complete the event handlers for the Click events of the Save buttons on the Add Wholesale Customer and Add Retail Customer forms so they create a new customer of the appropriate type using the data entered by the user.
- 6. Complete the event handlers for the Click events of the Add Wholesale and Add Retail buttons on the Customer Maintenance form. These methods should create an instance of the appropriate Add Customer form and then call its GetNewCustomer method. The Customer object that's returned should be saved in a local variable of type Customer. Then, if the returned value isn't null, the customer should be added to the customer list. Since this changes the list, this should cause the data to be saved to disk and the list box to be updated, but that should be done by the HandleChange event handler.
- 7. Run the application to make sure it works. If you're going to continue with the next exercise, leave the solution open. Otherwise, close it.

## Exercise 14-2 Modify the CustomerList class to inherit the List<> class

This exercise builds on the Customer Maintenance application you created in exercise 14-1 by modifying the CustomerList class so it inherits the .NET Framework's List<> class.

- 1. If it isn't already opened, open the project in the C:\C# 2012\Chapter 14\CustomerMaintenance directory.
- 2. Modify the CustomerList class so it inherits the List<Customer> class instead of using a private List<> variable to hold the customer list. To do that, you can delete the Count method because it's provided by the base class. You can use the new keyword to hide some of the methods in the base class so you can use the ones that are already in this CustomerList class. And you can use the base keyword to refer to the base class whenever that's necessary. As you do this step, you may want to use figure 14-12 as a guide.
