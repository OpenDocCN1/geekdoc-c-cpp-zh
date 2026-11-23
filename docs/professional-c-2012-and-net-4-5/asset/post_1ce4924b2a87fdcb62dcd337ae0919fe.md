
In the following example here, a lambda expression of type `Func<int, int>` requires one `int` parameter and returns an `int`. The parameter for the lambda expression is defined with the variable `x`. The implementation also accesses the variable `someVal`, which is outside the lambda expression. As long as you do not assume that the lambda expression creates a new method that is used later when `f` is invoked, this might not look confusing at all. Looking at this code block, the returned value calling `f` should be the value from `x` plus `5`, but this might not be the case:

```csharp
int someVal = 5;
Func<int, int> f = x => x + someVal;
```

Assuming the variable `someVal` is later changed, and then the lambda expression invoked, the new value of `someVal` is used. The result here invoking `f(3)` is 10:

```csharp
someVal = 7;
Console.WriteLine(f(3));
```

In particular, when the lambda expression is invoked by a separate thread, you might not know when the invocation happened and thus what value the outside variable currently has.

Now you might wonder how it is possible that at all to access variables outside of the lambda expression from within the lambda expression. To understand this, consider what the compiler does when you define a lambda expression. With the lambda expression `x => x + someVal`, the compiler creates an anonymous class that has a constructor to pass the outer variable. The constructor depends on how many variables you access from the outside. With this simple example, the constructor accepts an `int`. The anonymous class contains an anonymous method that has the implementation as defined by the lambda expression, with the parameters and return type:

```csharp
public class AnonymousClass
{
    private int someVal;

    public AnonymousClass(int someVal)
    {
        this.someVal = someVal;
    }

    public int AnonymousMethod(int x)
    {
        return x + someVal;
    }
}
```

Using the lambda expression and invoking the method creates an instance of the anonymous class and passes the value of the variable from the time when the call is made.

## Closures with Foreach Statements

foreach statements have an important change with C# 5 in regard to closures. In the following example, first a list named values is filled with the values 10, 20, and 30. The `Funcs` variable references a generic list in which each object references a delegate of type `Func<int>`. The elements of the `funcs` list are added within the first `foreach` statement. The function added to the list is defined with a lambda expression. This lambda expression makes use of the variable `val` that is declared outside of the lambda as a loop variable with the `foreach` statement. The second `foreach` statement iterates through the list of `funcs` to invoke every method that is referenced:

```csharp
var values = new List<int>() { 10, 20, 30 };
var funcs = new List<Func<int>>();

foreach (var val in values)
{
    funcs.Add(() => val);
}
foreach (var f in funcs)
{
    Console.WriteLine(f());
}
```

The outcome of this code snippet changed with C# 5. Using C# 4 or earlier versions of the compiler, 30 is written to the console three times. Using a closure with the first foreach loop, the functions that are created don't take the value of the val variable during the time of the iteration, but instead when the functions are invoked. As you've already seen in Chapter 6, “Arrays and Tuples,” the compiler creates a while loop out from the foreach statement. With C# 4 the compiler defines the loop variable outside the while loop and reuses it with every iteration. Thus, at the end of the loop the variable has the value from the last iteration. To get 10, 20, 30 with the result of the code using C# 4, it's necessary to change the code to use a local variable that is passed to the lambda expression. Here, a different value is retained with every iteration.

```csharp
var values = new List<int>() { 10, 20, 30 };
var funcs = new List<Func<int>>();

foreach (var val in values)
{
    var v = val;
    funcs.Add(() => v);
}

foreach (var f in funcs)
{
    Console.WriteLine(f());
}
```

Using C# 5 the code change to have a local variable is no longer necessary. C# now creates the loop variable differently locally within the block of the while loop and thus the value is retained automatically. You just need to be aware of these different behaviors of C# 4 and 5.

> NOTE Lambda expressions can be used anywhere the type is a delegate. Another use of lambda expressions is when the type is Expression or Expression<T>, in which case the compiler creates an expression tree. This feature is discussed in Chapter 11, “Language Integrated Query.”

## EVENTS

Events are based on delegates and offer a publish/subscribe mechanism to delegates. You can find events everywhere across the framework. In Windows applications, the Button class offers the Click event. This type of event is a delegate. A handler method that is invoked when the Click event is fired needs to be defined, with the parameters as defined by the delegate type.

In the code example shown in this section, events are used to connect CarDealer and Consumer classes. The CarDealer offers an event when a new car arrives. The Consumer class subscribes to the event to be informed when a new car arrives.

### Event Publisher

We start with a CarDealer class that offers a subscription based on events. CarDealer defines the event named NewCarInfo of type EventHandler<CarInfoEventArgs> with the event keyword. Inside the method NewCar, the event NewCarInfo is fired by invoking the method RaiseNewCarInfo.

The implementation of this method verifies if the delegate is not null, and raises the event (code file EventSample/CarDealer.cs):

```csharp
using System;

namespace Wrox.ProCSharp.Delegates
{
    public class CarInfoEventArgs : EventArgs
    {
        public CarInfoEventArgs(string car)
        {
            this.Car = car;
        }

        public string Car { get; private set; }
    }

    public class CarDealer
    {
        public event EventHandler<CarInfoEventArgs> NewCarInfo;

        public void NewCar(string car)
        {
            Console.WriteLine("CarDealer, new car {0}", car);
            RaiseNewCarInfo(car);
        }

        protected virtual void RaiseNewCarInfo(string car)
        {
            EventHandler<CarInfoEventArgs> newCarInfo = NewCarInfo;
            if (newCarInfo != null)
            {
                newCarInfo(this, new CarInfoEventArgs(car));
            }
        }
    }
}
```

The class CarDealer offers the event NewCarInfo of type EventHandler<CarInfoEventArgs>. As a convention, events typically use methods with two parameters; the first parameter is an object and contains the sender of the event, and the second parameter provides information about the event. The second parameter is different for various event types. .NET 1.0 defined several hundred delegates for events for all different data types. That’s no longer necessary with the generic delegate EventHandler<T>. EventHandler<TEventArgs> defines a handler that returns void and accepts two parameters. With EventHandler<TEventArgs>, the first parameter needs to be of type object, and the second parameter is of type T. EventHandler<TEventArgs> also defines a constraint on T; it must derive from the base class EventArgs, which is the case with CarInfoEventArgs:

```csharp
public event EventHandler<CarInfoEventArgs> NewCarInfo;
```

The delegate EventHandler<TEventArgs> is defined as follows:

```csharp
public delegate void EventHandler<TEventArgs>(object sender, TEventArgs e)
```

Defining an event in one line is a C# shorthand notation. The compiler creates a variable of the delegate type EventHandler<CarInfoEventArgs> and adds methods to subscribe and unsubscribe from the delegate. The long form of the shorthand notation is shown next. This is very similar to auto-properties and full properties. With events, the add and remove keywords are used to add and remove a handler to the delegate:

```csharp
private EventHandler<CarInfoEventArgs> newCarInfo;
public event EventHandler<CarInfoEventArgs> NewCarInfo
{
    add
    {
        newCarInfo += value;
    }
    remove
    {
        newCarInfo -= value;
    }
}
```

> NOTE The long notation to define events is useful if more needs to be done than just adding and removing the event handler, such as adding synchronization for multiple thread access. The WPF controls make use of the long notation to add bubbling and tunneling functionality with the events. You can read more about event bubbling and tunneling events in Chapter 29, “Core XAML.”

The class CarDealer fires the event in the method RaiseNewCarInfo. Using the delegate NewCarInfo with brackets invokes all the handlers that are subscribed to the event. Remember, as shown with multicast delegates, the order of the methods invoked is not guaranteed. To have more control over calling the handler methods you can use the delegate class method GetInvocationList to access every item in the delegate list and invoke each on its own, as shown earlier.

Before firing the event, it is necessary to check whether the delegate NewCarInfo is not null. If no one subscribed, the delegate is null:

```csharp
protected virtual void RaiseNewCarInfo(string car)
{
    var newCarInfo = NewCarInfo;
    if (newCarInfo != null)
    {
        newCarInfo(this, new CarInfoEventArgs(car));
    }
}
```

### Event Listener

The class Consumer is used as the event listener. This class subscribes to the event of the CarDealer and defines the method NewCarIsHere that in turn fulfills the requirements of the EventHandler<CarInfoEventArgs> delegate with parameters of type object and CarInfoEventArgs (code file EventsSample/Consumer.cs):

```csharp
using System;
namespace Wrox.ProCSharp.Delegates
{
    public class Consumer
    {
```
