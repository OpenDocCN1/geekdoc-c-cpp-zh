How can you model a horse and a whale in a program? One way would be to create two distinct classes named Horse and Whale. Each class can implement the behaviors that are unique to that type of mammal, such as Trot (for a horse) or Swim (for a whale), in its own way. How do you handle behaviors that are common to a horse and a whale, such as Breathe or SuckleYoung? You can add duplicate methods with these names to both classes, but this situation becomes a maintenance nightmare, especially if you also decide to start modeling other types of mammal, such as Human or Aardvark.

In C#, you can use class inheritance to address these issues. A horse, a whale, a human, and an aardvark are all types of mammals, so create a class named Mammal that provides the common functionality exhibited by these types. You can then declare that the Horse, Whale, Human, and Aardvark classes all inherit from Mammal. These classes then automatically provide the functionality of the Mammal class (Breathe, SuckleYoung, and so on), but you can also add the functionality peculiar to a particular type of mammal to the corresponding class—the Trot method for the Horse class and the Swim method for the Whale class. If you need to modify the way in which a common method such as Breathe works, you need to change it in only one place, the Mammal class.

# Using Inheritance

You declare that a class inherits from another class by using the following syntax:

```
class DerivedClass : BaseClass {
 ...
}
```

The derived class inherits from the base class, and the methods in the base class also become part of the derived class. In C#, a class is allowed to derive from, at most, one base class; a class is not allowed to derive from two or more classes. However, unless DerivedClass is declared as sealed, you can create further derived classes that inherit from DerivedClass using the same syntax. (You will learn about sealed classes and classes in Chapter 13, “Creating Interfaces and Defining Abstract Classes.”)

```
class DerivedSubClass : DerivedClass {
 ...
}
```

> Important All structures inherit from an abstract class called System.ValueType. (You will learn about abstract classes in Chapter 13.) This is purely an implementation detail of the way in which the .NET Framework defines the common behavior for stack-based value types. You cannot define your own inheritance hierarchy with structures—and you cannot define a structure that derives from a class or another structure.