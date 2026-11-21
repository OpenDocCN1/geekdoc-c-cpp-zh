Inheritance in programming is all about classifying classes, or more precisely, the relationship between classes. For example, when you were at school, you probably learned about mammals, and that horses and whales are examples of mammals. Each has every attribute that a mammal does (it breathes air, it suckles its young, it is warm-blooded, and so on), but each also has its own special features (a horse has hooves, but a whale has flippers and a fluke).

How can you model a horse and a whale in a program? One way is to create two distinct classes named Horse and Whale. Each can implement the behaviors that are unique to that type of mammal, such as Trot (for a horse) or Swim (for a whale). In its own way. But what about behaviors that are common to a horse and a whale, such as Breathe and SuckleYoung? Although you could add duplicate methods with these names to both classes, this situation becomes a maintenance nightmare, especially if you also decide to start modeling other types of mammals, such as Human and Aardvark.

In C#, you can use class inheritance to address these issues. A horse, a whale, a human, and an aardvark are all types of mammals, so you can create a class named Mammal that provides the common functionality exhibited by these types. You can then declare that the Horse, Whale, Human, and Aardvark classes all inherit from Mammal. These classes automatically include the functionality of the Mammal class (Breathe, SuckleYoung, and so on), as well as functionality unique to a particular type of mammal (for example, the Trot method for the Horse class and the Swim method for the Whale class). Then, if you need to modify how a common method such as Breathe works, you need to change it in only one place: the Mammal class.

# Using inheritance

You declare that a class inherits from another class by using the following syntax:

```
class DerivedClass : BaseClass
{
    ...
}
```

The derived class inherits from the base class, and the methods in the base class become part of the derived class.

In C#, a class can derive from at most one base class; a class cannot derive from two or more classes. However, unless DerivedClass is declared as sealed, you can use the same syntax to derive other classes that inherit from DerivedClass. (You'll learn about sealed classes in Chapter 13, “Creating interfaces and defining abstract classes.”)

```
class DerivedSubClass : DerivedClass
{
    ...
}
```