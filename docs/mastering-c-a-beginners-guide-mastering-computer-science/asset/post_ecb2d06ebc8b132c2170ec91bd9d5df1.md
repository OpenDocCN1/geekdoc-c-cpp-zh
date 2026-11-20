
```csharp
// Field color
private string color;
public string Name
{
    // Getter of the property "Name."
    get
    {
        return this.name;
    }
    // Setter of the property "Name"
    set
    {
        this.name = value;
    }
}
public string Color
{
    // Getter of the property "Color"
    get
    {
        return this.color;
    }
    // Setter of the property "Color"
    set
    {
        this.color = value;
    }
}
// Default constructor
public Cat()
{
    this.name = "Unnamed";
    this.color = "gray";
}
// Constructor with parameters
public Cat (string name, string color)
{
    this.name = name;
    this.color = color;
}
// Method SayMiau
public void SayMiau()
{
    Console.WriteLine("Cat {0} said:
Miauuuuuu!", name);
}
}
```

The example class Cat explain the properties name and color, which in turn keep their values in the hidden (private) fields name and color. Not only that, two constructors are defined for developing instances of the class Cat, respectively, with and without parameters, and a method of the class SayMiau().

After the example class is defined, we can now move on to use it in the following way:

```
static void Main()
{
    Cat firstCat = new Cat ();
    firstCat.Name = "Tony";
    firstCat.SayMiau ();

    Cat secondCat = new Cat ("Pepy", "red");
    secondCat.SayMiau ();
    Console.WriteLine("Cat {0} is {1}.",
    secondCat.Name, secondCat.Color);
}
```

- Cat Tony said: Miauuuuuu!
- Cat Pepy said: Miauuuuuu!
- Cat Pepy is Red.

We saw a lucid example for defining and using classes, and in the section “Creating and Using Objects,” we are going to explain in detail how to create objects, how to access their properties, and how to call their methods, and this will help us to understand how this example works.

## System Classes

Calling the method Console.WriteLine(...) of the class System. The console is an example of the usage of a system class in C#. We can define system classes the classes defined in standard libraries for building applications with C# (or another programming language). They can be used in .NET applications (in particular those written in C#). Such are, for example, the classes String, Math, and Environment.

As we are already aware that the .NET Framework SDK comes with a set of programming languages (like C# and VB.NET), compilers, and a standard class library that gives thousands of system classes for accomplishing the most common tasks in programming like text processing, console-based input/output, collection classes, networking, parallel execution, database access, data processing, as well as developing web-based, Graphical User Interface (GUI), and mobile applications.

It is essential to know that the implementation of the logic in classes is encapsulated (hidden) inside them. For the programmer, it is vital what they do, not how they do it, and for this reason, a significant part of the classes is not publicly accessible (public). With system classes, the implementation is sometimes not accessible at all to the programmer. Thus, new layers of abstraction are built, which is one of the fundamental principles in OOP.

## Creating and Using Objects

Let us focus on creating and using objects in our programs, and it is doing with already well defined classes and mostly with system classes from .NET Framework.

The creation of objects from preliminarily defined classes during program implementation is done by the operator new. The newly created object is often assigned to the variable from type coinciding with the class of the object. We will note that in this assignment, the object is not copied, and only a reference to the newly created object is recorded in the variable (its address in the memory). Here is a simple example of how it works:

```
Cat someCat = new Cat();
```

The variable someCat of type Cat, we appropriate the newly created instance of the class Cat. The variable someCat remains in the stack, and its value (the instance of the class Cat) remains in the managed heap.

Now, we will take up a slightly different variant of the example above in which we set parameters when creating the object:

```
Cat someCat = new Cat("Jack", "brown");
```

In this case, we would like the objects someCat to represent a cat whose name is “jack” and is brown. We indicate this by using the words “jack” and “brown,” written in the brackets after the name of the class.

When creating an object with the operator new, two things would happen: Memory is set aside for this object, and its data members are initialized. The initialization is performed by a unique method called constructor. In the example above, the initializing parameters are really parameters of the constructor of the class.

As the member variables name and color of the class Cat are of a reference type (of the class String), they are also recorded in the dynamic memory (heap), and in the object itself are kept their references (addresses/ pointers).

## Releasing the Objects

An essential feature of working with objects in C# is that there is no need to manually tear them down and release the memory taken up by them. This is possible because of the embedded in .NET CLR system for cleaning the memory (garbage collector), which takes care of releasing unused objects instead of us. Objects to which there is no reference in the program at a particular moment instinctively released, and the memory they take up is released. This way, many potential bugs, and problems are controlled. If we would like to release a specific object manually, we have to destroy the reference to it, for example, this way:

```
someCat = null ;
```

## Access to Fields of an Object

The operator '.' (dot) does the access to the fields and properties of a given object, placed between the names of the object and the name of the field (or the property). The operator is not necessary in case we access field or property of a given class in the body of a method of the same class.

We can either access the fields and the properties to extract data from them or assign new data. In a property, the access is implemented in the same way as in a field—C# gives us this ability. The keywords achieve this get and set in the definition of the property, which performs respectively extraction of the value of the property and assignment of a new value. In the description of the class Cat (given above), the properties are Name and Color.

## Access to the Memory and Properties of an Object—Example

We will give an example of using a property of an object and using the already explained above class Cat. We develop an instance myCat of the class Cat and assign "James" to the property Name. After that, we print on the standard output a formatted string with the name of our Cat. You can see an implementation of the example:

```
class CatManipulating
{
    static void Main()
    {
        Cat myCat = new Cat();
        myCat.Name = "James";
        Console.WriteLine("The name of my
cat is {0} ",
myCat.Name );
    }
}
```

## Calling Methods of Objects

Calling the methods of a given object is done through the invocation operator () and with the help of the operator '.' (dot). The operator '.' (dot) is not obligatory only if the method is called in the body of another method of the same class. Calling a method is performed by its name followed by () or (<parameters>) for the case when we give it some arguments.

Now is the moment to mention that methods of classes have access modifiers private, public, or protected with which the potential to call them could be restricted. For now, it is enough to know that the access modifier public does not introduce any restrictions for calling the method, i.e., makes it publicly available.

## Calling Methods of Objects–Example

We will complement the example we already provided as we call the method SayMiau of the class Cat. Here is the result:

```
class CatManipulating
{
static void Main()
{
Cat myCat = new Cat();
```
