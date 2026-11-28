
You don't need to override virtual methods, you're just allowed to. And if a class has more than one virtual method, you can override some and not others.

Naturally, you can make any number of derived classes that do things their own way:

```
class RbsSearchEngine : SearchEngine
{
    public override string[] Search(string findThis)
    {
        return new string[] {
            "I found something.", // Thanks EDI
            "I found this for you." // Thanks SIRI
        };
    }
}
```

Here's where it gets interesting. Because our derived classes RbsSearchEngine and GoogleSearch are inherited from the SearchEngine class, we can use them anywhere a SearchEngine object is required:

```
SearchEngine searchEngine1 = new SearchEngine(); // The plain old original one.
SearchEngine searchEngine2 = new GoogleSearch();
SearchEngine searchEngine3 = new RbsSearchEngine();
```

But now we can use that Search method, and depending on the actual type, the various implementations will be called:

```
string[] defaultResults = searchEngine1.Search("hello");
string[] googleResults = searchEngine2.Search("hello");
string[] rbsResults = searchEngine3.Search("hello");
```

We'll get different results for each of these methods, because a default implementation of the method but the GoogleSearch and RbsSearchEngine 'alter the deal' and override the original implementation, swapping it out for their own. The CLR is smart enough to know which method to use at the right time.

This type of setup, where calling the same method signature results in different methods actually being executed, is the crux of polymorphism. Polymorphism means 'many forms,' and in this situation, we can see that calling the same method results in different behaviors or forms.

## Revisiting the 'base' Keyword

Last chapter, when we looked at creating constructors in a derived class, we saw the base keyword, which lets us access the constructors from the base class. We can also use the base keyword elsewhere to access non-private things from the base class, including its methods and properties.

While most of the time, you can directly access things in the base class without actually needing to use the base keyword, when you override a method, you'll be able to use the base keyword to still get access to the original implementation of the method.

This is convenient for the cases in which you want to override a method by doing everything the old method did, and then a little more. For example:

```
public override string[] Search(string findThis)
{
    // calls the version in the base class.
    string[] originalResults = base.Search(findThis);

    if(originalResults.Length == 0)
        Console.WriteLine("There are no results.");
} return originalResults;
```

### Abstract Base Classes

Let's go back to our SearchEngine example. The SearchEngine class indicates that any and every SearchEngine type object has the ability to search. But looking back at our code, our base SearchEngine class didn't do anything intelligent. We provided a dummy implementation that didn't do anything besides waste time writing useless code.

In cases like this, instead of providing a dummy implementation, we have an option to provide no implementation whatsoever. With no implementation or body for a method, the method in question becomes abstract.

To accomplish this in code, we need to add the keyword abstract to our class, as well as to any methods that we wish to keep unimplemented in the base class:

```
public abstract class SearchEngine
{
    public abstract string[] Search(string findThis);
}
```

When a class is abstract, it is allowed to include abstract methods. Abstract methods cannot go inside of regular, non-abstract classes. When a class is marked abstract, you can't create any instances of that class directly. Instead, you need to create an instance of a derived class that isn't abstract.

So with the code above, you won't be able to actually create an instance of SearchEngine. Instead, you'd need to create an instance of one of the derived classes, like GoogleSearch or RbsSearchEngine.

In the code above, you can also see that the method is marked with abstract as well. In this case, the method doesn't need a method body, and isn't even allowed to have one. Instead of providing an implementation in curly braces below it, you simply put a semicolon at the end of the line.

Abstract classes can also have as many virtual or normal methods as you want.

In a derived class, to provide an implementation for an abstract method, you use the override keyword in the exact same way as we did with virtual methods.

### The 'new' Keyword with Methods

There's one other topic that a lot of people seem to get tangled up with all of this override and virtual stuff, and that is putting the new keyword on a method.

You are allowed to use the new keyword on a method like this:

```
public new string[] Search(string findThis)
{
    //... 
}
```

When you use the new keyword like this, what you are saying is, "I'm making a brand new method in the derived class that has absolutely nothing to do with any methods by the same name in the base class." In this example, this Search method is completely unrelated to the Search method in the SearchEngine class.

This is usually a bad idea because it means that you now have two unrelated methods with the same name and same signature. This name conflict can be resolved, but it is best to just avoid it altogether.

People often get this **new** keyword confused with overriding virtual and abstract methods for two reasons. One, it looks similar. The **new** keyword here gets used in the exact same way as **override**. Second, if you forget to put anything in at all (**new** or **override**) when you use the same method signature, you'll get a compiler warning that tells you to add the **new** or **override** keyword. (Or in some cases, it only mentions the **new** keyword.) People see the warning and think, "Hmm… I guess I should add the **new** keyword to get the warning to go away."

The bottom line is, you rarely want to use the **new** keyword. It's just not what you're looking for. If you really are trying to make a new unrelated method, consider using a different name instead.

![](img/ddddba3d039d43c8e99a6f6b423dd855_180_0.png)

**Answers:** (1) True. (2) True. (3) False. (4) False. (5) True. (6) True. (7) True. (8) False.

### Interfaces

- **In a Nutshell**
- Interfaces define the things that something makes available to the outside world.
- Interfaces in C# define a set of methods, properties, events, and indexers that any class that uses the interface are required to provide.
- Interfaces are built in way that looks like classes or structs: `public interface InterfaceName { /* Define members in here. */ }`
- Members of an interface are implicitly `public` and `abstract`, and are required to be so.
- A class indicates that it implements an interface in the same way it shows it has a base class: `public class AwesomeClass : InterfaceName { /* Implementation Here */ }`
- You can implement multiple interfaces at the same time. You can also implement interfaces and declare a base class at the same time.

In this chapter, we'll cover a feature of C# called an interface, which outlines certain things that something provides. Interfaces are a fairly straightforward concept compared to some of the things we've been looking at in the last few chapters. We'll outline what an interface does, how to create one, and how to set up a class or struct to use one.

### What is an Interface?

At a conceptual level, an interface is basically just the boundary it shares with the outside world. Your TV, for instance, probably has several buttons on it (and if it is really old, maybe even a dial or two). Each of these things allows the outside world to interact with it. That's its interface.

Interfaces are everywhere in the real world. They point out to users of the object how it can be used or controlled and also provides feedback on its current status. A couple of examples are in order here.

Cars (all vehicles in general) have a specific interface that they present to their users (the driver). While there are some nuances and details that we'll skip over, the key components are a steering wheel, a gas pedal, and a brake pedal. A car will also provide certain bits of feedback information to the driver on the dashboard, including the vehicle's ground speed and engine speed, as well as its fuel level.
