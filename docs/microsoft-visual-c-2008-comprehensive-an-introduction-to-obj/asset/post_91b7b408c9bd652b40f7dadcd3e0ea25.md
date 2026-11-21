
```csharp
public class Employee
{
    private int empNum;
    protected double empSal;
    public Employee()
    {
        Console.WriteLine("Employee constructed");
    }
}
public class CommissionEmployee : Employee
{
    private double commissionRate;
    public CommissionEmployee()
    {
        Console.WriteLine("CommissionEmployee constructed");
    }
}
```

Figure 8-24 Employee and CommissionEmployee classes with parameterless constructors

```csharp
using System;
public class DemoSalesperson4
{
    public static void Main()
    {
        CommissionEmployee salesperson = new CommissionEmployee();
    }
}
```

Figure 8-25 The DemoSalesperson4 program

![](img/eb7f478c8faf5839c481ed4df6f56c8b_363_0.png)

Figure 8-26 Output of the DemoSalesperson4 program

## USING BASE CLASS CONSTRUCTORS THAT REQUIRE ARGUMENTS

When you create a class and do not provide a constructor; C# automatically supplies one that never requires arguments. When you write your own constructor for a class, you replace the automatically supplied version. Depending on your needs, the constructor you create for a class might require arguments. When you use a class as a base class and the class has a constructor that requires arguments, then you must make sure that any derived classes provide the base class constructor with what it needs.

When a base class constructor requires arguments, you must include a constructor for each derived class you create. Your derived class constructor can contain any number of statements; however, within the header of the constructor, you must provide values for any arguments required by the base class constructor. Even if you have no other reason for creating a derived class constructor, you must write the derived class constructor so it can call its parent's constructor.

The format of the portion of the constructor header that calls a base class constructor is base(list of arguments). The keyword base always refers to the superclass of the class in which you use it. For example, if you create an Employee class with a constructor that requires two arguments—an integer and a string—and you create a CommissionEmployee class that is a subclass of Employee, then the following code shows a valid constructor for CommissionEmployee:

```csharp
public CommissionEmployee() : base(1234, "XXX")
{
    // Other statements can go here
}
```

In this example, the CommissionEmployee constructor requires no arguments, but it passes two arguments to its base class constructor. Every CommissionEmployee passes 1234 and "XXX" to the Employee constructor. A different CommissionEmployee constructor might require arguments; then it could pass the appropriate arguments on to the base class constructor, as in the following example:

```csharp
public CommissionEmployee(int id, string name) : base(id, name)
{
    // Other statements can go here
}
```

Yet another CommissionEmployee constructor might require three or more arguments. Some arguments might be passed to the base class constructor, and some might be used within CommissionEmployee. Consider the following example:

```csharp
public CommissionEmployee(int id, string name, double rate) :
    base(id, name) // two parameters passed to base constructor
{
    CommissionRate = rate;
    // rate is used within child constructor
    // Other statements can go here
}
```

> NOTE Don't forget that a class can have many overloaded constructors. As soon as you create at least one constructor for a class, you can no longer use the automatic version.

> NOTE Although it seems as though you should be able to use the base class constructor name to call the base class constructor, C# does not allow you to do so. You must use the keyword base.

## TWO TRUTHS AND A LIE: WORKING WITH BASE CLASS CONSTRUCTORS

- 1. When you create any derived class object, the base class constructor executes first, followed by the derived class constructor.
- 2. When a base class constructor requires arguments, you must include a constructor for each derived class you create.
- 3. When a derived class's constructor requires arguments, all of the arguments must be passed to the base class constructor.

The false statement is #3. When a derived class constructor requires arguments, all of the arguments must be passed to the base class constructor. It might be possible that some arguments are passed to the base class constructor and others are used within the derived class constructor.

## CREATING AND USING ABSTRACT CLASSES

Creating classes is easier after you understand the concept of inheritance. When you create a child class, it inherits all the general attributes you need; you must create only the new, more specific attributes required by the child class. For example, a Painter and a Sculptor are more specific than an Artist. They inherit all the general attributes of Artists, but you must add the attributes and methods that are specific to Painter and Sculptor.

**DO IT** Nonabstract classes from which objects can be instantiated are called concrete classes.

Another way to think about a superclass is to notice that it contains the features shared by its subclasses. The derived classes are more specific examples of the base class type; they add features to the shared, general features. Conversely, when you examine a derived class, you notice that its parent is more general. Sometimes you create a parent class to be so general that you never intend to create any specific instances of the class. For example, you might never create "just" an Artist; each Artist is more specifically a Painter, Sculptor, Illustrator, and so on. A class that you create only to extend from, but not to instantiate from, is an abstract class. An abstract class is one from which you cannot create concrete objects, but from which you can inherit. You use the keyword abstract when you declare an abstract class.

**DON'T DO IT** If you attempt to instantiate an object of an abstract class, you will receive a compiler error message.

Abstract classes are like regular classes in that they can contain data fields and methods. The difference is that you cannot create instances of abstract classes by using the new operator. Rather, you create abstract classes simply to provide a base class from which other objects may be derived. Abstract classes usually contain abstract methods; although methods are not required. An abstract method has no method statements; any class derived from a class that contains an abstract method must override the abstract method by providing a body (an implementation) for it. (Alternatively, the derived class can declare the method to be abstract; in that case, the derived class's children must implement the method.)

**TIP** An abstract method is a virtual method. A virtual method is one whose behavior is determined by the implementation in a child class.

When you create an abstract method, you provide the keyword abstract and the intended method type, name, and arguments, but you do not provide statements within the method; you do not even supply curly braces. When you create a derived class that inherits an abstract method from a parent, you must use the keyword override in the method header and provide the actions, or implementation, for the inherited method within the derived class. In other words, you are required to code a derived class method to override the empty base class method that is inherited.

For example, suppose you want to create classes to represent different animals. You can create a generic, abstract class named Animal so you can provide generic data fields, such as the animal's name, only once. An Animal is generic, but each specific Animal, such as Dog or Cat, makes a unique sound that differs from Animal to Animal. If you code an abstract Speak() method in the abstract Animal class, then you require all future Animal derived classes to override the Speak() method and provide an implementation that is specific to the derived class. Figure 8-27 shows an abstract Animal class that contains a data field for the name, a constructor that assigns a name, a Name property, and an abstract Speak() method.

```csharp
abstract class Animal
{
    protected string name;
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

Figure 8-27 Animal class

The Animal class in Figure 8-27 is declared to be abstract. (The keyword is shaded.) You cannot place a statement such as Animal myPet = new Animal("Murphy"); within a program, because the program will not compile. Because Animal is an abstract class, no Animal objects can exist.

You create an abstract class like Animal so that you can extend it. For example, you can create Dog and Cat classes as shown in Figure 8-28. Because the Animal class contains a constructor that requires a string argument, both Dog and Cat must contain constructors that provide string arguments for their base class.

The Dog and Cat constructors perform no tasks other than passing out the name to the Animal constructor. The overriding Speak() methods within Dog and Cat are required because the abstract parent Animal class contains an abstract Speak() method. The

DOG
You can create an abstract class with no abstract methods, but you cannot create an abstract method outside of an abstract class.
