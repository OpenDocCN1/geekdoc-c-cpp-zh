```
this.nWheels = nWheels;
}
public Car(string description)
{
    this.description = description;
    this.nWheels = 4;
}
// etc.
```

Both constructors initialize the same fields. It would clearly be neater to place all the code in one location. C# has a special syntax known as a constructor initializer to enable this:

```
class Car
{
    private string description;
    private uint nWheels;
    public Car(string description, uint nWheels)
    {
        this.description = description;
        this.nWheels = nWheels;
    }
    public Car(string description): this(description, 4)
    {
    }
    // etc.
}
```

In this context, the this keyword simply causes the constructor with the nearest matching parameters to be called. Note that any constructor initializer is executed before the body of the constructor. Suppose that the following code is run:

```
Car myCar = new Car("Proton Persona");
```

In this example, the two-parameter constructor executes before any code in the body of the one-parameter constructor (though in this particular case, because there is no code in the body of the one-parameter constructor, it makes no difference).

A C# constructor initializer may contain either one call to another constructor in the same class (using the syntax just presented) or one call to a constructor in the immediate base class (using the same syntax, but using the keyword base instead of this). It is not possible to put more than one call in the initializer.

# readonly Fields

The concept of a constant as a variable that contains a value that cannot be changed is something that C# shares with most programming languages. However, constants don't necessarily meet all requirements. On occasion, you may have a variable whose value shouldn't be changed but the value is not known until runtime. C# provides another type of variable that is useful in this scenario: the readonly field.

The readonly keyword provides a bit more flexibility than const, allowing for situations in which you want a field to be constant but you also need to carry out some calculations to determine its initial value. The rule is that you can assign values to a readonly field inside a constructor, but not anywhere else. It's also possible for a readonly field to be an instance rather than a static field, having a different value for each instance of a class. This means that, unlike a const field, if you want a readonly field to be static, you have to declare it as such.

Suppose that you have an MDI program that edits documents, and for licensing reasons you want to restrict the number of documents that can be opened simultaneously. Assume also that you are selling different versions of the software, and it's possible for customers to upgrade their licenses to open more documents simultaneously. Clearly, this means you can't hard-code the maximum number in the source code. You would probably need a field to represent this maximum number. This field will have to be read in—perhaps