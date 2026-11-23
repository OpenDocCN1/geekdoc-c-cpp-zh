When deriving a type from the abstract base class, it is necessary to implement all abstract members. Otherwise, the compiler complains:

```
public class Ellipse : Shape
{
    public override void Resize(int width, int height)
    {
        Size.Width = width;
        Size.Height = height;
    }
}
```

Of course, the implementation could also look like the following example. Throwing an exception of type NotImplementedException is also an implementation, just not the implementation that was meant to be and usually just a temporary implementation during development:

```
public override void Resize(int width, int height)
{
    throw new NotImplementedException();
}
```

> NOTE Exceptions are explained in detail in Chapter 14, “Errors and Exceptions.”

Using the abstract Shape class and the derived Ellipse class, you can declare a variable of a Shape. You cannot instantiate it, but you can instantiate an Ellipse and assign it to the Shape variable (code file VirtualMethods/Program.cs):

```
Shape s1 = new Ellipse();
DrawShape(s1);
```

# ## Sealed Classes and Methods

In case it shouldn’t be allowed to create a class that derives from your class, your class should be sealed. Adding the sealed modifier to a class doesn’t allow you to create a subclass of it. Sealing a method means it’s not possible to override this method.

```
sealed class FinalClass
{
    //...
}
class DerivedClass: FinalClass // wrong. Cannot derive from sealed class.
{
    //...
}
```

The most likely situation in which you’ll mark a class or method as sealed is if the class or method is internal to the operation of the library, class, or other classes that you are writing, to ensure that any attempt to override some of its functionality might lead to instability in the code. For example, maybe you haven’t tested inheritance and made the investment in design decisions for inheritance. If this is the case, it’s better to mark your class sealed.

There’s another reason to seal classes. With a sealed class, the compiler knows that derived classes are not possible, and thus the virtual table used for virtual methods can be reduced or eliminated, which can increase performance. The string class is sealed. As I have seen a single application not using strings, it’s best to have this type as performant as possible. Making the class sealed is a good hint for the compiler.