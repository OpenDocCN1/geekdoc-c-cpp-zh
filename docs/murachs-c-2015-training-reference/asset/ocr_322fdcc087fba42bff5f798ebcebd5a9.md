# Three versions of the GetDisplayText method

# A virtual GetDisplayText method in the Product base class

```
public virtual string GetDisplayText(string sep) =>
 code + sep + price.ToString("c") + sep + description;
```

# An overridden GetDisplayText method in the Book class

```
public override string GetDisplayText(string sep) =>
 base.GetDisplayText(sep) + sep + author;
```

# An overridden GetDisplayText method in the Software class

```
public override string GetDisplayText(string sep) =>
 base.GetDisplayText(sep) + sep + version;
```

# Code that uses the overridden methods

```
Book b = new Book("CS15", "Murach's C# 2015", "Anne Boehm", 56.50m);
Software s = new Software("NPTK", ".NET Programmer's Toolkit",
 "4.5", 179.99m);

Product p;
p = b;
MessageBox.Show(p.GetDisplayText("\n")); // Calls Book.GetDisplayText
p = s;
MessageBox.Show(p.GetDisplayText("\n")); // Calls Software.GetDisplayText
```

# Description

+   - Polymorphism is a feature of inheritance that lets you treat objects of different subclasses that are derived from the same base class as if they had the type of the base class. If, for example, Book is a subclass of Product, you can treat a Book object as if it were a Product object.
+   - If you access a virtual member of a base class object and the member is overridden in the subclasses of that class, polymorphism determines the member that’s executed based on the object’s type. For example, if you call the GetDisplayText method of a Product object, the GetDisplayText method of the Book class is executed if the object is a Book object.
+   - Polymorphism is most useful when you have two or more derived classes that use the same base class. It allows you to write generic code that targets the base class rather than having to write specific code for each object type.