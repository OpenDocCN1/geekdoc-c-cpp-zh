
```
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
```

Now the event publisher and subscriber need to connect. This is done by using the NewCarInfo event of the CarDealer to create a subscription with +=. The consumer Michael subscribes to the event, then the consumer Sebastian, and then Michael unsubscribes with -= (code file EventsSample/Program.cs):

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
            dealer.NewCar("Ferrari");
            var sebastian = new Consumer("Sebastian");
            dealer.NewCarInfo += sebastian.NewCarIsHere;
            dealer.NewCar("Mercedes");
            dealer.NewCarInfo -= michael.NewCarIsHere;
            dealer.NewCar("Red Bull Racing");
        }
    }
}
```

Running the application, a Ferrari arrived and Michael was informed. Because after that Sebastian registers for the subscription as well, both Michael and Sebastian are informed about the new Mercedes. Then Michael unsubscribes and only Sebastian is informed about the Red Bull:

```
CarDealer: new car Ferrari
Michael: car Ferrari is new
CarDealer: new car Mercedes
Michael: car Mercedes is new
Sebastian: car Mercedes is new
CarDealer: new car Red Bull
Sebastian: car Red Bull is new
```

## Weak Events

With events, the publisher and listener are directly connected. This can be a problem with garbage collection. For example, if a listener is not directly referenced any more, there’s still a reference from the publisher. The garbage collector cannot clean up memory from the listener, as the publisher still holds a reference and fires events to the listener.

This strong connection can be resolved by using the weak event pattern and using the WeakEventManager as an intermediary between the publisher and listeners.

The preceding example with the CarDealer as publisher and the Consumer as listener is modified in this section to use the weak event pattern.

> NOTE With subscribers that are created dynamically, in order not to be in danger of having resource leaks, you need to pay special attention to events. That is, you need to either ensure that you unsubscribe events before the subscribers go out of scope (are not needed any longer), or use weak events.

## Weak Event Manager

To use weak events you need to create a class that derives from WeakEventManager, which is defined in the namespace System.Windows in the assembly WindowsBase.

The class WeakCarInfoEventManager is the weak event manager class that manages the connection between the publisher and the listener for the NewCarInfo event. This class implements a singleton pattern so that only one instance is created. The static property CurrentManager creates an object of type WeakCarInfoEventManager if it doesn't exist, and returns a reference to it. WeakCarInfoEventManager.CurrentManager is used to access the singleton object from the WeakCarInfoEventManager.

With the weak event pattern, the weak event manager class needs the static methods AddListener and RemoveListener. The listener is connected and disconnected to the events of the publisher with these methods, instead of using the events from the publisher directly. The listener also needs to implement the interface IWeakEventListener, which is shown shortly. With the AddListener and RemoveListener methods, methods from the base class WeakEventManager are invoked to add and remove the listeners.

With the WeakCarInfoEventManager class you also need to override the StartListening and StopListening methods from the base class. StartListening is called when the first listener is added, StopListening when the last listener is removed. StartListening and StopListening subscribes and unsubscribes, respectively, a method from the weak event manager to listen for the event from the publisher. In case the weak event manager class needs to connect to different publisher types, you can check the type information from the source object before doing the cast. The event is then forwarded to the listeners by calling the DeliverEvent method from the base class, which in turn invokes the method ReceiveWeakEvent from the IWeakEventListener interface in the listeners (code file WeakEventsSample/WeakCarInfoEventManager.cs):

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

      public static void RemoveListener(object source, IWeakEventListener listener)
      {
         CurrentManager.ProtectedRemoveListener(source, listener);
      }

      public static WeakCarInfoEventManager CurrentManager
      {
          get
          {
              var manager = GetCurrentManager(typeof(WeakCarInfoEventManager))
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

NOTE WPF makes use of the weak event pattern with the event manager classes: CollectionChangedEventManager, CurrentChangedEventManager, CurrentChangingEventManager, PropertyChangedEventManager, DataChangedEventManager, and LostFocusEventManager.

With the publisher class CarDealer there's no need to change anything. It has the same implementation as before.

## Event Listener

The listener needs to be changed to implement the interface IWeakEventListener. This interface defines the method ReceiveWeakEvent that is called from the weak event manager when the event arrives. The method implementation acts as a proxy and in turn invokes the method NewCarIsHere (code file WeakEventsSample/Consumer.cs):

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

        public void NewCarIsHere(object sender, CarInfoEventArgs e)
        {
            Console.WriteLine("{0}: car {1} is new", name, e.Car);
        }

        bool IWeakEventListener.ReceiveWeakEvent(Type managerType, object sender,
            EventArgs e)
        {
            NewCarIsHere(sender, e as CarInfoEventArgs);
            return true;
        }
    }
}
```

Inside the Main method, where the publisher and listeners are connected, the connection is now made by using the static AddListener and RemoveListener methods from the WeakCarInfoEventManager class (code file WeakEventsSample/Program.cs):

```
static void Main()
{
    var dealer = new CarDealer();

    var michael = new Consumer("Michael");
    WeakCarInfoEventManager.AddListener(dealer, michael);

    dealer.NewCar("Mercedes");

    var sebastian = new Consumer("Sebastian");
    WeakCarInfoEventManager.AddListener(dealer, sebastian);

    dealer.NewCar("Ferrari");

    WeakCarInfoEventManager.RemoveListener(dealer, michael);

    dealer.NewCar("Red Bull Racing");
}
```

With this additional work of implementing the weak event pattern, the publisher and listeners are no longer strongly connected. When a listener is not referenced anymore, it can be garbage collected.

## Generic Weak Event Manager

.NET 4.5 has a new implementation of a weak event manager. The generic class WeakEventManager<TEventSource, TEventArgs> derives from the base class WeakEventManager and makes dealing with weak events a lot easier. Using this class it's no longer necessary to implement a custom weak event manager class for every event, nor is it necessary that the consumer implements the interface IWeakEventsListener. All that is required is using the generic weak event manager on subscribing to the events.

The main program to subscribe to the events is now changed to use the generic WeakEventManager with the event source being the CarDealer type, and the event args that are passed with the event the CarInfoEventArgs type. The class defines the AddHandler method to subscribe to an event, and the RemoveHandler method to unsubscribe. Then the program works as before but with a lot less code:

```
var dealer = new CarDealer();

var michael = new Consumer("Michael");
```
