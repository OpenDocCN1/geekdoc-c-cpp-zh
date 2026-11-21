# The syntax for creating derived classes

# To declare a derived class

```
public ref class DerivedClassName : BaseClassName
```

# To create a constructor that calls a base class constructor

```
public: ClassName(parameterlist) : BaseClassName(parameterlist)
```

# To call a base class method or property

```
BaseClassName::MethodName(parameterlist)
BaseClassName::PropertyName
```

# To hide a non-virtual method

```
public: type MethodName(parameterlist) new
```

# To override a virtual method

```
public: virtual type MethodName(parameterlist) override
```

# The code for a Book class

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

# Another way to override a method

```
public: virtual String^ GetDisplayText(String^ sep) override
{
    return Product::GetDisplayText(sep) + " (" + this->Author + ")";
}
```

# Description

+   - A constructor of a derived class automatically calls the default constructor of the base
+     class before the derived class constructor executes. If you want to call a non-default base
+     class constructor, you can specify the constructor to call when you declare the constructor
+     of the derived class. Then, you can pass parameters to the base class constructor.
+   - You use the base class name to refer to a member of the base class.
+   - You use the virtual and override keywords as shown to override a virtual member of the
+     base class.
+   - You can use the new keyword to provide a new implementation for a non-virtual method
+     or property of the base class. This is called hiding. But in most cases, it’s better to use
+     virtual and overridden methods and properties so you can benefit from polymorphism.