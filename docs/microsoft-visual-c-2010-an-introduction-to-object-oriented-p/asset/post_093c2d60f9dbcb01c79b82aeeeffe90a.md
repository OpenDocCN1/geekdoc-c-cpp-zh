
The Carpet class contains one private method named CalcArea(). As you examine the code in the TestCarpet class in Figure 9-14, notice that Width and Length are set using an assignment operator, but Area is not. The TestCarpet class can make assignments to Width and Length because these properties are public. However, you would not want a client program to assign a value to Area because the assigned value might not agree with the Width and Length values. Therefore, the Area property is a read-only property—it does not contain a set accessor, and no assignments by clients are allowed. Instead, whenever the Width or Length properties are set, the private CalcArea() method is called from the accessor. The CalcArea() method is defined as private because there is no reason for a client class like TestCarpet to call CalcArea(). The Carpet class's own accessors should call CalcArea() only after a valid value has been assigned to the Length or width field. You create a method to be private when it should be called only by other methods or accessors within the class and not by outside classes.

Programmers probably create private methods more frequently than they create public data fields. Some programmers feel that the best style is to use public methods that are nothing but a list of method calls with descriptive names. Then, the methods that actually do the work are all private.

## More About public and private Access Modifiers

- 1. Good object-oriented techniques require that data should usually be hidden and access to it should be controlled by well-designed accessors.
- 2. Although private fields, methods, and accessors are the norm, occasionally you need to create public versions of them.
- 3. When you define a named constant within a class, it is always static; that is, the field belongs to the entire class, not to any particular instance of the class.

## Understanding the this Reference

When you create a class, only one copy of the class code is stored in computer memory. However, you might eventually create thousands of objects from the class. When you create each object, you provide storage for each of the object's instance variables. For example, Figure 9-16 shows part of a Book class that contains only three fields, a property for the title field, and an advertising message method. When you declare several Book objects, as in the following statements, each Book object requires separate memory locations for its title, numPages, and price:

```
Book myBook = new Book();
Book yourBook = new Book();
```

```
class Book
{
   private string title;
   private int numPages;
   private double price;
   public string Title
   {
      get
      {
         return title;
      }
      set
      {
         title = value;
      }
   }
   public void AdvertisingMessage()
   {
      Console.WriteLine("Buy it now: {0}", Title);
   }
}
```

Figure 9-16 Partially developed Book class

A fully developed Book class would most likely contain properties for the other data fields. This version excludes those properties to keep the example short.

When you compile the Book class, you receive warnings that the price field and fields are never used. The omission was purposeful for this demonstration program.

An object's nonstatic fields are "instance variables" because there is a stored version for each object instance.

Storing a single Book object requires allocating storage space for three separate fields; the storage requirements for Book objects used by a library or retail bookstore would be far more considerable, but necessary—each Book must be able to "hold" its own data, including publisher, date published, author, ISBN, and so on. If each Book object also required its own copy of each property and method contained in the class, the storage requirements would multiply. It makes sense that each Book needs space to store its unique title and other data, but because every Book uses the same methods, storing multiple copies is wasteful and unnecessary.

Fortunately, each Book object does not need to store its own copy of each property and method. Whether you make the method call myBook.AdvertisingMessage() or yourBook.AdvertisingMessage(), you access the same AdvertisingMessage() method. However, there must be a difference between the two method calls, because each displays a different title in its message. The difference lies in an implicit, or invisible, reference that is passed to every instance method and property accessor. The implicitly passed reference is the **this reference**. The this reference is the address of the object to which the method applies. When you call the method myBook.AdvertisingMessage(), you automatically pass the this reference to the method so the method knows which instance of Book to use.

Only nonstatic methods receive a this reference. Nonstatic methods are instance methods—they can work differently and appropriately for each object—so it makes sense that they receive a this reference.

You can explicitly refer to the this reference within an instance method or property, as shown in Figure 9-17. When you refer to Title (or title) within a Book class method or accessor, you are referring to the title field of “this” Book—the Book whose name you used in the method call—perhaps myBook or yourBook. Using the shaded keywords in Figure 9-17 is not required; your version of the methods shown in Figure 9-16 (where this was implied but not written explicitly) works just as well. Figure 9-18 shows an application that uses the Book class, and Figure 9-19 shows the output.

The this reference is aptly named. When you execute a nonstatic method such as myBook.AdvertisingMessage(), you might ask yourself which object’s data will be used in the method. The answer is “This object’s (myBook’s) data.”

```
class Book
{
    private string title;
    private int numPages;
    private double price;
    public string Title
    {
        get
        {
            return this.title;
        }
        set
        {
            this.title = value;
        }
    }
    public void AdvertisingMessage()
    {
        Console.WriteLine("Buy it now: {0}", this.Title);
    }
}
```

Figure 9-17 Book class with methods explicitly using this references

```
using System;
public class CreateTwoBooks
{
    public static void Main()
    {
        Book myBook = new Book();
        Book yourBook = new Book();
        myBook.Title = "Silas Marner";
        yourBook.Title = "The Time Traveler's Wife";
        myBook.AdvertisingMessage();
        yourBook.AdvertisingMessage();
    }
}
```

Figure 9-18 Program that declares two Book objects

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_401_0.png)

Figure 9-19 Output of CreateTwoBooks program

The Book class in Figure 9-17 worked without adding the explicit references to this. However, you should be aware that the this reference is always there, working behind the scenes, even if you do not code it. Sometimes, you may want to include the this reference within a method for clarity, so the reader has no doubt when you are referring to a class instance variable.

On occasion, you might need to explicitly code the this reference. For example, consider the abbreviated Book class in Figure 9-20. The programmer has chosen the same identifier for a field and a parameter to a method that uses the field. To distinguish between the two, the field must be referenced as this.price. All references to price (without using this) in the SetPriceAndTax() method in Figure 9-20 are references to the local parameter. If the method included the statement price = price, the parameter's value would be assigned to itself and the class's field would never be set.

Watch the video The this Reference.

```
class Book
{
    private double price;
    private double tax;
    public void SetPriceAndTax(double price)
    {
        const double TAX = 0.07;
        this.price = price;
        tax = price * TAX;
    }
}
```

Figure 9-20 Book class that must explicitly use the this reference

## Understanding the this Reference

- 1. An implicit, or invisible, this reference is passed to every instance method and property accessor in a class; instance methods and properties are nonstatic.
- 2. You can explicitly refer to the this reference within an instance method or property.
- 3. Although the this reference exists in every instance method, you can never refer to it within a method.

The false statement is #3. Sometimes, you may want to include the this reference within a method for clarity, so the reader has no doubt when you are referring to a class instance variable.

## Understanding Constructors

When you create a class such as Employee and instantiate an object with a statement such as Employee aWorker = new Employee();, you are actually calling a method named Employee() that is provided by C#. A constructor is a method that instantiates (creates an instance of) an object. If you do not write a constructor for a class, then each class you create is automatically supplied with a public constructor with no parameters. A constructor without parameters is a class's default constructor. The automatically created constructor named Employee() establishes one Employee with the identifier aWorker, and provides the following initial values to the Employee's data fields:
