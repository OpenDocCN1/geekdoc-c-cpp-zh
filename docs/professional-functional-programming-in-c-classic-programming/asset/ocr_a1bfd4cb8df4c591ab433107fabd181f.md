having wasted time is something they want to avoid at all cost. They are certainly not always successful, but the attitude is a healthy one for a programmer.

Laziness (well, within the terms described here) makes a programmer write better programs. Perhaps surprisingly, computer languages employ laziness themselves to prevent doing things that aren't really required at a particular point in time.

Chapter 9 contains a lot of information on execution strategies, and how laziness can be applied in C# in all kinds of situations. But one particular kind of laziness has been embedded not just in C#, but in the entire .NET Framework from the beginning: it's the idea of lazy enumeration, and it is at the core of .NET collection and sequence classes. Since .NET 3.5 and C# 3.0, with the advent of Language-Integrated Query (LINQ), lazy enumeration has gained even more significance because of LINQ to Objects, the in-memory subsystem of LINQ, is based heavily on that approach.

Lazy enumeration is an iteration approach, which has at its core the idea that data should be fetched only when it is actually needed. This allows any algorithm to be as efficient as possible, while retaining the flexibility to retrieve as much data as necessary without any overhead.

# ENUMERATING THINGS WITH .NET

The basis of .NET collection types is an interface called IEnumerable. Newer classes (all those introduced since .NET 2.0) are based on the generic IEnumerable<T> instead, but for the purposes of this description, the untyped basic IEnumerable shall suffice. All collection classes implement IEnumerable, but sometimes classes that implement only this interface are called sequences instead of collections. As you will see, IEnumerable only requires extremely basic functionality. Here's the interface declaration itself:

```
public interface IEnumerable {
    IEnumerator GetEnumerator();
}
```

The only thing the interface IEnumerable actually allows you to do is to query another interface (IEnumerator) from a class. Here's the declaration of IEnumerator:

```
public interface IEnumerator {
    object Current { get; }
    bool MoveNext();
    void Reset();
}
```

Imagine a list object that implements IEnumerable. When GetEnumerator is called, the object returns an implementation of IEnumerator. That implementation allows iteration over the elements of the list. Call Reset to get to the start, get to the object in the current position using the Current property, and then call MoveNext and evaluate its return value to see if there are more elements. Extremely simple, really, but very powerful.

As far as this description goes, the system sounds quite clean. Unfortunately the C# compiler muddies the waters a little bit by implementing some trickery, so that a class like the following