
constructor. The only time just one version of the constructor executes is when a client uses both an ID number and a salary as constructor arguments. In the future, if additional statements needed to be added to the class (for example, a decision that ensures an ID number was at least five digits at construction), the decision would be added only to the two-parameter version of the constructor, and all the other versions could use it.

## Understanding Constructors

- 1. Every class you create is automatically supplied with a public constructor with no parameters.
- 2. If you write a constructor for a class, you do not have a default constructor for the class.
- 3. Any constructor you write must have the same name as its class, and constructors cannot have a return type.

The false statement is #2. If you write a parameterless constructor for a class, it becomes the default constructor, and you lose the automatically supplied version. If you write only constructors that require parameters, then the class no longer contains a default constructor.

## Using Object Initializers

An object initializer allows you to assign values to any accessible members or properties of a class at the time of instantiation without calling a constructor with parameters. For example, assuming an Employee class has been created with a public IdNumber property and a parameterless constructor, you can write an object initializer as follows:

```
Employee aWorker = new Employee {IdNumber = 101};
```

In this statement, 101 is assigned to the aWorker object's IdNumber property. The assignment is made within a pair of curly braces; no parentheses are used with the class name. When this statement executes, the parameterless, default constructor for the class is executed first, and then the object initializer assignment is made.

For example, Figure 9-27 shows an Employee class that contains properties for IdNumber and Salary and a default constructor that assigns a value to Salary. Object initializers were a new feature in C# 3.0. For demonstration purposes, the constructor displays the current object's ID number and salary. The figure also shows a program that instantiates one Employee object and displays its value, and Figure 9-28 shows the output. When the object is created in the shaded statement, the constructor executes, assigning 99.99 to Salary, and displays the first line of output, showing IDNumber is still 0. After the object is constructed in the Main() method, the next output line is displayed, showing that the assignment of the ID number occurred after construction.

```csharp
using System;
public class DemoObjectInitializer
{
    public static void Main()
    {
        Employee aWorker = new Employee {IdNumber = 101};
        Console.WriteLine("Employee #{0} exists. Salary is {1}." ,
            aWorker.IdNumber, aWorker.Salary);
    }
}
class Employee
{
    public int IdNumber {get; set;}
    public double Salary {get; set;}
    public Employee()
    {
        Salary = 99.99;
        Console.WriteLine("Employee #{0} created. Salary is {1}." ,
            IdNumber, Salary);
    }
}
```

### Figure 9-27 DemoObjectInitializer program

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_409_0.png)

### Figure 9-28 Output of DemoObjectInitializer program

For you to use object initializers, a class must have a default constructor. That is, you either must not create any constructors or you must create one that requires no parameters.

Multiple assignments can be made with an object initializer by separating them with commas, as in the following:

```
Employee myAssistant = new Employee {IdNumber = 202,
Salary = 25.00};
```

This single code line has the same results as the following three statements:

```
Employee myAssistant = new Employee();
myAssistant.IdNumber = 202;
myAssistant.Salary = 25.00;
```

Using object initializers allows you to create multiple objects with different initial assignments without having to provide multiple constructors to cover every possible situation. Additionally, using object initializers allows you to create objects with different starting values for different properties of the same data type. For example, consider a class like the Box class in Figure 9-29 that contains multiple properties of the same type. The constructor sets the Height, Width and Depth properties to 1. You could write a constructor that accepts an integer parameter to be assigned to Height (using the default value 1 for the other dimensions), but then you could not write an additional overloaded constructor that accepts an integer parameter to be assigned to Width because the constructors would be ambiguous. However, by using object initializers, you can create objects to which you assign the properties you want. Figure 9-30 shows a program that declares three Box objects, each with a different assigned dimension, and Figure 9-31 shows the output, which demonstrates that each property was assigned appropriately.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_410_0.png)

> Object initializers have additional uses in LINQ statements. You will learn about LINQ in the chapter Data Queries and LINQ.

```
class Box
{
    public int Height {get; set;}
    public int Width {get; set;}
    public int Depth {get; set;}
    public Box()
    {
        Height = 1;
        Width = 1;
        Depth = 1;
    }
}
```

### Figure 9-29 The Box class

```
using System;
public class DemoObjectInitializer2
{
    public static void Main()
    {
        Box box1 = new Box {Height = 3};
        Box box2 = new Box {Width = 15};
        Box box3 = new Box {Depth = 268};
        DisplayDimensions(1, box1);
        DisplayDimensions(2, box2);
        DisplayDimensions(3, box3);
    }
    internal static void DisplayDimensions(int num, Box box)
    {
        Console.WriteLine("Box {0}: Height: {1} Width: {2} Depth: {3}",
            num, box.Height, box.Width, box.Depth);
    }
}
```

### Figure 9-30 The DemoObjectInitializer2 program

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_411_0.png)

### Figure 9-31 Output of the DemoObjectInitializer2 program

## Using Object Initializers

Assume a working program contains the following object initializer:
Invoice oneBill = new Invoice {Amount = 0};

- 1. You know that the Invoice class contains a default constructor.
- 2. You know that Amount is public.
- 3. You know that the Invoice class contains a single property.

> The false statement is #3. The Invoice class might have any number of properties, however, only one is being initialized in this statement.

## Overloading Operators

C# operators are the symbols you use to perform operations on objects. You have used many operators, including arithmetic operators (such as + and -) and logical operators (such as == and <). Separate actions can result from what seems to be the same operation or command. This occurs frequently in all computer programming languages, not just object-oriented languages. For example, in most programming languages and applications such as spreadsheets and databases, the + operator has a variety of meanings. A few of them include:

- - Alone before a value (called unary form), + indicates a positive value, as in the expression +7.
- - Between two integers (called binary form), + indicates integer addition, as in the expression 5 + 9.
- - Between two floating-point numbers (also called binary form), + indicates floating-point addition, as in the expression 6.4 + 2.1.

Expressing a value as positive is a different operation from using the + operator to perform arithmetic, so + is overloaded several times in that it can take one or two arguments and have a different meaning in each case. It also can take different operand types—you use a + to add two ints, two doubles, an int and a double, and a variety of other combinations. Each use results in different actions behind the scenes.

You have learned that when a language feature such as the plus sign has multiple meanings depending on the context, it is overloaded.

In addition to overloading, compilers often need to perform coercion, or implicit casting, when the + symbol is used with mixed arithmetic. For example, when an integer and floating-point number are added in C#, the integer is coerced into a floating-point number before the appropriate addition code executes. You learned about casting in Chapter 2.

Just as it is convenient to use a + between both integers and doubles to add them, it also can be convenient to use a + between objects, such as Employees or Books, to add them. To be able to use arithmetic symbols with your own objects, you must overload the symbols.

C# operators are classified as unary or binary, depending on whether they take one or two arguments, respectively. The rules for overloading are shown in the following list.
