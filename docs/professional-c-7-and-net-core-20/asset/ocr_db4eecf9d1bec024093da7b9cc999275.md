# Expression Bodies with Constructors

If the implementation of a constructor consists of a single expression, the constructor can be implemented with an expression-bodied implementation:

```
public class Singleton
{
    private static Singleton s_instance;
    private int _state;
    private Singleton(int state) => _state = state;

    public static Singleton Instance =>
        s_instance ?? (s_instance = new Singleton(42));
}
```

# Calling Constructors from Other Constructors

You might sometimes find yourself in the situation where you have several constructors in a class, perhaps to accommodate some optional parameters for which the constructors have some code in common. For example, consider the following:

```
class Car
{
    private string _description;
    private uint _nWheels;

    public Car(string description, uint nWheels)
    {
        _description = description;
        _nWheels = nWheels;
    }

    public Car(string description)
    {
        _description = description;
        _nWheels = 4;
    }

    // ...
}
```

Both constructors initialize the same fields. It would clearly be neater to place all the code in one location. C# has a special syntax known as a constructor initializer to enable this:

```
class Car
{
    private string _description;
    private uint _nWheels;

    public Car(string description, uint nWheels)
    {
        _description = description;
        _nWheels = nWheels;
    }

    public Car(string description) : this(description, 4)
    {
    }

    // ...
}
```

In this context, the this keyword simply causes the constructor with the nearest matching parameters to be called. Note that any constructor initializer is executed before the body of the constructor. Suppose that the following code is run:

```
var myCar = new Car("Proton Persona");
```