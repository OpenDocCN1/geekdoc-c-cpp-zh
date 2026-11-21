class from which to inherit. The GrazingMammal class is an abstraction of common functionality rather than an entity in its own right.

To declare that creating instances of a class is not allowed, you can declare that the class is abstract by using the abstract keyword, such as in the following example:

```
abstract class GrazingMammal : Mammal, IGrazable
{
    ...
}
```

If you now try to instantiate a GrazingMammal object, the code will not compile:

```
GrazingMammal myGrazingMammal = new GrazingMammal(...); // illegal
```

# Abstract methods

An abstract class can contain abstract methods. An abstract method is similar in principle to a virtual method (covered in Chapter 12), except that it does not contain a method body. A derived class must override this method. An abstract method cannot be private. The following example defines the DigestGrass method in the GrazingMammal class as an abstract method; grazing mammals might use the same code for chewing grass, but they must provide their own implementation of the DigestGrass method. An abstract method is useful if it doesn’t make sense to provide a default implementation in the abstract class but you want to ensure that an inheriting class provides its own implementation of that method.

```
abstract class GrazingMammal : Mammal, IGrazable
{
    public abstract void DigestGrass();
    ...
}
```

> Note At first glance, an abstract class and an interface with default method implementations may appear to be similar, but they are fundamentally different beasts. An abstract class can contain fields, constructors, a destructor, private methods, and other members that you would typically find in any class. An interface is simply a specification of what a class should look like.

# Sealed classes

Using inheritance is not always easy and requires forethought. If you create an interface or an abstract class, you are knowingly writing something that will be inherited from in the future. The trouble is that predicting the future is a difficult business. With practice and experience, you can develop the skills to craft a flexible, easy-to-use hierarchy of interfaces, abstract classes, and classes, but it takes effort as well as a solid understanding of the problem that you’re modeling. To put it another way, unless you