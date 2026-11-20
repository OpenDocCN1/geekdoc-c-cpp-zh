

We create an array of three Shapes.

```
foreach (Shape shape in shapes)
{
    Console.WriteLine(shape.Area());
}
```

You will be expected to go through each shape and call the Area() method on it. The compiler returns the most suitable method for each shape. This defines the essence of polymorphism.

## IMPLEMENTATION OF OOP

The main idea behind OOP is to have in a single unit both data and the methods that manage the data; such units are called an object. All OOP languages offer mechanisms that help you implement the object-oriented model—encapsulation, inheritance, polymorphism, and reusability.²

## Encapsulation

Encapsulation puts together code and the data it regulates keeps them both safe. Encapsulation is a protective tool that prevent code and data from being hacked by other code located outside the container.

## Inheritance

Inheritance is the process by which one object receives the properties of another object. Inheritance is most useful when you have to upgrade functionality of an existing type. For instance, all .NET classes inherit from the System.Object class, so a class can hold new functionality as well as use the existing object's class functions and features.

## Polymorphism

Polymorphism is a feature that allows one interface to be used for a general class of action. This concept is at times defined as “one interface, multiple actions.” The specific action is determined by the exact nature of circumstances.

## Reusability

Once a class has been scripted and debugged, it can be shared with other programmers for use in their own programs. This is called reusability. A programmer can use an existing class and, without optimizing it, add additional features if necessary.

This simple one-class console “Hello world” program elaborate many fundamental concepts:

```
using System;
namespace oops
{
    //class definition
    public class SimpleHelloWorld
    {
        //Entry point of the program
        static void Main(string[] args)
        {
            //print "Hello world"
            Console.WriteLine("Hello World!");
        }
    }
}
```

On line 1, a using directive points to the compiler that this source file refers to classes and constructs declared within the System namespace. Line 6 with the public keyword shows the program accessibility scope for other applications or components.

In line 7, we can see opening curly brace ("{"), which point out the beginning of the SimpleHelloWorld class body. Everything belongs to the class, like fields, properties, and methods appear in the class body between the opening and closing braces. The static keyword in the Main() method states that this method would be implemented without instantiating the class.

## Compiling the Program

It is possible to compile a C# program into either an assembly or a module. If the program has one class that includes a Main() method, then it can be compiled directly into an assembly. This file has a ".exe" extension. A program with no Main() method can be compiled into a module as in the following:

```
csc /target:module "program name"
```

You can then compile this program by F9 or by simply running the C# command line compiler (csc.exe) against the source file like the following:

```
csc oops.cs
```

## Classes and Objects

Classes could be perceived as special types of templates from which you can create objects. Each object has its data and methods to manipulate and access that data. The class defines the data and the functionality that each object of that class can contain.

A class declaration consists of a class header and body. The class header contain modifiers, attributes, and the class keyword. The class body encapsulates the members of the class, which are the data members and member functions. The syntax of a class declaration is as follows:

- Attributes accessibility modifiers class identifier: baselist (body)

Attributes can bring additional context to a class, like adjectives. The following table lists the accessibility keywords:³

| Keyword | Description |
|---|---|
| Public | Public class is visible in the current and referencing assembly. |
| Private | Visible inside current class. |
| Protected | Visible inside current and derived class. |
| Internal | Visible inside containing assembly. |
| Internal protected | Visible inside containing assembly and descendent of the current class. |

In addition, you can use modifiers to refine the declaration of a class. The list of all modifiers defined in the table are as follows:4

| Modifier | Description |
| --- | --- |
| Sealed | Class can't be inherited by a derived class |
| Static | Class contains only static members |
| Unsafe | The class that has some unsafe construct likes pointers. |
| Abstract | The instance of the class is not created if the Class is abstract. |

## Multiple Class Declaration

Sometimes circumstances need multiple classes to be declared in a single namespace. Therefore, it is not require to add a separate class to the solution. Instead, you can introduce the new class into the existing program.cs or another one as in the following:5

```
using System;
namespace oops
{
    class Program
    {
        public void MainFunction()
        {
            Console.WriteLine("Main class");
        }
        static void Main(string[] args)
        {
            //main class instance
            Program obj = new Program();
            obj.MainFunction();

            //other class instance
            demo dobj = new demo();
            dobj.addition();
        }
    }

    class demo
    {
        int x = 10;
        int y = 20;
        int z;

        public void addition()
        {
            z = x + y;
            Console.WriteLine("other class in Namespace");
            Console.WriteLine(z);
        }
    }
}
```

Here, in this example, we are creating an extra class “demo” in the program.cs file at line 12. And after that, we instantiate the demo class with the program class inside the Main() entry in lines 6 to 11.

## Partial Classes

Typically, a class will occupy a single file. However, when multiple developers require access to the same class, having the class in multiple files can be helpful. The partial keywords let a class span multiple source files. When compiled, the elements of the partial types are collected into a single assembly.

There are certain rules for defining a partial class as in the following:

- A partial type must have the same accessibility.
- The "partial" keyword precedes each partial type.
- If the partial type is sealed or omitted, then the entire class will be abstract.

In the following example, we include two files, partialPart1.cs and partialPart2.cs, and declare a partial class, partialclassDemo, in both classes:

```
partialPart1.cs
using System;
namespace oops
{
    public partial class partialclassDemo
    {
        public void method1()
        {
            Console.WriteLine("method from part1 class");
        }
    }
}
```

```
partialPart2.cs
using System;
namespace oops
{
    public partial class partialclassDemo
    {
        public void method2()
        {
            Console.WriteLine("method from part2 class");
        }
    }
}
```

And finally, we are creating an instance of the partialclassDemo in the program.cs file as the following:

```
Program.cs
using System;
namespace oops
{
    class Program
    {
        static void Main(string[] args)
        {
            //partial class instance
            partialclassDemo obj = new partialclassDemo();
            obj.method1();
            obj.method2();
        }
    }
}
```

## Static Classes

A static class is declared using the “static” keyword. If the class is declared as static, then the compiler never creates an instance of the class. All the member fields, properties, and functions should be declared as static, and they are accessed by the class name directly, not by a class instance object. To illustrate with an example:

```
using System;
namespace oops
{
    static class staticDemo
    {
        //static fields
        static int x = 10, y;
        //static method
        static void calcute()
        {
            y = x * x;
            Console.WriteLine(y);
        }
        static void Main(string[] args)
        {
            //function calling directly
            staticDemo.calcute();
        }
    }
}
```

## Constructor and Destructor

A constructor is a specialized function that is used to initialize fields. A constructor has the same name as the class. Instance constructors are called with the new operator and

