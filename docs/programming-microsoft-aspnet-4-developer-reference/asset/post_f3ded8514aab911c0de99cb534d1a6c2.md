
This code works fine if a real Rectangle is passed, but it violates the assertion if a Square is passed. The easiest way to fix it—the workaround that increases viscosity—is simply the following:

```
public void Process(Rectangle rect)
{
    if (rect is Rectangle)
    {
        rect.Width = 100;
        rect.Height = 2 * rect.Width;
        Debug.Assert(rect.Height == 2 * rect.Width);
    }
    else
    {
        ...
    }
}
```

The real problem you have here, instead, is an incorrect definition of inheritance rules. Square can't be derived from Rectangle because it is not expected to be able to do at least all the things that the base class does.

## Substitution Principle Real-World Considerations

Liskov's principle can be difficult to grasp for many developers. An easier way to explain it is the following: each derived class should expect no more than the parent and provide no less than the parent.

This means, for example, that you break the principle if a virtual member ends up using a private member of the class. Likewise, you break the principle if a derived class adds more preconditions to a virtual method.

Liskov's principle isn't meant to portray inheritance—a pillar of OOP—in a bad light. Quite the reverse, it calls your attention to a safe use of virtual members. If you derive and just add new features, you're absolutely safe. If you don't have virtual members, you're absolutely safe. If you have virtuals and actually override them in derived class, you should pay additional attention.

> Note. In .NET 4, you have the Code Contracts API to express preconditions, postconditions, and invariants around your classes. A precondition is simply an IF in a method that executes at the very beginning of the code. If you use this API to express preconditions for the methods of a class, and happen to add preconditions to an overridden method of a class, you get a warning (not an error) from the C# compiler.

## The Interface Segregation Principle

There's an aspect of coding that I find particularly annoying—being forced to write code that I don't really need. You might say that you *should* not write any code that you don't need. There are situations, however, in which this is necessary. When? For sure, when the code ignores the Interface Segregation principle.

The principle is so simple that it seems like merely common sense. It says that client components should not be forced to depend upon interfaces that they do not use. More precisely, components should not be forced to implement members of interfaces (or base classes) that they don't plan to use.

There's nothing bad in a client that provides a void implementation of a particular interface method or that just throws if invoked. Sometimes this happens simply because the client deliberately intends to provide a partial implementation; sometimes, however, it happens because the interface is poorly designed. Fat interfaces are a bad thing. The Single Responsibility principle should hold true for interfaces also.

## Interface Segregation Canonical Example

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

## Interface Segregation Real-World Considerations

Note also that code that is not strictly needed can't be ignored after it is compiled. In other words, any code that gets compiled does count, regardless of whether or not it was necessary when you designed your classes. Because it's there, it can influence the application, it must be tested, it must be debugged, and it must be maintained. Quite paradoxically, because it's there it can even represent a constraint and limit further necessary improvements!

The natural solution is to use slimmer interfaces. The IDoor interface should be split into two smaller and much more specific interfaces—say IDoor and ITimedDoor:

```
public interface IDoor
{
    void Lock();
    void Unlock();
    Boolean IsDoorOpen { get; }
}
```

```
public interface ITimedDoor
{
    Int32 OpenTimeout { get; set; }
    event EventHandler DoorOpenForTooLong;
}
```

Now if you need to create RegularDoor and TimedDoor classes, you proceed as shown here:

```
public class RegularDoor : IDoor
{
    ...
}
public class TimedDoor : IDoor, ITimedDoor
{
    ...
}
```

Unlike classes, interfaces can be easily summed up; so there's really no reason to have fat interfaces any more.

## The Dependency Inversion Principle

I consider Dependency Inversion to be the most important of the five SOLID principles. You don't need it in every class and method that you write, but if you miss it where you need it, well, you're in serious trouble. Take a look at Figure 13-1.

![](img/d5885b58b7e505fdf2c39c12f41dce6f_603_0.png)

FIGURE 13-1 Hard to change blocks in software architecture.

I'm not sure the idea behind this figure is completely original, and I don't even know if there's anybody I should thank for that. For sure, I remember having seen it somewhere, likely at some software conference somewhere in the world. Then I simply revised the idea and made it mine.

So you have built the architecture of your system by simply composing parts. What if, at some point during development, you need to replace or significantly modify one of the building blocks? As the graphics attempts to show, it might be hard to change some of the building blocks that form the skeleton of the system. Dependency inversion is simply aimed at making this difficult task simpler and less expensive.

The principle says that every high-level module should always depend on abstractions of lower level modules. This is just a reformulation of the concept of interface-based programming.

## Dependency Inversion Canonical Example

The idea behind Dependency Inversion doesn't need a complex scenario to be effectively illustrated. Just imagine a method that reads bytes from a stream and writes them out to some buffer.

```
void Copy()
{
    Byte byte;
    while(byte = ReadFromStream())
        WriteToBuffer(byte);
}
```

The pseudocode just shown depends on two lower level modules: the reader and writer. According to the principle, we should then abstract the dependencies to interfaces—say, IReader and IWriter. The method can be rewritten as follows:

```
void Copy()
{
    Byte byte;
    IReader reader;
    IWriter writer;

    while(byte = reader.Read())
        writer.Write(byte);
}
```

Who really does provide instances of the reader and writer modules? That's the principle, or the general law; to actually solve the issue, you need some further specification. In other words, you need a pattern.

The first pattern used to apply the Dependency Inversion principle is Service Locator pattern, which can be summarized as follows:

```
void Copy()
{
    Byte byte;
    var reader = ServiceLocator.GetService<IReader>();
    var writer = ServiceLocator.GetService<IWriter>();

    while(byte = reader.Read())
        writer.Write(byte);
}
```

You use a centralized component that locates and returns an instance to use whenever the specified abstraction is requested. The service locator operates while embedded in the code that it serves. You can say that it looks for services, but it is not a service itself. Most of the time, you use this pattern when you have some legacy code that you need to make easier to extend that is hard to redesign in a different way—for example, in a way that uses dependency injection.

A better alternative is to use Dependency Injection (or inversion of control). The resulting code looks like this:

```
void Copy(IReader reader, IWriter writer)
{
    Byte byte;

    while(byte = reader.Read())
        writer.Write(byte);
}
```
