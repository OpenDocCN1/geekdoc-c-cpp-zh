```
tree = tree.Insert(10);
Console.WriteLine(tree);
```

The output in this class has been written to provide some debugging information about the colors of nodes as well. Here it is:

[B [B [R Empty] 1 [R Empty]] 5 [B [R Empty] 10 [R [R Empty] 15 [R Empty]]]],

# ALTERNATIVES TO PERSISTENT DATA TYPES

This chapter has described immutable data and persistent types as a good solution to problems resulting from parallelization efforts. This is indeed a common scenario that leads developers to persistent data types. The APIs introduced by the types in this chapter also have a nicely functional feel about them, and the advantages in debugging and testing as well as general maintainability of persistent types are hard to describe in written text. It is strongly recommended that you try the approaches that were outlined because there's nothing like first-hand experience to understand how persistent types make many algorithms so much easier!

Nevertheless, the chapter shouldn't end without mentioning that for the purpose of parallelization there are other, mutable, collection types that can be considered. The .NET Framework, since the inclusion of the Parallel Extensions for .NET (short PFX) in version 4.0, contains a few such types. They can be found in the System.Collections.Concurrent namespace.

These types differ from collection types in old .NET versions because they implement thread safety in different ways. The history of this is actually interesting: in .NET 1.0, collections had the means to be thread-safe, through the Synchronized property. The pattern was not a good one, though, because it meant that the entire collection would always be locked whenever it was being accessed from one thread. .NET 2.0 introduced all sorts of new collection types, which were generically typed. This was a great success with developers, but the problem was that these types had been implemented without any support for thread-safety! In .NET 4.0, matters have finally improved, and the System.Collections.Concurrent namespace has a few collection types that are both thread-safe and generically typed, and they employ much cleverer algorithms for thread-safe than their .NET 1.0 counterparts, thereby reducing the overhead of using them.

Some of the new classes are thread-safe through locking, but they use more specialized access control mechanisms than the .NET 1.0 collections did. This subject was mentioned earlier; it means that the collections are optimized for specific use cases, which are detailed in Microsoft's documentation. You should understand how a given collection type performs synchronization before you use it, at least if your code is in any way performance sensitive.

There are currently two types of collections that use yet another mechanism for synchronization. They utilize a class called Interlocked (in the System.Threading namespace since old .NET 1.0 days), which can take advantage of certain CPU-level features of modern computers, to implement very basic operations on variables in a way that is atomic. The operations that can be performed in this manner are restricted to a certain set, including incrementing and decrementing values as well as changing a variable of basic type, like a pointer or an integer, from one value to another. On the basis of this functionality it is possible to implement so-called lock-less algorithms. This is another