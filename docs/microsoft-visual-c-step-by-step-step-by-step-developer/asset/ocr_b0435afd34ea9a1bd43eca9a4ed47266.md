# Using collections

After completing this chapter, you will be able to:

+   - Explain the functionality provided in the different collection classes available with .NET and understand how to use them.
+   - Use collection initializers to populate collections.
+   - Search through collections to find matching data.
+   - Understand the differences between collections and arrays.

Chapter 10, “Using arrays,” introduced arrays for holding sets of data. Arrays are very useful in this respect, but they have drawbacks. Arrays provide only limited functionality; for example, it’s not easy to increase or reduce the size of an array, and neither is it a simple matter to sort the data held in an array. Also, arrays only really provide a single means of accessing data: by using an integer index. If your application needs to use some other mechanism to store and retrieve data, such as the first-in, first-out queue mechanism described in Chapter 17, “Introducing generics,” arrays might not be the most suitable data structure. This is where collections can prove useful.

# What are collection classes?

Microsoft .NET provides several classes that collect elements together such that an application can access the elements in specialized ways. These are the collection classes mentioned in Chapter 17, and they live in the System.Collections.Generic namespace.

As the namespace implies, these collections are generic types; they expect you to provide a type parameter indicating the kind of data that your application will store in them. Each collection class is optimized for a particular form of data storage and access, and each provides specialized methods that support this functionality. For example, the Stack<T> class implements a last-in, first-out model, where you add an item to the top of the stack by using the Push method, and you take an item from the top of the stack by using the Pop method. The Pop method always retrieves the most recently pushed item and removes it from the stack. In contrast, the Queue<T> type provides the Enqueue and Dequeue methods described in Chapter 17. The Enqueue method adds an item to the queue, while the Dequeue method retrieves items from the queue in the same order, implementing a first-in, first-out model. A variety of other collection classes are also available; the following table summarizes the most commonly used ones.