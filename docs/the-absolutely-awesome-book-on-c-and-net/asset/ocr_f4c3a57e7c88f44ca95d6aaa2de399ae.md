```
private static List<int> numbers;

static FibonacciNumberCalculator()
{
    numbers = new List<int> { 0, 1 };
}
```

In instance constructors, it's a best practice to do as little as possible and to avoid throwing exceptions. All of this is even more important for static constructors. They are only called once and if they fail, the type will remain uninitialized for the entire lifetime of the application domain which usually corresponds to the lifetime of the process.

Let's create a class with a static constructor, which can be configured to throw an exception:

```
public static class Config
{
    public static bool ThrowException { get; set; } = true;
}
```

```
public class FailingClass
{
    static FailingClass()
    {
        if (Config.ThrowException)
        {
            throw new InvalidOperationException();
        }
    }
}
```

It shouldn't come as a surprise that any attempt to create an instance of this class will result in an exception:

```
var instance = new FailingClass();
```

However, it won't be InvalidOperationException. The runtime will automatically wrap it into a TypeInitializationException. That's an important detail if you want to catch the