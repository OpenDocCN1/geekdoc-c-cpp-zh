# Working with Multiple Interfaces

A class can have at most one base class, but it is allowed to implement an unlimited number of interfaces. A class must still implement all the methods it inherits from all its interfaces.

If an interface, structure, or class inherits from more than one interface, you write the interfaces in a comma-separated list. If a class also has a base class, the interfaces are listed after the base class. For example, suppose you define another interface named `IGrazable` that contains the `ChewGrass` method for all grazing animals. You can define the `Horse` class like this:

```
class Horse : Mammal, ILandBound, IGrazable
{
    ...
}
```

# Explicitly Implementing an Interface

The examples you have seen so far have shown classes that implicitly implement an interface. If you revise the `ILandBound` interface and the `Horse` class (shown next), although the `Horse` class implements from the `ILandBound` interface, there is nothing in the implementation of the `NumberOfLegs` method in the `Horse` class that says it is part of the `ILandBound` interface:

```
interface ILandBound
{
    int NumberOfLegs();
}

class Horse : ILandBound
{
    ...
    public int NumberOfLegs()
    {
        return 4;
    }
}
```

This might not be an issue in a simple situation, but suppose the `Horse` class implemented multiple interfaces. There is nothing to prevent multiple interfaces specifying a method with the same name, although they might have different semantics. For example, suppose you wanted to implement a transportation system based on horse-drawn coaches. A lengthy journey might be broken down into several stages, or "legs." If you wanted to keep track of how many legs each horse had pulled the coach for, you might define the following interface:

```
interface IJourney
{
    int NumberOfLegs();
}
```