```
public event EventHandler<CarInfoEventArgs> NewCarInfo;
```

The delegate EventHandler<TEventArgs> is defined as follows:

```
public delegate void EventHandler<TEventArgs>(object sender, TEventArgs e)
where TEventArgs : EventArgs
```

Defining the event in one line is a C# shorthand notation. The compiler creates a variable of the delegate type EventHandler<CarInfoEventArgs> and adds methods to subscribe and unsubscribe from the delegate. The long form of the shorthand notation is shown next. This is very similar to auto-properties and full properties. With events, the add and remove keywords are used to add and remove a handler to the delegate:

```
private delegate EventHandler<CarInfoEventArgs> newCarInfo;
public event EventHandler<CarInfoEventArgs> NewCarInfo
{
    add
    {
        newCarInfo += value;
    }
    remove
    {
        newCarInfo = value;
    }
}
```

![](bbox=[0.16, 0.41, 0.87, 0.52])

The class CarDealer fires the event in the method NewCar. Using NewCarInfo with brackets invokes all the handlers that are subscribed to the event. Remember, as was shown with multicast delegates, the order of the methods invoked is not guaranteed. To have more control over calling the handler methods you can use the Delegate class method GetInvocationList() to access every item in the delegate list and invoke each on its own, as shown earlier.

Before firing the event, it is necessary to check whether the delegate NewCarInfo is not null. If no one subscribed, the delegate is null:

```
public void NewCar(string car)
{
    Console.WriteLine("CarDealer, new car {0}", car);
    if (NewCarInfo != null)
    {
        NewCarInfo(this, new CarInfoEventArgs(car));
    }
}
```

# Event Listener

The class Consumer is used as the event listener. This class subscribes to the event of the CarDealer and defines the method NewCarIsHere that in turn fulfills the requirements of the EventHandler<CarInfoEventArgs> delegate with parameters of type object and CarInfoEventArgs:

```
using System;
```

```
namespace Wrox.ProCSharp.Delegates
```