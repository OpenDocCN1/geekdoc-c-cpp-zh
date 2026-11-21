
## Working with Base Class Constructors

- 1. When you create any derived class object, the base class constructor executes first, followed by the derived class constructor.
- 2. When a base class constructor requires arguments, you must include a constructor for each derived class you create.
- 3. When a derived class's constructor requires arguments, all of the arguments must be passed to the base class constructor.

The false statement is #3. When a derived class's constructor requires arguments, all of the arguments might be needed in the derived class, or perhaps all must be passed to the base class constructor. It also might be possible that some arguments are passed to the base class constructor and others are used within the derived class constructor.

## Creating and Using Abstract Classes

Creating classes is easier after you understand the concept of inheritance. When you create a child class, it inherits all the general attributes you need; you must create only the new, more specific attributes required by the child class. For example, a Painter and a Sculptor are more specific than an Artist. They inherit all the general attributes of Artists, but you must add the attributes and methods that are specific to Painter and Sculptor.

Nonabstract classes from which objects can be instantiated are called concrete classes.

Another way to think about a superclass is to notice that it contains the features shared by its subclasses. The derived classes are more specific examples of the base class type; they add features to the shared, general features. Conversely, when you examine a derived class, you notice that its parent is more general. Sometimes you create a parent class to be so general that you never intend to create any specific instances of the class. For example, you might never create “just” an Artist; each Artist is more specifically a Painter, Sculptor, Illustrator, and so on. A class that you create only to extend from, but not to instantiate from, is an abstract class. An abstract class is one from which you cannot create concrete objects, but from which you can inherit. You use the keyword abstract when you declare an abstract class.

Abstract classes are like regular classes in that they can contain data fields and methods. The difference is that you cannot create instances of abstract classes by using the new operator. Rather, you create abstract classes simply to provide a base class from which other objects may be derived. Abstract classes usually contain abstract methods, although methods are not required. An **abstract method** has no method statements; any class derived from a class that contains an abstract method must override the abstract method by providing a body (an implementation) for it. (Alternatively, the derived class can declare the method to be abstract; in that case, the derived class's children must implement the method.)

If you attempt to instantiate an object from an abstract class, you will receive a compiler error message.

A method that is declared virtual is not required to be overridden in a child class, but a method declared abstract must be overridden.

When you create an abstract method, you provide the keyword abstract and the intended method type, name, and parameters, but you do not provide statements within the method; you do not even supply curly braces. When you create a derived class that inherits an abstract method from a parent, you must use the keyword **override** in the method header and provide the actions, or implementation, for the inherited method within the derived class. In other words, you are required to code a derived class method to override any empty base class methods that are inherited.

For example, suppose you want to create classes to represent different animals. You can create a generic, abstract class named Animal so you can provide generic data fields, such as the animal's name, only once. An Animal is generic, but each specific Animal, such as Dog or Cat, makes a unique sound. If you code an abstract Speak() method in the abstract Animal class, then you require all future Animal derived classes to override the Speak() method and provide an implementation that is specific to the derived class. Figure 10-27 shows an abstract Animal class that contains a data field for the name, a constructor that assigns a name, a Name property, and an abstract Speak() method.

```
abstract class Animal
{
   private string name;
   public Animal(string name)
   {
      this.name = name;
   }
   public string Name
   {
      get
      {
         return name;
      }
   }
   public abstract string Speak();
}
```

### Figure 10-27 Animal class

The Animal class in Figure 10-27 is declared to be abstract. (The keyword is shaded.) You cannot place a statement such as Animal myPet = new Animal("Murphy"); within a program, because the program will not compile. Because Animal is an abstract class, no Animal objects can exist.

You create an abstract class like Animal so that you can extend it. For example, you can create Dog and Cat classes as shown in Figure 10-28. Because the Animal class contains a constructor that requires a string argument, both Dog and Cat must contain constructors that provide string arguments for their base class.

```
class Dog : Animal
{
    public Dog(string name) : base(name)
    {
    }

    public override string Speak()
    {
        return "woof";
    }
}

class Cat : Animal
{
    public Cat(string name) : base(name)
    {
    }

    public override string Speak()
    {
        return "meow";
    }
}
```

You can create an abstract class with no methods, abstract methods, but you cannot create an abstract method outside of an abstract class.

If a method that should be overridden in a child class has its own implementation, you declare the base class method to be virtual. If it does not have its own implementation, you declare the base class and the method to be abstract.

### Figure 10-28 Dog and Cat classes

The Dog and Cat constructors perform no tasks other than passing out the name to the Animal constructor. The overriding Speak() methods within Dog and Cat are required because the abstract parent Animal class contains an abstract Speak() method. The keyword override (shaded) is required in the method header. You can code any statements you want within the Dog and Cat class Speak() methods, but the Speak() methods must exist.

Figure 10-29 shows a program that implements Dog and Cat objects, and Figure 10-30 shows the output. Speak() operates correctly for each animal type.

```
using System;
public class DemoAnimals
{
    public static void Main()
    {
        Dog spot = new Dog("Spot");
        Cat puff = new Cat("Puff");
        Console.WriteLine(spot.Name + " says " + spot.Speak());
        Console.WriteLine(puff.Name + " says " + puff.Speak());
    }
}
```

### Figure 10-29 DemoAnimals program

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_482_0.png)

### Figure 10-30 Output of the DemoAnimals program

Figure 10-31 shows an alternate way to create the DemoAnimals program. In this version the Dog and Cat objects are passed to a method that accepts an Animal parameter. The output is the same as in Figure 10-30. The Name property and Speak() method operate polymorphically, acting appropriately for each object type.

```
using System;
public class DemoAnimals2
{
    public static void Main()
    {
        Dog spot = new Dog("Spot");
        Cat puff = new Cat("Puff");
        DisplayAnimal(spot);
        DisplayAnimal(puff);
    }
    internal static void DisplayAnimal(Animal creature)
    {
        Console.WriteLine(creature.Name + " says " + creature.Speak());
    }
}
```

### Figure 10-31 The DemoAnimals2 program

## Creating and Using Abstract Classes

- 1. An abstract class is one from which you cannot create concrete objects.
- 2. Unlike regular classes, abstract classes cannot contain methods.
- 3. When a base class contains an abstract method, its descendants must override it or declare it to be abstract.

The false statement is #2. Abstract classes are like regular classes in that they can contain data fields and methods. The difference is that you cannot create instances of abstract classes by using the new operator, rather, you create abstract classes simply to provide a base class from which other objects may be derived.

## Creating and Using Interfaces

Some object-oriented programming languages, notably C++, allow a subclass to inherit from more than one parent class. For example, you might create an Employee class that contains data fields pertaining to each employee in your organization. You also might create a Product class that holds information about each product your organization manufactures. When you create a Patent class for each product for which your company holds a patent, you might want to include product information as well as information about the employee who was responsible for the invention. In this situation, it would be convenient to inherit fields and methods from both the Product and Employee classes. The ability to inherit from more than one class is called multiple inheritance.

Multiple inheritance is a difficult concept, and programmers encounter many problems when they use it. For example, variables and methods in the parent classes may have identical names, creating a conflict when the child class uses one of the names. Additionally, as you already have learned, a child class constructor must call its parent class constructor. When two or more parents exist, this becomes a more complicated task: To which class should base refer when a child class has multiple parents?

For all of these reasons, multiple inheritance is prohibited in C#. However, C# does provide an alternative to multiple inheritance, known as an interface. Much like an abstract class, an interface is a collection of methods (and perhaps other members) that can be used by any class as long as the class provides a definition to override the interface's abstract
