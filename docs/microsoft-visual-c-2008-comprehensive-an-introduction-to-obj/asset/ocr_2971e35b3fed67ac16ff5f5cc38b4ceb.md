Inheritance is **transitive**, which means that a child inherits all the members of all its ancestors.

Using the keyword **protected** provides you with an intermediate level of security between public and private access. A **protected** data field or method can be used within its own class or in any classes extended from that class, but it cannot be used by “outside” classes.

Classes that depend on field names from parent classes are said to be **fragile** because they are prone to errors—that is, they are easy to “break.”

A derived class member that overrides a parent class member **hides** it.

A base class member that is not hidden by the derived class is **visible** in the derived class.

An **implicit conversion** occurs when a type is automatically converted to another upon assignment.

An **implicit reference conversion** occurs when a derived class object is assigned to its ancestor’s data type.

The **object** (or **Object**) class type in the System namespace is the ultimate base class for all other types.

**Reference equality** occurs when two reference type objects refer to the same object.

A **hash code** is a number that should uniquely identify an object.

The keyword **base** always refers to the superclass of the class in which you use it.

An **abstract class** is one from which you cannot create concrete objects, but from which you can inherit.

**Concrete classes** are nonabstract classes from which objects can be instantiated.

An **abstract method** has no method statements; any class derived from a class that contains an abstract method must override the abstract method by providing a body (an implementation) for it.

The keyword **override** is used in method headers when you create a derived class that inherits an abstract method from a parent.

A **virtual method** is one whose behavior is determined by the implementation in a child class.

**Multiple inheritance** is the ability to inherit from more than one class.

An **interface** is a collection of abstract methods (and perhaps other members) that can be used by any class as long as the class provides a definition to override the interface’s abstract definitions.

**Extension methods** are static methods that act like instance methods. You can write extension methods to add to any type.

A **sealed** class cannot be extended.

A **check digit** is a digit calculated from a formula and appended to a number to help verify the accuracy of the other digits in the number.

A method that calls itself is a **recursive** method.