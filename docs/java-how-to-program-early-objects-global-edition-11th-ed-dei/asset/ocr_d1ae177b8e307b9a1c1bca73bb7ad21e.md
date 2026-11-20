# ### 10.13 Program to an Interface, Not an Implementation³

Implementation inheritance via extends has been explained in detail in Chapters 9 and 10. Recall that Java does not allow a class to inherit from more than one superclass.

With interface inheritance, a class implements an interface describing various abstract methods that the new class must provide. The new class also may inherit some method implementations (allowed in interfaces as of Java SE 8), but no instance variables. Recall that Java allows a class to implement multiple interfaces in addition to extending one class. An interface also may extend one or more other interfaces.

# ### 10.13.1 Implementation Inheritance Is Best for Small Numbers of Tightly Coupled Classes

Implementation inheritance is primarily used to declare closely related classes that have many of the same instance variables and method implementations. Every subclass object has the is-a relationship with the superclass, so anywhere a superclass object is expected, a subclass object may be provided.

Classes declared with implementation inheritance are tightly coupled—you define the common instance variables and methods once in a superclass, then inherit them into subclasses. Changes to a superclass directly affect all corresponding subclasses. When you use a superclass variable, only a superclass object or one of its subclass objects may be assigned to the variable.

A key disadvantage of implementation inheritance is that the tight coupling among the classes can make it difficult to modify the hierarchy. For example, consider supporting retirement plans in Section 10.5’s Employee hierarchy. There are many different types of retirement plans (such as 401Ks and IRAs). We might add a makeRetirementDeposit method to class Employee, then define various subclasses such as SalariedEmployee-With401K, SalariedEmployeeWithIRA, HourlyEmployeeWith401K, HourlyEmployee-WithIRA, etc. Each subclass would override makeRetirementDeposit as appropriate for a given employee and retirement-plan type. As you can see, you quickly wind up with a proliferation of subclasses, making the hierarchy hard to maintain.

As we mentioned in Chapter 9, small inheritance hierarchies under the control of one person tend to be more manageable than large ones maintained by many people. This is true even with the tight coupling associated with implementation inheritance.

# ### 10.13.2 Interface Inheritance Is Best for Flexibility

Interface inheritance often requires more work than implementation inheritance, because you must provide implementations of the interface’s abstract methods—even if those implementations are similar or identical among classes. However, this gives you additional flexibility by eliminating the tight coupling between classes. When you use a variable of an interface type, you can assign to it an object of any type that implements the interface, either directly or indirectly. This allows you to add new types to your code easily and to replace existing objects with objects of new and improved implementation classes. The dis-