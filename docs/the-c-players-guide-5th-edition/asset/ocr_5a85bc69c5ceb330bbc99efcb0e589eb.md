# EVENT LEAKS

As we saw in Level 14, the garbage collector is usually great at cleaning up heap objects when they are no longer usable. Any object that is referenced by another will stay alive. That has consequences for events. The delegate backing an event will hold a reference to any object subscribed to it. That means an object can survive even if the only thing hanging on to it is an event subscription. Usually, something is meant to be alive, something besides an event will also have a reference to it. If an object is accidentally surviving because of an event subscription alone, it is called an event leak or an event memory leak.

When an object is at the end of its life, it must unsubscribe from any events it is subscribed to, or it will not be garbage collected. (At least not until the object with the event dies as well.)

There are a lot of ways to approach this. One way—a rather poor way—is to ignore it. It only truly matters if you begin running out of memory or if all the excess event handling makes your program run slow. For tiny, short-lived programs, it may not present a big problem. It is safer to handle it, but sometimes the cost of getting it right is not worth the trouble.

A common solution is to make a Cleanup method (or pick your favorite name) that unsubscribes from any previously subscribed events. When it is time for the object to die, call the Cleanup method.

A slight variation on that idea is to name that method Dispose and make your object implement IDisposable. This is a topic covered in a bit more depth in Level 47. Several C# mechanisms will automatically call such a Dispose method, but you are still on the hook to call it yourself in other situations.

# EVENTHANDLER AND FRIENDS

Using the various Action delegates with events is common, but another common choice is EventHandler (System namespace), which is defined approximately like this:

```
public delegate void EventHandler(object sender, EventArgs e);
```

It has two arguments. sender is the source of the event. This parameter makes it easy for subscribers to hook up their handler to many source objects while still telling which one raised the event. EventArgs provides additional data about the event. Strictly speaking, EventArgs does almost nothing. The only thing it defines beyond object is a static EventArgs.Empty object to be used when there is no meaningful additional data for the event. However, EventArgs is intended to be used as the base class for more specialized classes. Classes derived from EventArgs can include other data relevant to an event.

Alternatively, EventHandler<TEventArgs> is a generic delegate that allows you to require a specific EventArgs-derived class. If you always expect a specific EventArgs-based class, this will ensure you get the types right.

To use this, start by defining your own class derived from EventArgs. For example:

```
public class ExplosionEventArgs : EventArgs
{
    public Point Location { get; }
    public ExplosionEventArgs(Point location) => Location = location;
}
```

Change your event to use this new class: