# IMMUTABLE COLLECTIONS

If an object can change its state, it is hard to use it from multiple simultaneously running tasks. Synchronization is necessary with these collections. If an object cannot change state, it’s a lot easier to use it from multiple threads. An object that can’t change is an immutable object. Collections that cannot be changed are immutable collections.

> NOTE The topics of using multiple tasks and threads and programming with asynchronous methods are explained in detail in Chapter 15, “Asynchronous Programming,” and Chapter 21, “Tasks and Parallel Programming.”

Comparing read-only collections that have been discussed in the previous chapter with immutable collections, there’s a big difference: read-only collections make use of an interface to mutable collections. Using this interface, the collection cannot be changed. However, if someone still has a reference to the mutable collection, it still can be changed. With immutable collections, nobody can change this collection.

The ImmutableCollectionSample makes use of the following namespaces:

+   System
+   System.Collections.Generic
+   System.Collections.Immutable

Let’s start with a simple immutable string array. You can create the array with the static Create method as shown. The Create method is overloaded where other variants of this method allow passing any number of elements. Pay attention that two different types are used here: the non-generic ImmutableArray class with the static Create method and the generic ImmutableArray struct that is returned from the Create method. In the following code snippet an empty array is created (code file ImmutableCollectionSample/Program.cs):

```
ImmutableArray<string> a1 = ImmutableArray.Create<string>();
```

An empty array is not very useful. The ImmutableArray<T> type offers an Add method to add elements. However, contrary to other collection classes, the Add method does not change the immutable collection itself. Instead, a new immutable collection is returned. So, after the call of the Add method, a1 is still an empty collection, and a2 is an immutable collection with one element. The Add method returns the new immutable collection:

```
ImmutableArray<string> a2 = a1.Add("Williams");
```

With this, it is possible to use this API in a fluent way and invoke one Add method after the other. The variable a3 now references an immutable collection containing four elements:

```
ImmutableArray<string> a3 = a2.Add("Ferrari").Add("Mercedes").Add("Red Bull Racing");
```

With each of these stages using the immutable array, the complete collections are not copied with every step. Instead, the immutable types make use of shared state and only copy the collection when it’s necessary.

However, it’s even more efficient to first fill the collection and then make it an immutable array. When some manipulation needs to take place, you can again use a mutable collection. A builder class offered by the immutable types helps with that.