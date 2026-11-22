A typical old-school alternative for having two similar versions of a class is to make a copy of the original type definition, change its code to support the new features, and give a new name to the resulting class. This might work, but it also might create problems in duplicating the code you also duplicate the bugs; and if you want to add a new feature, you'll need to add it two or more times, depending on the number of copies in the original code you've made over time. Moreover, this approach results in two completely different data types, so the compiler cannot help you take advantage of the similarities between the two types.

To solve these kinds of problems in expressing similarities between classes, Object Pascal allows you to define a new class directly from an existing one. This technique is known as inheritance (or subclassing, or type derivation) and is one of the fundamental elements of object-oriented programming languages. To inherit from an existing class, you only need to indicate that class at the beginning of the declaration of the subclass. For example, this is done automatically each time you create a new form:

```
type
  TForm1 = class(TForm)
end;
```

This simple definition indicates that the TForm1 class inherits all the methods, fields, properties, and events of the TForm class. You can apply any public method of the TForm class to an object of the TForm1 type. TForm, in turn, inherits some of its methods from another class, and so on, up to the TObject class (which is the base class of all classes).

By comparison C++, C# and Java would use something like:

```
class Form1 : TForm
{
  ...
}
```

As a simple example of inheritance, we can change the ViewDate application project of the last chapter slightly, deriving a new class from TDate and modifying one of its functions, GetText. You can find this code in the DATES.PAS file of the DerivedDates application project.

```
type
  TNewDate = class (TDate)
  public
    Function GetText: string;
  end;
```

In this example, TNewDate is derived from TDate. It is common to say that TDate is an ancestor class or base class or parent class of TNewDate and that TNewDate is a subclass, descendant class, or child class of TDate.