abstract classes simply to provide a base class from which other objects may be derived. Abstract classes usually contain abstract methods, although methods are not required. An **abstract method** has no method statements; any class derived from a class that contains an abstract method must override the abstract method by providing a body (an implementation) for it. (Alternatively, the derived class can declare the method to be abstract; in that case, the derived class's children must implement the method.)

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

Figure 10-27 Animal class