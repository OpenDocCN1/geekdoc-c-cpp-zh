```
```
    }
```
```

We use static properties on the `Console` class. `Console.ForegroundColor` and `Console.Title` are examples. `Console.ForegroundColor` is a good example of the danger of global state. If one part of the code changes the color to red to display an error, everything afterward will also be written in red until somebody changes it back.

# ### Static Methods

Methods can also be static. A static method is not tied to a single instance, so it cannot refer to any non-static (instance) fields, properties, or methods.

Static methods are most often used for utility or helper methods that provide some sort of service related to the class they are placed in, but that isn't tied directly to a single instance.

For example, the following method determines how many scores in an array belong to a specific player:

```
```csharp
public static int CountForPlayer(string playerName, Score[] scores) 
{ 
    int count = 0; 
    foreach (Score score in scores) 
        if (score.Name == playerName) count++; 
    return count; 
}
```
```

This method would not make sense as an instance method because it is about many scores, not a single one. But it makes sense as a static method in the `Score` class because it is closely tied to the `Score` concept.

Another common use of static methods is a *factory method*, which creates new instances for the outside world as an alternative to calling a constructor. For example, this method could be a factory method in our `Rectangle` class:

```
```csharp
public static Rectangle CreateSquare(float size) => new Rectangle(size, size);
```
```

This method can be called like this:

```
```csharp
Rectangle rectangle = Rectangle.CreateSquare(2);
```
```

This code also illustrates how to invoke static members from outside the class. But it should look familiar; this is how we've been calling things like `Console.WriteLine` and `Convert.ToInt32`, which are also static methods.

# ### Static Constructors

If a class has static fields or properties, you may need to run some logic to initialize them. To address this, you could define a static constructor:

```
```csharp
public class Score 
{ 
    public static readonly int PointThreshold; 
    public static readonly int LevelThreshold; 

    static Score() 
    { 
        PointThreshold = 1000; 
        LevelThreshold = 4; 
```
```