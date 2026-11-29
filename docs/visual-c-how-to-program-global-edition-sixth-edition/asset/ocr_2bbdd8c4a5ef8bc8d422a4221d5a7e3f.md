# 21.7 C# 6 Dictionary Initializers and Collection Initializers

C# supports two new features with respect to initializing collections—index initializers and using collection initializers with collections that have an Add extension method.

# C# 6 Index Initializers

Prior to C# 6, you could use a fully braced collection initializer to initialize a Dictionary’s key-value pairs. For example, if you have a Dictionary<string, int> named toolInventory, you could create and initialize it as follows:

```
var toolInventory = new Dictionary<string, int>{
    {"Hammer", 13},
    {"Saw", 17},
    {"Screwdriver", 7}
};
```

This is shorthand for creating the Dictionary then using its Add method to add each key-value pairs.

C# 6 introduces the index initializers, which enable you to clearly indicate the key and the value in each key-value pair as follows:

```
var toolInventory = new Dictionary<string, int>{
    ["Hammer"] = 13,
    ["Saw"] = 17,
    ["Screwdriver"] = 7
};
```

# C# 6 Collection Initializers Now Support Collections with Add Extension Methods

Prior to C# 6, any collection that defined an Add instance method could be initialized with a collection initializer. As of C# 6, the compiler also supports collection initializers for any collection that has an Add extension method.

# 21.8 Delegates

In Section 14.3.3, we introduced the concept of a delegate—an object that holds a reference to a method.1 You can call a method through a variable of a delegate type—thus delegating the referenced method the responsibility of performing a task. Delegates also allow you to pass methods to and from other methods. We introduced delegates in the context of GUI event handlers, but they’re used in many areas of the .NET Framework. For example, in Chapter 9, we introduced LINQ query syntax. The compiler converts such LINQ queries into calls to extension methods—many of which have delegate parameters. Figure 21.6 defines and uses a delegate type. In Section 21.11, we’ll use delegates in the context of LINQ extension methods.