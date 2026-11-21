
## How to implement an interface

Figure 15-4 shows how to code a class that implements one or more interfaces. To do that, you code the class name, followed by a colon and a list of the interfaces on the class declaration. Note that if the class also inherits another class, you must list the class before the interfaces.

The three class declarations in this figure illustrate how this works. The first class declaration is for a Product class that implements the ICloneable interface. The second class declaration is for a Product class that implements two interfaces: ICloneable and IDisplayable. And the third class declaration is for a Book class that inherits the Product class and implements the ICloneable and IDisplayable interfaces.

After you declare a class that implements an interface, you must define each member of the interface. In figure 15-1, for example, you saw a version of the Product class that implements the IDisplayable interface. Remember too that an interface can inherit other interfaces. In that case, you must also define the members of the inherited interfaces.

### The syntax for implementing an interface

```
public ref class ClassName : [BaseClassName,] InterfaceName1
[, InterfaceName2]...
```

### A Product class that implements ICloneable

```
public ref class Product : ICloneable
```

### A Product class that implements two interfaces

```
public ref class Product : ICloneable, IDisplayable
```

### A class that inherits a class and implements two interfaces

```
public ref class Book : Product, ICloneable, IDisplayable
```

### Description

- To declare a class that implements one or more interfaces, type a colon after the class name, then list the interfaces that the class implements.
- If a class inherits another class, you must include the name of the inherited class before the names of any interfaces the class implements.

## A Product class that implements the ICloneable interface

Now that you’ve seen the basic skills for creating and implementing interfaces, figure 15-5 presents an example of a Product class that implements the IDisplayable and ICloneable interfaces. This example is similar to the example that was shown in figure 15-1.

The Product class begins by declaring three public fields named Code, Description, and Price. Then, after the constructors for the class, the GetDisplayText method provides the implementation for the IDisplayable interface, and the Clone method provides the implementation for the ICloneable interface. The Clone method creates a new product, copies the Code, Description, and Price values from the current product to the new product, and returns the new product.

The second code example in this figure illustrates how you can use the Clone and GetDisplayText methods of the Product class. First, a Product^ variable named p1 is declared and a new product is created and assigned to it. Then, a second Product^ variable named p2 is declared, and the Clone method of the p1 product is used to create a copy that’s assigned to this variable. Notice that because the Clone method returns an Object^ type, the return value must be cast to the Product^ type so it can be assigned to the p2 variable. Next, the Code and Description fields of the second object are modified. Finally, the last two statements use the GetDisplayText method to display both products. As you can see, both products contain different data, which proves that the clone worked.

In this example, the data of a Product object is stored in three fields with built-in value types. But what if you wanted to clone a more complicated object with fields that represent other objects? For example, consider an Invoice class with a Customer property that returns a Customer object that’s stored in a private field. In that case, you can clone the Invoice object using either a shallow copy or a deep copy.

If you use a shallow copy, the Customer field of the cloned Invoice object would refer to the same Customer object as the original Invoice object. In contrast, if you use a deep copy, the Customer field of the cloned Invoice object would refer to a clone of the Customer object. The easiest way to accomplish that would be to implement the ICloneable interface in the Customer class and then call the Clone method of this class from the Invoice object. However, you could also clone the Customer object within the Clone method of the Invoice class.

As defined by the ICloneable interface, the Clone method doesn’t specify whether the returned value should be a deep copy or a shallow copy. So you can implement whichever type of copy you think is most appropriate for a class. Just be sure to specify whether the Clone method returns a deep copy or a shallow copy in the class documentation so users of the class will know what to expect when they use the Clone method.

### The code for the cloneable Product class

```
public ref class Product : IDisplayable, ICloneable
{
    public: String^ Code;
    public: String^ Description;
    public: double Price;

    public: Product() {}

    public: Product(String^ Code, String^ Description, double Price)
    {
        this->Code = Code;
        this->Description = Description;
        this->Price = Price;
    }

    public: String^ GetDisplayText(String^ sep)
    {
        return this->Code + sep + this->Description +
            sep + this->Price.ToString("c");
    }

    public: virtual Object^ Clone()
    {
        Product^ p = gcnew Product();
        p->Code = this->Code;
        p->Description = this->Description;
        p->Price = this->Price;
        return p;
    }
};
```

### Code that creates and clones a Product object

```
Product^ p1 = gcnew Product("JAWS", "Murach's Beginning Java 2, JDK 5",
    52.50);
Product^ p2 = (Product^)p1->Clone();
p2->Code = "JSE6";
p2->Description = "Murach's Java SE 6";
MessageBox::Show(p1->GetDisplayText("\n"), "ICloneable Interface");
MessageBox::Show(p2->GetDisplayText("\n"), "ICloneable Interface");
```

### The resulting dialog boxes

![](img/d01353d46586237b3644ce924377c2d1_460_0.png)

![](img/d01353d46586237b3644ce924377c2d1_460_1.png)

## How to use an interface as a parameter

Figure 15-6 shows how to use an interface as a parameter of a method. To do that, you code the name of the interface as the parameter type as shown in the first example. Here, a method named CreateList accepts two parameters: an object that implements ICloneable and an integer. This method returns a list that's filled with copies of the object specified by the first parameter. The number of copies to be included in the list is specified by the second parameter. To generate the copies, the CreateList method uses the Clone method of the object that's passed to it.

The second example shows how to code a method named DisplayMessage that accepts an IDisplayable object as a parameter. This method uses the GetDisplayText method of the IDisplayable interface to return the display text for the object. Then, it uses the Show method of the MessageBox class to display this text in a dialog box.

When you declare a method that accepts an interface as a parameter, you can pass any object that implements that interface to the method. This is illustrated in the third code example in this figure. Here, a new Product object is created and stored in a variable named product. Then, the CreateList method is used to create three copies of the Product object. And finally, the DisplayMessage method is used to display each Product object in a dialog box. You can see the result in the dialog boxes shown in this figure.

The key point here is that the CreateList method doesn't know what type of object it's cloning. All it knows is that the object implements the ICloneable interface, which means that it has a Clone method. Similarly, the DisplayMessage method doesn't know what type of object it's displaying. All it knows is that the object implements the IDisplayable interface. Both of these methods work for the Product object because the Product class implements ICloneable and IDisplayable.

This example illustrates an even larger point. In short, a Product object can be thought of as an ICloneable or IDisplayable object. As a result, you can supply a Product object anywhere an ICloneable or IDisplayable object is expected. In this figure, interfaces are used to specify the type for a parameter of a method. However, interfaces can also be used to specify a type in other places too. For example, an interface can be used as a return type for a method. Similarly, an interface can be used to specify the type of a property. And anywhere an interface is used to specify a type, you can supply any object that implements that interface.
