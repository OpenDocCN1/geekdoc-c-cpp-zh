# The Interface Segregation Principle

There's an aspect of coding that I find particularly annoying—being forced to write code that I don't really need. You might say that you *should* not write any code that you don't need. There are situations, however, in which this is necessary. When? For sure, when the code ignores the Interface Segregation principle.

The principle is so simple that it seems like merely common sense. It says that client components should not be forced to depend upon interfaces that they do not use. More precisely, components should not be forced to implement members of interfaces (or base classes) that they don't plan to use.

There's nothing bad in a client that provides a void implementation of a particular interface method or that just throws if invoked. Sometimes this happens simply because the client deliberately intends to provide a partial implementation; sometimes, however, it happens because the interface is poorly designed. Fat interfaces are a bad thing. The Single Responsibility principle should hold true for interfaces also.

# Interface Segregation Canonical Example

The classic scenario to examine to start thinking about interface segregation is the definition of a door. If you're asked to simply define a door, you would probably come up with an interface with just a couple of *Lock* and *Unlock* methods and perhaps a Boolean property *IsDoorOpen*. However, if you know that you also need to deal with timed doors that sound an alarm if left open for too long, you might arrange something like this:

```
public interface IDoor
{
    void Lock();
    void Unlock();
    Boolean IsDoorOpen { get; }

    Int32 OpenTimeout { get; set; }
    event EventHandler DoorOpenForTooLong;
}
```

The apparent plus of this design is that it gives you just one interface that can serve up both scenarios: timed and regular doors. This is an apparent benefit because it forces you to have two extra members on any class that implements the interface: the event *DoorOpenForTooLong* and the timeout property. Why on earth should you have these members where they aren't needed?