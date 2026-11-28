
This is what programmers call an *is-a relationship*, or an *is-a special-type-of relationship*. It is so common that object-oriented programming languages have a special way to facilitate this kind of thing. This is called **inheritance**. Inheritance allows us to create a **Polygon** class, and a **Square** class that is based on **Polygon**. This makes it *inherit* (or reuse) everything from the **Polygon** class that it is based on. Any changes we make to the **Polygon** class will also be automatically changed in the **Square** class.

Classes support inheritance, but structs and other types do not. It is a key difference between the two.

## Base Classes

A *base class* (or *superclass* or *parent class*) is any normal class that happens to be used by another for inheritance. In our discussion, the **Polygon** class would be a base class.

For instance, we could have a class that looks like this:

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace Inheritance
{
    // Nothing special about this class. It will be used as the base class.
    class Polygon
    {
        public int NumberOfSides { get; set; }

        public Polygon()
        {
            NumberOfSides = 0;
        }

        public Polygon(int numberOfSides)
        {
            NumberOfSides = numberOfSides;
        }
    }
}
```

## Derived Classes

A *derived class* (or *subclass*) is one that is based on, and expands upon another class. In our example, the **Square** class is a derived class that is based on the **Polygon** class. We would say that the **Square** class is *derived* from the **Polygon** class.

You can create a derived class just like any other class with one small addition to indicate which class is its base class. To indicate that the **Square** class is derived from the **Polygon** class, we use the colon (":") and name the base class:

```
class Square : Polygon // Inheritance!
{
    //...
}
```

Inside of the class, we simply indicate any new stuff that the **Square** class has that the **Polygon** class doesn't have. Our completed **Square** class might look like this:

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
namespace Inheritance
{
    class Square : Polygon
    {
        public float Size { get; set; }
        public Square(float size)
        {
            Size = size;
            NumberOfSides = 4;
        }
    }
}
```

So now a square will have a **Size** property, but in addition, it inherits instance variables, properties, and methods that were in the **Polygon** class. So the **Square** class also has a **NumberOfSides** property that it inherits from the **Polygon** class.

One other thing that we should mention here is that a class can inherit from a class that inherits from another class. You're allowed to have as many layers of inheritance as you want. (Though deep hierarchies have their own set of problems.)

## Using Derived Classes

Derived classes are just like any other class, and can be used as a type just like any other class. From a basic perspective, there's nothing special about how you use them:

```
Polygon polygon = new Polygon(3); // a triangle
Square square = new Square(4.5f); // a square, which is a polygon with 4 sides of length 4.5.
```

But here's the interesting thing. Because the computer knows that a **Square** is just a special type of **Polygon**, you can actually use the **Square** type anywhere that you could use a **Polygon** type. After all, a **Square** is a **Polygon**!

```
Polygon polygon = new Square(4.5f);
```

As the program is running, when we're using the **polygon** variable, we only have access to the stuff that a **Polygon** has. So we can check to see the **NumberOfSides** it has. But as the program is running, we can only treat it as a **Polygon**. There's a chance that it is a **Square** (or another derived class), but the computer won't assume it is. So we won't be able to automatically use stuff created in the **Square** class in this particular case. Because our variable uses the **Polygon** type, we can only work with the things the **Polygon** type defines.

While we can put a **Square** in a variable with the **Polygon** type, you can't go the other way around. You can't assign a **Polygon** object to a variable with the type **Square**, like this:

```
Square square = new Polygon(3); // Does not compile.
```

This is because while all squares are polygons, not all polygons are squares.

```
Polygon polygon = new Square(4.5f);

if (polygon is Square)
{
    Square square = (Square) polygon;
    // We can now do what we want with the square.
}
```

## The `as` Keyword

In addition to casting, there is another way we can convert one object type to another. This is done by using the **as** keyword, which looks like this:

```
Polygon polygon = new Square(4);
Square square = polygon as Square;
```

There are a couple of differences between using the **as** keyword and casting, and it turns out, using the **as** keyword in this type of a situation is usually a better choice.

To fully understand this, let's assume that in addition to the **Polygon** and **Square** classes we've been looking at, there is a **Triangle** class as well. Let's say we have a variable with the **Polygon** type, and assign it a new **Triangle** instance, but then we inadvertently try to turn it into a **Square**:

```
Polygon polygon = new Triangle();
Square square = (Square) polygon;
```

In this case, the program will crash, giving us an error that says it was an invalid cast. On the other hand, if we used the **as** keyword, instead of crashing, we would get **null**, which we can then respond to:

```
Polygon polygon = new Triangle();
Square square = polygon as Square;

if (square != null)
{
    // ...
}
```

## Using Inheritance in Arrays

In light of what we've just been discussing, it is worth mentioning that you can create an array of the base class and put any derived class inside of it. This is just like what we already saw with variables that weren't arrays, so it shouldn't be too surprising:

```
Polygon[] lotsOfPolygons = new Polygon[5];
lotsOfPolygons[2] = new Square(2.1f);
lotsOfPolygons[3] = new Triangle();
```

In any case where a base class can be used, you can always substitute a derived class.

## Constructors and Inheritance

I mentioned earlier that in a derived class, all properties, instance variables, and methods are inherited. Constructors, on the other hand, are not.

You can't use the constructors in the base class to create a derived class. For instance, our **Polygon** class has a constructor that takes an **int** that is used for the polygon's number of sides. You can't create a **Square** using that constructor. And for good reason. Remember, constructors are special methods that are designed to outline how to build new instances of a particular type. With inheritance, a constructor in the base class doesn't have any clue how to set up the new parts of the derived class. To create an instance of a class, you must use one of the constructors that are defined in that specific class.

When a derived class defines a constructor, it needs to call one of the constructors from the base class. By default, a constructor in the derived class will use the base class's parameterless constructor. (Remember, if you don't define any constructor yourself, a default parameterless constructor will be created for you.) If the base class doesn't have a parameterless constructor, or if you would like a constructor in the derived class to use a different one, you will need to indicate which constructor to use. This is done by using a colon and the base keyword along with the parameters for the constructor we want to use, like this:

```
public Square(float size) : base(size) // Uses the Polygon(int numberOfSides) constructor in the base class.
{
    Size = size;
}
```

## The 'protected' Access Modifier

In the past, we discussed the private and public access modifiers. To review, remember that public meant anyone could get access to the member (variable, method, property, etc.), while private means that you only have access to it from inside the class that it belongs to.

With inheritance we add another option: protected. If a member of the class uses the protected accessibility level, then anything inside of the class can use it, as well as any derived class. It's a little broader than private, but still more restrictive than public.

If the Polygon class made the NumberOfSides property protected instead of public, then you could access it from anywhere in the Polygon class, as well as the Square class, and any other derived class, but not from outside of those.

## The Base Class of Everything: object

Without specifying any class to inherit from, any class you make still is derived from a special base class that is the base class of everything. This is the object class. All classes are derived from this class by default, unless you state a different class. But even if you state a different class as the base class, that class will be derived from the object class. If you go up the inheritance hierarchy, everything always gets back to the object class eventually.

You can use this type in your code using the object keyword (which is an alias for System.Object). Remember what I said earlier about how you can store a derived class in a base type like the code below?

```
Polygon polygon = new Square(4.5f);
```

You can also put it in the object type:

```
object anyOldObject = new Square(4.5f);
```

Since the object type is the base class for all classes, any and every type of object can be stored in it.

## Sealed Classes

There may come a time where you want to prevent a class from being inherited. This might happen if you want to ensure that no one derives anything from a specific class.

You can use the sealed keyword to make it so nothing can inherit from a specific class by adding it to your class definition:

```
sealed class Square : Polygon
{
    // ...
}
```
