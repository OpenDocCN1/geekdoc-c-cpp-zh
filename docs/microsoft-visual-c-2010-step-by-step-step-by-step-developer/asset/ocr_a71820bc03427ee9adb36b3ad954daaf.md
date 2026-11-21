# Using Collection Initializers

The examples in the preceding subsections have shown you how to add individual elements to a collection by using the method most appropriate to that collection (Add for an ArrayList, Enqueue for a Queue, Push for a Stack, and so on). You can also initialize some collection types when you declare them, using a syntax similar to that supported by arrays. For example, the following statement creates and initializes the numbers ArrayList object shown earlier, demonstrating an alternative technique to repeatedly calling the Add method:

```
ArrayList numbers = new ArrayList(){10, 9, 8, 7, 7, 6, 5, 10, 4, 3, 2, 1};
```

Internally, the C# compiler actually converts this initialization to a series of calls to the Add method. Consequently, you can actually use this syntax only for collections that actually support the Add method. (The Stack and Queue classes do not.)

For more complex collections such as Hashtable that take key/value pairs, you can specify each key/value pair as an anonymous type in the initializer list, like this:

```
Hashtable ages = new Hashtable(){{"John", 44}, {"Diana", 45}, {"James", 17}, {"Francesca", 15}};
```

The first item in each pair is the key, and the second is the value.

# Comparing Arrays and Collections

Here's a summary of the important differences between arrays and collections:

+   An array declares the type of the elements that it holds, whereas a collection doesn't. This is because the collections store their elements as objects.

+   An array instance has a fixed size and cannot grow or shrink. A collection can dynamically resize itself as required.

+   An array can have more than one dimension. A collection is linear. However, the items in a collection can be collections themselves, so you can imitate a multidimensional array as a collection of collections.

# Using Collection Classes to Play Cards

In the next exercise, you will convert the card game you developed in the previous exercise to use collections rather than arrays.

Use collections to implement a card game

+   1. Return to the Cards project from the previous exercise.