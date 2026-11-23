and full properties. With events, the add and remove keywords are used to add and remove a handler to the delegate:

```
private delegate EventHandler<CarInfoEventArgs> NewCarInfo;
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

> NOTE The long notation to define events is useful if more needs to be done than just adding and removing the event handler, such as adding synchronization for multiple thread access. The WPF controls make use of the long notation to add bubbling and tunneling functionality with the events. You can read more about event bubbling and tunneling events in Chapter 29, “Core XAML.”

The class CarDealer fires the event in the method RaiseNewCarInfo. Using the delegate NewCarInfo with brackets invokes all the handlers that are subscribed to the event. Remember, as shown with multicast delegates, the order of the methods invoked is not guaranteed. To have more control over calling the handler methods you can use the delegate class method GetInvocationList to access every item in the delegate list and invoke each on its own, as shown earlier.

Before firing the event, it is necessary to check whether the delegate NewCarInfo is not null. If no one subscribed, the delegate is null:

```
protected virtual void RaiseNewCarInfo(string car)
{
    var newCarInfo = NewCarInfo;
    if (newCarInfo != null)
    {
        newCarInfo(this, new CarInfoEventArgs(car));
    }
}
```

# Event Listener

The class Consumer is used as the event listener. This class subscribes to the event of the CarDealer and defines the method NewCarIsHere that in turn fulfills the requirements of the EventHandler<CarInfoEventArgs> delegate with parameters of type object and CarInfoEventArgs (code file EventsSample/Consumer.cs):

```
using System;
namespace Wrox.ProCSharp.Delegates
{
    public class Consumer
    {
```