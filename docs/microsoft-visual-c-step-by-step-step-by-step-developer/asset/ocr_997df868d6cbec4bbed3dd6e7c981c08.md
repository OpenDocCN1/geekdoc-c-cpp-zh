# Handling binary data and using indexers

After completing this chapter, you will be able to:

+   - Explain the purpose of indexers and create and use indexers to encapsulate logical array-like access to an object.
+   - Control read and write access to indexers by declaring accessors.
+   - Create interfaces that declare indexers.
+   - Implement indexers in structures and classes that inherit from interfaces.

Chapter 15, "Implementing properties to access fields," described how to implement and use properties as a means of providing controlled access to the fields in a class. Properties are useful for mirroring fields that contain a single value. However, indexers are invaluable if you want to provide access to items that contain multiple values, and to do so by using a natural and familiar syntax.

# What is an indexer?

You can think of an indexer as a smart array, in much the same way that you can think of a property as a smart field. Whereas a property encapsulates a single value in a class, an indexer encapsulates a set of values. The syntax that you use for an indexer is the same as the syntax that you use for an array.

The best way to understand indexers is to work through an example. First, you’ll consider a problem and examine a solution that doesn’t use indexers. Then you’ll work through the same problem and look at a better solution that does use indexers. The problem concerns integers, or more precisely, the int type. The example uses C# integers to store and to query data stored as binary data, so it helps to understand how you can use the integer types in C# to store and manipulate binary values. We’ll discuss this first.