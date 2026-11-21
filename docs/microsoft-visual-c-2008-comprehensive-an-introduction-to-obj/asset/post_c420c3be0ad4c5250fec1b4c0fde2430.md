
## UNUSUAL USE: public FIELDS AND private METHODS

Most of the time, class data fields are private and class methods are public. This technique ensures that data will be used and changed only in the ways provided in your accessors. Notice programmers might make a data field public to avoid having to create a property containing get and set accessors. For example, Figure 7-11 shows a Desk class that contains two public fields. Because the fields are public, no get or set accessors are needed. The program that instantiates a Desk can set and retrieve the values in the fields without “bothering” with the accessors that would be needed if the fields were private. Although it is easy to work with, the Desk class in Figure 7-11 violates a basic principle of object-oriented programming. That is, data should be hidden when at all possible, and access to it should be controlled by well-designed accessors.

```csharp
using System;
class Desk
{
    public string wood;
    public int drawers;
}
public class TestDesk
{
    public static void Main()
    {
        Desk myDesk = new Desk();
        myDesk.wood = "mahogany"; // notice wood and drawers
        myDesk.drawers = 4; // are accessed directly
        Console.WriteLine("My {0} desk has {1} drawers",
            myDesk.wood, myDesk.drawers);
    }
}
```

Figure 7-11 Poorly designed Desk class with program that instantiates a Desk

Although private fields and public methods and accessors are the norm, occasionally you need to create public fields or private methods. Consider the Carpet class shown in Figure 7-12. Although it contains several private data fields, this class also contains one public data field (shaded). Following the three public property declarations, one private method is defined (also shaded).

```csharp
class Carpet
{
    public const string MOTTO = "Our carpets are quality-made";
    private int length;
    private int width;
    private int area;
    public int Length
    {
        get
        {
            return length;
        }
        set
        {
            length = value;
            CalcArea();
        }
    }
    public int Width
    {
        get
        {
            return width;
        }
        set
        {
            width = value;
            CalcArea();
        }
    }
    public int Area
    {
        get
        {
            return area;
        }
    }
    private void CalcArea()
    {
        area = Length * Width;
    }
}
```

Figure 7-12 The Carpet class

> NOTE In the Carpet class, the Area property does not contain a set accessor because no outside program is allowed to set the area. Instead, it is calculated whenever width or Length changes.

For example, you can create a public data field when you want all objects of a class to contain the same value. When you create Carpet objects from the class in Figure 7-12, each Carpet will have its own length, width, and area, but all Carpet objects will have the same MOTTO. The field MOTTO is preceded by the keyword const, meaning MOTTO is constant. That is, no program can change its value. When you define a named constant within a class, it is always static. That is, the field belongs to the entire class, not to any particular instance of the class. When you create a static field, only one copy is stored for the entire class, no matter how many objects you instantiate. On the other hand, multiple copies of nonstatic fields exist—one for each object instantiated. When you use a constant field, you use the class name rather than an object name. The class name is followed by a dot and the constant name, as in Carpet.MOTTO.

> Throughout this book, you have been learning how to describe the static Main() method of a class. You do not need to create an object of any class that contains a Main() method to be able to use Main().

> You learned to create named constants in Chapter 2, and learned that identifiers of named constants such as MOTTO conventionally are capitalized. Some built-in C# classes contain useful named constants, such as Math.PI, which contains the value of pi. You do not create a Math object to use PI; therefore, you know it is static.

Figure 7-13 shows a program that instantiates and uses a Carpet object, and Figure 7-14 shows the results when the program executes. Notice that, although the write statements require an object to use Width, Length, and Area, MOTTO is referenced using the class name only.

```csharp
using System;
public class TestCarpet
{
   public static void Main()
   {
      Carpet aRug = new Carpet();
      aRug.Width = 12;
      aRug.Length = 14;
      Console.Write("The {0} X {1} carpet ", aRug.Width, aRug.Length);
      Console.WriteLine("has an area of {0}", aRug.Area);
      Console.WriteLine("Our motto is: {0}", Carpet.MOTTO);
   }
}
```

Figure 7-13 The TestCarpet class

![](img/eb7f478c8faf5839c481ed4df6f56c8b_292_0.png)

Figure 7-14 Output of the TestCarpet program

The Carpet class contains one private method named CalcArea(). As you examine the code in the TestCarpet class in Figure 7-13, notice that Width and Length are set using an assignment operator, but Area is not. The TestCarpet class can make assignments to Width and Length because these properties are public. However, you would not want a client program to assign a value to Area because the assigned value might not agree with the Width and Length values. Therefore, the Area property is a read-only property—it does not contain a set accessor, and no assignments by clients are allowed. Instead, whenever the Width or Length properties are set, the private CalcArea() method is called from the accessor. The CalcArea() method is defined as private because there is no reason for a client class like TestCarpet to call CalcArea(). The Carpet class's own accessors should call CalcArea() only after a valid value has been assigned to the length or width field. You create a method to be private when it should be called only by other methods or accessors within the class and not by outside classes.

Programmers probably create private methods more frequently than they create public data fields. Some programmers feel that the best style is to use public methods that are nothing but a list of method calls with descriptive names. Then, the methods that actually do the work are all private.

## TWO TRUTHS AND A LIE: UNUSUAL USE: public FIELDS AND private METHODS

- 1. Good object-oriented techniques require that data should usually be hidden and access to it should be controlled by well-designed accessors.
- 2. Although private fields, methods, and accessors are the norm, occasionally you need to create public versions of them.
- 3. When you define a named constant within a class, it is always static; that is, the field belongs to the entire class, not to any particular instance of the class.

The lie statement is #2. Although private fields and public methods and accessors are the norm, you need to create public fields or private methods only occasionally.

## UNDERSTANDING THE this REFERENCE

After you create a class, you might eventually create thousands of objects from that class. When you create each object, you provide storage for each of the object's instance variables. For example, Figure 7-15 shows part of a Book class that contains only three fields, a property for the title field, and an advertising message method. When you declare several Book objects, as in the following statements, each Book object requires separate memory locations for its title, numPages, and price:

```csharp
Book myBook = new Book();
Book yourBook = new Book();
```

```csharp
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

> A fully developed Book class would contain properties for these data fields. This version excludes those properties to keep the example short.

Figure 7-15 Partially developed Book class

> When you compile the Book class, you receive warnings that the numPages and price fields are never used. The omission was purposeful for this demonstration program.

Storing a single Book object requires allocating storage space for three separate fields; the storage requirements for Book objects used by a library or retail bookstore would be far more considerable, but necessary—each Book must be able to “hold” its own data, including publisher, date published, author, ISBN, and so on. If each Book object also required its own copy of each property and method contained in the class, the storage requirements would multiply. It makes sense that each Book needs space to store its unique title and other data, but because every Book uses the same methods, storing multiple copies is wasteful and unnecessary.

> An object’s non-static fields are “instance variables” because there is storage space for each object instance.

Fortunately, each Book object does not need to store its own copy of each property and method. Whether you make the method call myBook.AdvertisingMessage() or yourBook.AdvertisingMessage(), you access the same AdvertisingMessage() method. However, there must be a difference between the two method calls, because each displays a different title in its message. The difference lies in an implicit, or invisible, reference that is passed to every instance method and property accessor. The implicitly passed reference is the this reference. When you call the method myBook.AdvertisingMessage(), you automatically pass the this reference to the method so the method knows which instance of Book to use.

> Only nonstatic methods receive a this reference. Nonstatic methods are instance methods—they can work differently and appropriately for each object—so it makes sense that they receive a this reference.
