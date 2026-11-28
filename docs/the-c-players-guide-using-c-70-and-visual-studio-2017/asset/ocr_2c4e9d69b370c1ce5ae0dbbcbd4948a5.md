Remember that partial methods are optionally implemented. That means that the following code will *also* compile:

```
public partial class SomeClass
{
    partial void Log(string message);
}

public partial class SomeClass
{
    // Intentionally missing implementation of Log.
    public void DoStuff()
    {
        Log("I did stuff."); // But invoking the partial method anyway.
    }
}
```

Does that seem weird? It probably should. At least a little.

What if it is never implemented, but gets called somewhere, like in the code above? What happens then?

This is where the purpose of partial methods comes into play: if a partial method is not implemented, then it gets cut out at compile time. Any place that invokes it is skipped by the compiler. Flat out removed.

The purposes for this are rather limited. It requires a scenario in which parts of the class are defined by one thing (typically some auto-generated partial code from Visual Studio) and wants to be able to expect certain methods are available to call, but where it doesn't want another thing (typically you, the programmer) to be *required* to implement it. You will rarely encounter the need for a partial method, and virtually never need to write both pieces of the partial method.

# C# Does Not Support Multiple Inheritance

Some object-oriented programming languages (C++, for example) allowed you to choose more than one base class to derive from. There are some benefits to this, because it allows one type of object to have an *is-a* relationship with more than one other type. For example, you could have a **PocketKnife** class that is a **Knife** and is-a-really-crappy **Saw**, among other things.

Unfortunately, having multiple inheritance complicates things, and leads to situations where it is ambiguous how the class should behave. Because of this, C# does not allow multiple inheritance. You must pick only one base class.

You can sometimes mimic multiple inheritance by using interfaces, which we'll talk about in Chapter 24.

> **Try It Out!**
> Inheritance Quiz. Answer the following questions to check your understanding. When you're done, check your answers against the ones below. If you missed something, go back and review the section that talks about it.
> 
> 1. **True/False.** A derived class adds functionality on to a base class.
> 2. **True/False.** Everything that is in a base class can be accessed by the derived class.
> 3. **True/False.** Structs support inheritance.
> 4. **True/False.** All classes are derived from the **object** class.
> 5. **True/False.** A class can be a derived class and a base class at the same time.
> 6. **True/False.** You can prevent a class from being used as a base class.

Answers: (1) True. (2) False. Not private members. (3) False. (4) True. (5) True. (6) True.