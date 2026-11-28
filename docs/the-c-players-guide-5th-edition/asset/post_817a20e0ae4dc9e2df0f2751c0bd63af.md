
## IMPLEMENTING INTERFACES

Once an interface has been created, the next step is to build a class that fulfills the job described by the interface. This is called *implementing the interface*. It looks like inheritance, so some programmers also call it *extending the interface* or *deriving from* the interface. These names are all common, and many C# programmers don't strongly differentiate interfaces from base classes and use the terms interchangeably. I will refer to it as implementing an interface and extending a base class in this book.

The simplest implementation of the `ILevelBuilder` interface is probably defining levels in code:

```csharp
public class FixedLevelBuilder : ILevelBuilder
{
    public Level BuildLevel(int levelNumber)
    {
        Level level = new Level(10, 10, TerrainType.Forests);
        level.SetTerrainAt(2, 4, TerrainType.Mountains);
        level.SetTerrainAt(2, 5, TerrainType.Mountains);
        level.SetTerrainAt(6, 1, TerrainType.Desert);
        return level;
    }
}
```

The body of `BuildLevel` takes quite a few liberties that we never fleshed out. It uses a constructor and a `SetTerrainAt` method that we did not define earlier in the `Level` class, though you could imagine including them. It also creates the same level every time, ignoring the `levelNumber` parameter. In a real-world situation, we'd probably need to do more. But the vital part of that code is how `FixedLevelBuilder` implements the `ILevelBuilder` interface.

Like extending a base class through inheritance, you place a colon after the class name, followed by the interface name you are implementing.

You must define each member included in the interface, as we did with the `BuildLevel` method. These will be `public` but do not put the `override` keyword on them. This isn't an override. It is simply filling in the definition of how this class performs the job it has claimed to do by implementing the interface.

A class that implements an interface can have other members unrelated to the interfaces it implements. By indicating that a class implements an interface, you are saying that it will have *at least* the capabilities defined by the interface, not that it is limited to the interface. One notable example is that an interface can declare a property with a `get` accessor, while a class that implements it can *also* include a `set` or `init` accessor.

You can probably imagine creating other classes that implement this interface by loading definitions from files (Level 39), generating them randomly (perhaps using the `Random` class described in Level 32), or retrieving the levels from a database or the Internet.

We can create variables that use an interface as their type and place in it anything that implements that interface:

```csharp
ILevelBuilder levelBuilder = LocateLevelBuilder();
int currentLevel = 1;
while (true)
{
    Level level = levelBuilder.BuildLevel(currentLevel);
    RunLevel(level);
    currentLevel++;
}
```

The rest of the game doesn't care which implementation of ILevelBuilder is being used. However, with the code we have written so far, we know it will be FixedLevelBuilder since that is the only one that exists. However, by doing nothing more than adding a new class that implements ILevelBuilder and changing the implementation of LocateLevelBuilder to return that instead, we can completely change the source of levels in our game. The entire rest of the game doesn't care where they come from, as long as the object building them conforms to the ILevelBuilder interface. We have reserved a great degree of flexibility for the future by merely defining and using an interface.

## INTERFACES AND BASE CLASSES

Interfaces and base classes can play nicely together. A class can simultaneously extend a base class and implement an interface. Do this by listing the base class followed by the interface after the colon, separated by commas:

```csharp
public class MySqlDatabaseLevelBuilder : BasicDatabaseLevelBuilder, ILevelBuilder
{ ... }
```

A class can implement several interfaces in the same way by listing each one, separated by commas:

```csharp
public class SomeClass : ISomeInterface1, ISomeInterface2 { ... }
```

While you can only have one base class, a class can implement as many interfaces as you want. (Though implementing many interfaces may signify that an object or class is trying to do too much.)

Finally, an interface itself can list other interfaces (but not classes) that it augments or extends:

```csharp
public interface IBroaderInterface : INarrowerInterface { ... }
```

When a class implements IBroaderInterface, they will also be on the hook to implement INarrowerInterface.

## EXPLICIT INTERFACE IMPLEMENTATIONS

Occasionally, a class implements two different interfaces containing members with the same name but different meanings. For example:

![](img/9ce8c0e963fe8294e46e67b61b01d03b_233_0.png)

```csharp
public interface IBomb { void BlowUp(); }
public interface IBalloon { void BlowUp(); }

public class ExplodingBalloon : IBomb, IBalloon
{
    public void BlowUp() { ... }
}
```

This single method is enough to implement both **IBomb** and **IBalloon**. If this one method definition is a good fit for both interfaces, you are done.

On the other hand, in this situation, “blow up” means different things for bombs than it does for balloons. When we define **ExplodingBalloon**'s **BlowUp** method, which one are we referring to?

If you have control over these interfaces, consider renaming one or the other. We could rename **IBomb.BlowUp** to **Detonate** or **IBalloon.BlowUp** to **Inflate**. Problem solved.

But if you don’t want to or can’t, the other choice is to make a definition for each using an *explicit interface implementation*:

```csharp
public class ExplodingBalloon : IBomb, IBalloon
{
    void IBomb.BlowUp() { Console.WriteLine("Kaboom!"); }
    void IBalloon.BlowUp() { Console.WriteLine("Whoosh"); }
}
```

By prefixing the method name with the interface name, you can define two versions of **BlowUp**, one for each interface. Note that the **public** has been removed. This is required with explicit interface implementations.

The big surprise is that explicit implementations are detached from their containing class:

```csharp
ExplodingBalloon explodingBalloon = new ExplodingBalloon();
// explodingBalloon.BlowUp(); // COMPILER ERROR!

IBomb bomb = explodingBalloon;
bomb.BlowUp();

IBalloon balloon = explodingBalloon;
balloon.BlowUp();
```

In this situation, you cannot call **BlowUp** directly on **ExplodingBalloon**! Instead, you must store it in a variable that is either **IBomb** or **IBalloon** (or cast it to one or the other). Then it becomes available because it is no longer ambiguous.

If one of the two is more natural for the class, you can choose to do an explicit implementation for only one, leaving the other as the default. If you do this, then the non-explicit implementation is accessible on the object without casting it to the interface type.

## DEFAULT INTERFACE METHODS

Interfaces allow you to create a default implementation for methods with some restrictions. (If you do not like these restrictions, an abstract base class may be a better fit.) Default implementations are primarily for growing or expanding an existing interface to do more. Imagine having an interface with ten classes that implement the interface. If you want to add a new method or property to this interface, you have to revisit each of the ten implementations to adapt them to the new changes.

If you can get an interface definition right the first time around, it saves you from this rework. It is worth taking time to try to get interfaces right, but we can never guarantee that. Sometimes, things just need to change.

Of course, you can just go for it and add the new member to each of the many implementations. This is often a good, clean solution, even though it takes time.

In other situations, providing a default implementation for a method can be a decent alternative. Imagine you have an interface that a thousand programmers around the world use. If you change the interface, they’ll all need to update their code. A default implementation may save a lot of pain for many people.

Let’s suppose we started with this interface definition:

```csharp
public interface ILevelBuilder
{
    Level BuildLevel(int levelNumber);
    int Count { get; }
}
```

If we wanted to build all the levels at once, we might consider adding a **Level[] BuildAllLevels()** method to this interface. Adding this would not be complicated:

```csharp
public interface ILevelBuilder
{
    Level BuildLevel(int levelNumber);
    int Count { get; }
    Level[] BuildAllLevels();
}
```

But the logic for this is pretty standard, and if we can just make a default implementation for **BuildAllLevels**, nobody is required to make their own. We can grow the interface almost for free:

```csharp
public interface ILevelBuilder
{
    Level BuildLevel(int levelNumber);
    int Count { get; }
    Level[] BuildAllLevels()
    {
        Level[] levels = new Level[Count];
        for (int index = 1; index <= Count; index++)
            levels[index - 1] = BuildLevel(index);
        return levels;
    }
}
```

With this default implementation, nobody else will have to write a **BuildAllLevels** method unless they need something special. But if they do, it is a simple matter of adding a definition for the method in the class.

A default implementation can use the other members of the interface. We see that above since **BuildAllLevels** calls both **Count** and **BuildLevel**.

### Supporting Default Interface Methods

Default interface method implementations are a relatively new thing to C#. When they decided to add this feature, they provided many of the tools needed to do it well. For example, if a single method becomes too big, you can split some of the code into private methods. You

Of course, you can just go for it and add the new member to each of the many implementations. This is often a good, clean solution, even though it takes time.
