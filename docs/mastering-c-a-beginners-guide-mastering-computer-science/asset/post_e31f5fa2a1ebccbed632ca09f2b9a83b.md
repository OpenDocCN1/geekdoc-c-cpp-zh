
Everything in OOP is put together as self-sustainable “objects.” An object is a combination of functions, variables, and data that performs a set of related activities. When the object performs those activities, it defines the object’s behavior. Furthermore, an object is an instance of a class.

OOP provides several advantages over the other programming models like:

- The precise and clear modular approach for programs offers easy understanding and maintenance.
- Classes and objects built in the project can be used across the project.
- The modular approach lets different modules exist independently, thereby allowing several other developers to work on different modules together. OOP systems can be easily upgraded from small to large systems.
- Multiple instances of objects coexist without any kind of interference.
- It can be possible to map the objects in the problem domain to those in the program.
- By using inheritance, we can definitely eliminate redundant code and extend the use of existing classes.
- Message passing techniques are used for communication between objects which would, in essence, makes the interface descriptions with external systems much more uncomplicated.
- The data-centered design approach help us to capture more details of the model in an implementable form.
- It is effortless to partition the work into a project based on objects.
- The principle of data hiding allow the programmer build secure programs that the code cannot invade in other parts of the program.

## WHAT IS OOP

As we discussed above, OOP is a programming model that run on a principle that spin around objects rather than action or logic. It enables the users to create objects based on the requirement and then create methods to operate upon those objects.

Working on these objects to get the desired result is ultimately the goal of OOP.

## Basic Principles Concept in C# Programming

- Abstraction.
- Polymorphism.
- Encapsulation.
- Inheritance.

The abstraction gives you focus on what the exact object does instead of how it does and is the process of hiding the working style of an object and showing the information of an object understandably. Polymorphism is the process of using an operator or run in different ways for different data inputs. The encapsulation conceals the implementation details of a class from other objects. The inheritance is a way to form new classes using classes that have already been explained.

## Structure of OOP

The building blocks or structure of OOP include the following:

- Classes: are user-defined data types that work as the design for individual attributes, methods, and objects.
- Objects: are examples of a class developed with precisely defined data. Objects can correspond to real-world objects or abstract entities. When class is defined firstly, the description is the only object that is defined.
- Attributes: are specifically marked in the class template and represent the state of an object. Objects normally have data located in the attributes section. And class attributes belong to the class itself.
- Methods: are functions that are set inside a class that elaborate the nature of an object. Each method included in class definitions starts with reference to an instance object. Moreover, the subroutines attached to object are referred to as instance methods. Programmers typically apply methods to preserve functionality encapsulated inside one object at a time.

In this, Class and objects are the two main aspects of OOP.

## Class

A class is an assembly of objects and represents a description of objects that share the same attributes and actions. It is used to narrate all of the characteristics and behavior of a type of Object.

Once instantiated, an object is generated that has all of the properties, methods, and other behavior defined within the Class.

A class should not be added with an object. The Class is the abstract concept for an object that is created at design time by the programmer. The objects based upon the Class are the concrete instances of the Class that occurs at run-time. For example, the Car class will define that all cars have a make, model, and color. The syntax and declaration example of Class:

```
namespace ClassTest
{
    public class Vehicle
    {
        //your code goes here..
    }
}
```

## Instantiating the Class

```
static void Main(string[] args)
{
    Vehicle car = new Vehicle();
    Console.WriteLine(car.ToString()); //
Outputs "ClassTest.Vehicle"
}
```

## Objects

Objects are fundamental building blocks of a C# OOP program. An object is a combination of methods and data. The data and the methods are called members of an object. In an OOP program, we develop objects. These objects communicate together through methods. Each Object can send messages, receive messages, and process data.

For creating an object, there are two steps. First, we define a class. A class is actually a template for an object. It is a design that elaborates the state and behavior that the objects of the class all share. A class can be used to create as many objects. Objects made at runtime from a class are called instances of that particular Class.

For example, a “Car” usually has common elements such as Car color, engine, mileage, etc. In OOP terminology, these would be called a Class Properties or Attributes of a Bike object. Here is an example of an Object:

```
public class Car
{
    //This is the class that include
    all properties and behavior of an object
Car //here are some properties of class
public string color;
public string engine;
public int mileage;
Car //here is some behavior of class
public string GetColor()
{
    return "red";
}
public int GetMileage()
{
    return 24;
}
}
```

Now, to access Car class, we need to create the object of the Car class and then access its Methods and objects:

```
//It is also considered as an "Instance of
a Car Class"
Car objCar = new Car ();
//Accessing Car class methods
objCar.GetColor ();
objCar.GetMileage ();
```

## Method

Methods are a kind of function defined interior the body of a class. They are used to carry out operations with the attributes of your objects. Methods bring modularity to your programs.

Methods are important in the encapsulation concept of the OOP paradigm as it is clearly explained through an example that we might have a Connect() method in your AccessDatabase class. We need not be aware of how precisely the method Connect() attach to the database. We are only aware that it is used to connect to a database. This is crucial in dividing responsibilities in programming, particularly in large applications.

Objects group state and behavior, and methods represent the behavioral part of the objects:

```
using System;
public class Circle
{
    private int radius;
    public void SetRadius(int radius)
    {
        this.radius = radius;
    }
    public double Area()
    {
        return this.radius * this.radius *
        Math.PI;
    }
}
public class Methods
{
    static void Main()
    {
        Circle c = new Circle();
        c.SetRadius(5);
        Console.WriteLine(c.Area());
    }
}
```

We have a Circle class in the code example. We define two methods.

- 1. private int radius: We have one member field. It is the radius of the circle. The private keyword is an access specifier. It explains that the variable is restricted to the outside world. If we want to modify this variable from the outside, we should use the publicly available SetRadius() method. This way, we protect our data.

- 2. public void SetRadius(int radius)

```
{
    this.radius = radius;
}
```

This is the SetRadius() method. This variable is a particular variable which we use to access the member fields from methods. This.radius is an instance variable, while the radius is a local variable, it is valid only inside the SetRadius() method:

```
Circle c = new Circle();
c.SetRadius(5);
```

We make an instance of the Circle class and fix its radius by calling the SetRadius() method on the Object of the circle. We have to use the dot operator to call the method here:

```
public double Area()
{
    return this.radius * this.radius *
    Math.PI;
}
```

The Area() method returns the area of a circle.

## Encapsulation

Encapsulation is the process of enclosing or keeping one or more items within a single physical or logical package. In OOP methodology, it stops access to implementation details.
