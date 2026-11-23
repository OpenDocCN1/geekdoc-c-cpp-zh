
> NOTE The syntax for anonymous methods was introduced with C# 2. With new programs you really don’t need this syntax anymore because lambda expressions (explained in the next section) offer the same—and more—functionality. However, you’ll find the syntax for anonymous methods in many places in existing source code, which is why it’s good to know it. Lambda expressions have been available since C# 3.

## LAMBDA EXPRESSIONS

One way where lambda expressions are used is to assign a lambda expression to a delegate type: implement code inline. Lambda expressions can be used whenever you have a delegate parameter type. The previous example using anonymous methods is modified here to use a lambda expression.

```csharp
class Program
{
    static void Main()
    {
        string mid = ", middle part,";
        Func<string, string> lambda = param =>
        {
            param += mid;
            param += " and this was added to the string.";
            return param;
        };
        Console.WriteLine(lambda("Start of string"));
    }
}
```

The left side of the lambda operator, =>, lists the parameters needed. The right side following the lambda operator defines the implementation of the method assigned to the variable lambda.

### Parameters

With lambda expressions there are several ways to define parameters. If there’s only one parameter, just the name of the parameter is enough. The following lambda expression uses the parameter named s. Because the delegate type defines a return parameter, s is of type string. The implementation invokes the String.Format method to return a string that is finally written to the console when the delegate is invoked: change uppercase TEST (code file LambdaExpressions/Program.cs):

```csharp
Func<string, string> oneParam = s => $"{s.ToUpper()}";
Console.WriteLine(oneParam("test"));
```

If a delegate uses more than one parameter, you can combine the parameter names inside brackets. Here, the parameters x and y are of type double as defined by the Func<double, double, double> delegate:

```csharp
Func<double, double, double> twoParams = (x, y) => x * y;
Console.WriteLine(twoParams(3, 2));
```

For convenience, you can add the parameter types to the variable names inside the brackets. If the compiler can’t match an overloaded version, using parameter types can help resolve the matching delegate:

```csharp
Func<double, double, double> twoParamsWithTypes =
    (double x, double y) => x * y;
Console.WriteLine(twoParamsWithTypes(4, 2));
```

## Multiple Code Lines

If the lambda expression consists of a single statement, a method block with curly brackets and a return statement are not needed. There's an implicit return added by the compiler:

```csharp
Func<double, double> square = x => x * x;
```

It's completely legal to add curly brackets, a return statement, and semicolons. Usually it's just easier to read without them:

```csharp
Func<double, double> square = x =>
{
    return x * x;
};
```

However, if you need multiple statements in the implementation of the lambda expression, curly brackets and the return statement are required:

```csharp
Func<string, string> lambda = param =>
{
    param += mid;
    param += " and this was added to the string.";
    return param;
};
```

## Closures

With lambda expressions you can access variables outside the block of the lambda expression. This is known by the term closure. Closures are a great feature, but they can also be very dangerous if not used correctly.

In the following example, a lambda expression of type Func<int, int> requires one int parameter and returns an int. The parameter for the lambda expression is defined with the variable x. The implementation also accesses the variable someVal, which is outside the lambda expression. As long as you do not assume that the lambda expression creates a new method that is used later when x is invoked, this might not look confusing at all. Looking at this code block, the returned value calling f should be the value from x plus 5, but this might not be the case (code file LambdaExpressions/Program.cs):

```csharp
int someVal = 5;
Func<int, int> f = x => x + someVal;
```

Assuming the variable someVal is later changed, and then the lambda expression is invoked, the new value of someVal is used. The result here of invoking f(3) is 10:

```csharp
someVal = 7;
Console.WriteLine(f(3));
```

Similarly, when you're changing the value of a closure variable within the lambda expression, you can access the changed value outside of the lambda expression.

Now, you might wonder how it is possible at all to access variables outside of the lambda expression from within the lambda expression. To understand this, consider what the compiler does when you define a lambda expression. With the lambda expression x => x + someVal, the compiler creates an anonymous class that has a constructor to pass the outer variable. The constructor depends on how many variables you access from the outside. With this simple example, the constructor accepts an int. The anonymous class contains an anonymous method that has the implementation as defined by the lambda expression, with the parameters and return type:

```csharp
public class AnonymousClass
{
    private int someVal;

    public AnonymousClass(int someVal)
    {
        this.someVal = someVal;
    }
    public int AnonymousMethod(int x) => x + someVal;
}
```

Using the lambda expression and invoking the method creates an instance of the anonymous class and passes the value of the variable from the time when the call is made.

> NOTE In case you are using closures with multiple threads, you can get into concurrency conflicts. It's best to only use immutable types for closures. This way it's guaranteed the value can't change, and synchronization is not needed.

> NOTE You can use lambda expressions anywhere the type is a delegate. Another use of lambda expressions is when the type is Expression or Expression<T>, in which case the compiler creates an expression tree. This feature is discussed in Chapter 12, “Language Integrated Query.”

## EVENTS

Events are based on delegates and offer a publish/subscribe mechanism to delegates. You can find events everywhere across the framework. In Windows applications, the Button class offers the Click event. This type of event is a delegate. A handler method that is invoked when the Click event is fired needs to be defined, with the parameters as defined by the delegate type.

In the code example shown in this section, events are used to connect the CarDealer and Consumer classes. The CarDealer class offers an event when a new car arrives. The Consumer class subscribes to the event to be informed when a new car arrives.

### Event Publisher

You start with a CarDealer class that offers a subscription based on events. CarDealer defines the event named NewCarInfo of type EventHandler<CarInfoEventArgs> with the event keyword. Inside the method NewCar, the event NewCarInfo is fired by invoking the method RaiseNewCarInfo. The implementation of this method verifies whether the delegate is not null and raises the event (code file EventsSample/CarDealer.cs):

```csharp
using System;
namespace Wrox.ProCSharp.Delegates
{
    public class CarInfoEventArgs : EventArgs
    {
        public CarInfoEventArgs(string car) => Car = car;
        public string Car { get; }
    }

    public class CarDealer
    {
        public event EventHandler<CarInfoEventArgs> NewCarInfo;

        public void NewCar(string car)
        {
            Console.WriteLine($"CarDealer, new car {car}");
            NewCarInfo?.Invoke(this, new CarInfoEventArgs(car));
        }
    }
}
```

> NOTE The null propagation operator, ?. used in the previous example is new since C# 6. This operator is discussed in Chapter 6, “Operators and Casts.”

The class CarDealer offers the event NewCarInfo of type EventHandler<CarInfoEventArgs>. As a convention, events typically use methods with two parameters; the first parameter is an object and contains the sender of the event, and the second parameter is different for various event types. .NET 1.0 defined several hundred delegates for events for all different data types. That’s no longer necessary with the generic delegate EventHandler<T>. EventHandler<TEventArgs> defines a handler that returns void and accepts two parameters. With EventHandler<TEventArgs>, the first parameter needs to be of type object, and the second parameter is of type T. EventHandler<TEventArgs> also defines a constraint on T; it must derive from the base class EventArgs, which is the case with CarInfoEventArgs:

```csharp
public event EventHandler<CarInfoEventArgs> NewCarInfo;
```

The delegate EventHandler<TEventArgs> is defined as follows:

```csharp
public delegate void EventHandler<TEventArgs>(object sender, TEventArgs e)
where TEventArgs : EventArgs;
```

Defining the event in one line is a C# shorthand notation. The compiler creates a variable of the delegate type EventHandler<CarInfoEventArgs> and adds methods to subscribe and unsubscribe from the delegate. The long form of the shorthand notation is shown next. This is very similar to auto-properties and full properties. With events, the add and remove keywords are used to add and remove a handler to the delegate:

```csharp
private EventHandler<CarInfoEventArgs> _newCarInfo;
public event EventHandler<CarInfoEventArgs> NewCarInfo
{
    add => _newCarInfo += value;
    remove => _newCarInfo -= value;
}
```

> NOTE The long notation to define events is useful if more needs to be done than just adding and removing the event handler, such as adding synchronization for multiple thread access. The UWP and WPF controls make use of the long notation to add bubbling and tunneling functionality with the events.

The class CarDealer fires the event by calling the Invoke method of the delegate. This invokes all the handlers that are subscribed to the event. Remember, as previously shown with multicast delegates, the order of the methods invoked is not guaranteed. To have more control over calling the handler methods you can use the delegate class method GetInvocationList to access every item in the delegate list and invoke each on its own, as shown earlier.

```csharp
NewCarInfo?.Invoke(this, new CarInfoEventArgs(car));
```
