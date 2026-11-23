
```
public event EventHandler<CarInfoEventArgs> NewCarInfo;
```

The delegate `EventHandler<TEventArgs>` is defined as follows:

```
public delegate void EventHandler<TEventArgs>(object sender, TEventArgs e)
where TEventArgs : EventArgs
```

Defining the event in one line is a C# shorthand notation. The compiler creates a variable of the delegate type `EventHandler<CarInfoEventArgs>` and adds methods to subscribe and unsubscribe from the delegate. The long form of the shorthand notation is shown next. This is very similar to auto-properties and full properties. With events, the `add` and `remove` keywords are used to add and remove a handler to the delegate:

```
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

![](img/70ec1e507fa16a933b9a183760a019c9_262_0.png)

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

## Event Listener

The class Consumer is used as the event listener. This class subscribes to the event of the CarDealer and defines the method NewCarIsHere that in turn fulfills the requirements of the EventHandler<CarInfoEventArgs> delegate with parameters of type object and CarInfoEventArgs:

```
using System;

namespace Wrox.ProCSharp.Delegates
{
    public class Consumer
    {
        private string name;

        public Consumer(string name)
        {
            this.name = name;
        }

        public void NewCarIsHere(object sender, CarInfoEventArgs e)
        {
            Console.WriteLine("{0}: car {1} is new", name, e.Car);
        }
    }
}
```

Now the event publisher and subscriber need to connect. This is done by using the NewCarInfo event of the CarDealer to create a subscription with +=. The consumer michael subscribes to the event, then the consumer nick, and next michael unsubscribes with -=:

```
namespace Wrox.ProCSharp.Delegates
{
    class Program
    {
        static void Main()
        {
            var dealer = new CarDealer();
            var michael = new Consumer("Michael");
            dealer.NewCarInfo += michael.NewCarIsHere;
            dealer.NewCar("Mercedes");

            var nick = new Consumer("Nick");
            dealer.NewCarInfo += nick.NewCarIsHere;
            dealer.NewCar("Ferrari");

            dealer.NewCarInfo -= michael.NewCarIsHere;
            dealer.NewCar("Toyota");
        }
    }
}
```

Running the application, a Mercedes arrived and Michael was informed for the subscription as well. Because after that Nick registers unsubscribes and only Nick is informed about the new Ferrari. Then Michael unsubscribes and only Nick is informed about the Toyota:

```
CarDealer, new Mercedes
Michael: car Mercedes is new
CarDealer, new Ferrari
Michael: car Ferrari is new
Nick: car Ferrari is new
CarDealer, new Toyota
Nick: car Toyota is new
```

## Weak Events

With events, the publisher and listener are directly connected. This can be a problem with garbage collection. For example, if a listener is not directly referenced any more, there’s still a reference from the publisher. The garbage collector cannot clean up memory from the listener, as the publisher still holds a reference and fires events to the listener.

This strong connection can be resolved by using the weak event pattern and using the WeakEventManager as an intermediate between the publisher and listeners.

The sample from before with the CarDealer as publisher and Consumer as listener is modified in the following section to use the weak event pattern.

## Weak Event Manager

To use weak events you need to create a class that derives from WeakEventManager. WeakEventManager is defined in the namespace System.Windows in the assembly WindowsBase.

The class WeakCarInfoEventManager is the weak event manager class that manages the connection between the publisher and listener for the NewCarInfo event. This class implements a singleton pattern so that only one instance is created. The static property CurrentManager creates an object of type WeakCarInfoEventManager if it doesn’t exist, and returns a reference to it. WeakCarInfoEventManager.CurrentManager is used to access the singleton object from the WeakCarInfoEventManager.

With the weak event pattern, the weak event manager class needs static methods AddListener() and RemoveListener(). The listener is connected and disconnected to the events of the publisher with these methods instead of using the events from the publisher directly. The listener also needs to implement the interface IWeakEventListener that is shown shortly. With the AddListener() and RemoveListener() methods, methods from the base class WeakEventManager are invoked to add and remove listeners.

With the WeakCarInfoEventManager class you also need to override the StartListening() and StopListening() methods from the base class. StartListening() is called when the first listener is added, StopListening() when the last listener is removed. StartListening() and StopListening() publishes and unsubscribes a method from the weak event manager to listen and unlisten to the publisher. In case the weak event manager class needs to connect to different publisher types, you can check the type information from the source object before doing the cast. The event is then forwarded to the listeners by calling the DeliverEvent() method from the base class, which in turn invokes the method ReceiveWeakEvent() from the IWeakEventListener interface in the listeners:

```
using System.Windows;

namespace Wrox.ProCSharp.Delegates
{
    public class WeakCarInfoEventManager: WeakEventManager
    {
        public static void AddListener(object source, IWeakEventListener listener)
        {
            CurrentManager.ProtectedAddListener(source, listener);
        }

        public static void RemoveListener(object source,
            IWeakEventListener listener)
        {
            CurrentManager.ProtectedRemoveListener(source, listener);
        }

        public static WeakCarInfoEventManager CurrentManager
        {
            get
            {
                WeakCarInfoEventManager manager =
                    GetCurrentManager(typeof(WeakCarInfoEventManager))
                        as WeakCarInfoEventManager;
                if (manager == null)
                {
                    manager = new WeakCarInfoEventManager();
                    SetCurrentManager(typeof(WeakCarInfoEventManager), manager);
                }
                return manager;
            }
        }
        protected override void StartListening(object source)
        {
            (source as CarDealer).NewCarInfo += CarDealer_NewCarInfo;
        }
        void CarDealer_NewCarInfo(object sender, CarInfoEventArgs e)
        {
            DeliverEvent(sender, e);
        }
        protected override void StopListening(object source)
        {
            (source as CarDealer).NewCarInfo -= CarDealer_NewCarInfo;
        }
    }
}
```

*code snippet WeakEventsSample/WeakCarInfoEventManager.cs*

> WPF makes use of the weak event pattern with the event manager classes CollectionChangedEventManager, CurrentChangedEventManager, CurrentChangingEventManager, PropertyChangedEventManager, DataChangedEventManager, and LostFocusEventManager.

With the publisher class CarDealer there's no need to change anything. It has the same implementation as before.

### Event Listener

The listener needs to be changed to implement the interface IWeakEventListener. This interface defines the method ReceiveWeakEvent() that is called from the weak event manager when the event arrives. In the method implementation the method that should be invoked from the event is invoked, which is NewCarIsHere().

```
using System;
using System.Windows;
namespace Wrox.ProCSharp.Delegates
{
    public class Consumer : IWeakEventListener
    {
        private string name;
        public Consumer(string name)
        {
            this.name = name;
        }
```
