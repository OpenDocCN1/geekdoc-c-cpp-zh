
## The code for the cloneable Product class

```
public class Product : IDisplayable, ICloneable
{
    public string Code { get; set; }
    public string Description { get; set; }
    public decimal Price { get; set; }

    public Product(string Code, string Description, decimal Price)
    {
        this.Code = Code;
        this.Description = Description;
        this.Price = Price;
    }

    public string GetDisplayText(string sep) =>
        this.Code + sep + this.Description + sep + this.Price.ToString("c");

    public object Clone()
    {
        Product p = new Product();
        p.Code = this.Code;
        p.Description = this.Description;
        p.Price = this.Price;
        return p;
    }
}
```

## Code that creates and clones a Product object

```
Product p1 = new Product("BJWN", "Murach's Beginning Java with NetBeans",
    57.50m);

Product p2 = (Product)p1.Clone();
p2.Code = "BJWE";
p2.Description = "Murach's Beginning Java with Eclipse";
Console.WriteLine(p1.GetDisplayText("\n") + "\n");
Console.WriteLine(p2.GetDisplayText("\n") + "\n");
```

## The output that's displayed by the code shown above

```
BJWN
Murach's Beginning Java with NetBeans
$57.50

BJWE
Murach's Beginning Java with Eclipse
$57.50
```

## How to use an interface as a parameter

Figure 15-6 shows how to use an interface as a parameter of a method. To do that, you code the name of the interface as the parameter type as shown in the first example. Here, a method named CreateList accepts two parameters: an object that implements ICloneable and an integer. This method returns a list that’s filled with copies of the object specified by the first parameter. The number of copies to be included in the list is specified by the second parameter. To generate the copies, the CreateList method uses the Clone method of the object that’s passed to it.

The second example shows how to code a method named WriteToConsole that accepts the IDisplayable interface as a parameter. This method uses the GetDisplayText method of the IDisplayable interface to return the display text for the object. Then, it uses the WriteLine method of the Console object to print this text to the console.

When you declare a method that accepts an interface as a parameter, you can pass any object that implements that interface to the method. This is illustrated in the third code example in this figure. Here, a new Product object is created and stored in a variable named product. Then, the CreateList method is used to create three copies of the Product object. And finally, the WriteToConsole method is used to write each Product object to the console. You can see the result in the last example in this figure.

The key point here is that the CreateList method doesn’t know what type of object it’s cloning. All it knows is that the object implements the ICloneable interface, which means that it has a Clone method. Similarly, the WriteToConsole method doesn’t know what type of object it’s writing to the console. All it knows is that the object implements the IDisplayable interface. Both of these methods work for the Product object because the Product class implements ICloneable and IDisplayable.

This example illustrates an even larger point. In short, a Product object can be thought of as an ICloneable or IDisplayable object. As a result, you can supply a Product object anywhere an ICloneable or IDisplayable object is expected. In this figure, interfaces are used to specify the type for a parameter of a method. However, interfaces can also be used to specify a type in other places too. For example, an interface can be used as a return type for a method. Similarly, an interface can be used to specify the type of a property. And anywhere an interface is used to specify a type, you can supply any object that implements that interface.

## A CreateList method that uses an interface as a parameter

```
public static List<object> CreateList(ICloneable obj, int count)
{
    List<object> objects = new List<object>();
    for (int i = 0; i < count; i++)
    {
        object o = obj.Clone();
        objects.Add(o);
    }
    return objects;
}
```

## A WriteToConsole method that uses an interface as a parameter

```
public static void WriteToConsole(IDisplayable d) =>
    Console.WriteLine(d.GetDisplayText("\n") + "\n");
```

## Code that uses these methods

```
Product product = new Product("CS15", "Murach's C# 2015", 56.50m);
List<object> products = CreateList(product, 3);
foreach (Product p in products)
{
    WriteToConsole(p);
}
```

## The output displayed by the code shown above

CS15
Murach's C# 2015
$56.50

CS15
Murach's C# 2015
$56.50

CS15
Murach's C# 2015
$56.50

## Description

- You can declare a parameter that’s used by a method as an interface type. Then, you can pass any object that implements the interface to the parameter.
- Since the Product class implements both the ICloneable and IDisplayable interfaces, it can be passed as an argument to a method that accepts an object of the ICloneable or IDisplayable type.

## How to work with generics

In chapter 8, you learned how to work with generic collections such as ones defined by the List<>, SortedList<>, Stack<>, and Queue<> classes. Most of the time, you can use these or other collections from the .NET Framework whenever you need to work with a collection of objects. However, there may be times when you need to use generics to define your own generic collection to add some functionality that isn’t available from the generic collections of the .NET Framework. If so, the topics that follow show you how to do that. In addition, they shed some light on the inner workings of the generic collections available from the .NET Framework.

## How to code a class that defines a generic collection

Part 1 of figure 15-7 shows a class named CustomList<> that defines a generic collection. Although this class is simple and doesn’t provide any additional functionality that improves upon the List<> class, it illustrates all of the basic principles that are needed to define a generic collection.

To start, a data type variable named T is declared within the angle brackets immediately after the class name. This variable represents the data type that’s specified for the class when an object is created from the class. For example, if you create a custom list class like this

```
CustomList<Product> products = new CustomList<Product>();
```

the compiler substitutes the Product type wherever the T variable is coded. As a result, when you code the CustomList class, you can use the T variable to represent the data type that’s specified for the class.

To start, this class declares a private List<> variable of type T. As a result, this private list can store any data type. Then, the Add method adds an object of type T to the private list. Next, the read-only indexer for this class returns an object of type T at the specified index, and the Count property returns the number of items in the list. Finally, this class declares a standard ToString method that returns a string that represents the objects of type T that are stored in the list.

Although this CustomList class uses T as the name of the type parameter for the class, you can use any parameter name here. For example, you could use a longer name such as DocumentType. However, most generic classes use T as the name of the type parameter. The main exception to this rule is the generic collections that work with dictionaries that contain keys and values. These generic collections typically use K for the key type and V for the value type like this:

```
public class CustomDictionary<K, V>
```

Incidentally, this shows how to define a generic class that accepts two type parameters, which is possible but rare.

## A CustomList<> class that uses generics

```
public class CustomList<T>
{
    private List<T> list = new List<T>();

    // an Add method
    public void Add(T item) => list.Add(item);

    // a read-only indexer
    public T this[int i] => list[i];

    // a read-only property
    public int Count => list.Count;

    // the ToString method
    public override string ToString()
    {
        string listString = "";
        for (int i = 0; i < list.Count; i++)
        {
            listString += list[i].ToString() + "\n";
        }
        return listString;
    }
}
```

## Description

- You can use generics to define a type-safe collection that can accept elements of any type.
- To define a class for a generic collection, you code angle brackets after the name of the class, and you specify the type parameter within these brackets. Then, within the class, you can use the type parameter anywhere that a data type might be used. For example, you can use it as a return type or parameter type for a method.
- By convention, most programmers use the letter T as the type parameter for most classes. However, you can use any parameter name here.
