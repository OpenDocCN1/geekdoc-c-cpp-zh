
## The syntax for creating derived classes

### To declare a derived class

```
public ref class DerivedClassName : BaseClassName
```

### To create a constructor that calls a base class constructor

```
public: ClassName(parameterlist) : BaseClassName(parameterlist)
```

### To call a base class method or property

```
BaseClassName::MethodName(parameterlist)
BaseClassName::PropertyName
```

### To hide a non-virtual method

```
public: type MethodName(parameterlist) new
```

### To override a virtual method

```
public: virtual type MethodName(parameterlist) override
```

### The code for a Book class

```
public ref class Book : Product
{
    public: String^ Author;     // A new public field

    public: Book(String^ code, String^ description, String^ author,
                 double price) : Product(code, description, price)
    {
        this->Author = author;   // Initializes the Author field after
                                 // the base class constructor is called.
    }

    public: virtual String^ GetDisplayText(String^ sep) override
    {
        return this->Code + sep + this->Description + sep +
               "(" + this->Author + ")" + sep + this->Price.ToString("C");
    }
}
```

### Another way to override a method

```
public: virtual String^ GetDisplayText(String^ sep) override
{
    return Product::GetDisplayText(sep) + " (" + this->Author + ")";
}
```

### Description

- A constructor of a derived class automatically calls the default constructor of the base class before the derived class constructor executes. If you want to call a non-default base class constructor, you can specify the constructor to call when you declare the constructor of the derived class. Then, you can pass parameters to the base class constructor.

- You use the base class name to refer to a member of the base class.

- You use the virtual and override keywords as shown to override a virtual member of the base class.

- You can use the new keyword to provide a new implementation for a non-virtual method or property of the base class. This is called hiding. But in most cases, it’s better to use virtual and overridden methods and properties so you can benefit from polymorphism.

## How polymorphism works

Polymorphism is one of the most important features of object-oriented programming and inheritance. As figure 14-7 shows, polymorphism lets you treat objects of different types as if they were the same type by referring to a base class that’s common to both objects. For example, consider the Book and Software classes that were presented in figure 14-4. Because both of these classes inherit the Product class, objects created from these classes can be treated as if they were Product objects.

One benefit of polymorphism is that you can write generic code that’s designed to work with a base class. Then, you can use that code with instances of any class that’s derived from the base class. For example, the Add method for the List<Product> class described in figure 14-4 accepts a Product object as a parameter. Since the ProductList class inherits the List<Product> class, this method is also available to the ProductList class. And since the Book and Software classes are derived from the Product class, this Add method will work with Book or Software objects.

The code examples in this figure illustrate a confusing but useful aspect of polymorphism. The first example shows a virtual method named GetDisplayText that’s defined in the Product base class. This method returns a string that includes the Code, Description, and Price properties. The next two examples show overridden versions of the GetDisplayText method for the Book and Software classes. The Book version of this method calls the GetDisplayText method of the base class and then adds the author’s name in parentheses to the end of the string that’s returned by that method. Similarly, the Software version calls the GetDisplayText method of the base class and then adds the software version information to the end of the string that’s returned.

The last code example in this figure shows how you can use polymorphism with these classes. This code begins by creating an instance of the Book class and assigning it to a variable named b. Then, it creates an instance of the Software class and assigns it to a variable named s.

Next, a variable named p of type Product is declared, and the Book object is assigned to it. Then, the GetDisplayText method of the Product class is called. When the .NET Framework sees that the GetDisplayText method of the Product class is a virtual method, however, it checks to see what type of object the p variable refers to. In this case, the p variable refers to a Book object, so it calls the overridden version of the GetDisplayText method that’s defined by the Book class.

The example then does the same thing with the Software object. First, this object is assigned to the p variable. Then, the GetDisplayText method defined by the Product class is called. This time, .NET determines that the product is a Software object, so it calls the overridden version of the GetDisplayText method that’s defined by the Software class.

Note that to use this type of polymorphism, you must code the virtual keyword on the base class member. Otherwise, you can’t override the member in the derived classes. Then, any call to the base class member executes that member regardless of the object type.

## Three versions of the GetDisplayText method

### A virtual GetDisplayText method in the Product base class

```
public: virtual String^ GetDisplayText(String^ sep)
{
    return code + sep + price.ToString("c") + sep + description;
}
```

### An overridden GetDisplayText method in the Book class

```
public: virtual String^ GetDisplayText(String^ sep) override
{
    return Product::GetDisplayText(sep) + " (" + author + ")";
}
```

### An overridden GetDisplayText method in the Software class

```
public: virtual String^ GetDisplayText(String^ sep) override
{
    return Product::GetDisplayText(sep) + ", Version " + version;
}
```

### Code that uses the overridden methods

```
Book^ b = gcnew Book("CS08", "Murach's C# 2008", "Joel Murach", 54.50);
Software^ s = gcnew Software("NPTK", ".NET Programmer's Toolkit",
    "2.1", 149.50);
Product^ p;
p = b;
MessageBox::Show(p->GetDisplayText("\n")); // Calls Book::GetDisplayText
p = s;
MessageBox::Show(p->GetDisplayText("\n")); // Calls Software::GetDisplayText
```

### Description

- Polymorphism is a feature of inheritance that lets you treat objects of different derived classes that are derived from the same base class as if they had the type of the base class. If, for example, the Book class is derived from the Product class, you can treat a Book object as if it were a Product object.

- If you access a virtual member of a base class object and the member is overridden in the derived classes of that class, polymorphism determines the member that's executed based on the object's type. For example, if you call the GetDisplayText method of a Product object, the GetDisplayText method of the Book class is executed if the object is a Book object.

- Polymorphism is most useful when you have two or more derived classes that use the same base class. It allows you to write generic code that targets the base class rather than having to write specific code for each object type.

## An inheritance version of the Product Maintenance application

Now that you’ve learned how to create base classes and derived classes, the following topics present a version of the Product Maintenance application that uses inheritance. This version of the application uses the classes that were described in figure 14-4. Since it works with a Products file that can hold two distinct types of products, books and software, it requires a ProductDB class that can save and retrieve data for both Book and Software objects.

### The operation of the Product Maintenance application

Figure 14-8 shows the operation of this version of the Product Maintenance application. As you can see, the Product Maintenance form looks just like the one you saw in chapter 12. From this form, you can click the Add Product button to display the New Product form, or you can select a product in the list and then click the Delete Product button to delete a product.

The main difference between this application and the application presented in chapter 12 is that the New Product form includes two radio buttons. These buttons let the user choose whether a book or a software product is added to the file. Note that the label that’s displayed for the third text box changes depending on which of these buttons is selected. If the Book button is selected, this label is set to Author. If the Software button is selected, it’s set to Version.
