Indexers can be very powerful, and allow us to make indexing or data access look more natural when working with our own custom made types. Like with operator overloading, we should take advantage of it when it makes sense, but be cautious about overusing it.

+   **Try It Out!**
+   **Creating a Dictionary**. Create a class that is a dictionary, storing words (as a **string**) and their definition (also as a **string**). Use an indexer to allow users of the dictionary to add, modify, and retrieve definitions for words.
+   You should be able to add a word like this: `dictionary["apple"] = "A particularly delicious pomaceous fruit of the genus Malus."`;
+   You should be able to change a definition by reusing the same “key” word: `dictionary["apple"] = "A fruit of the genus Malus that often times rots and is no longer delicious."`;
+   You should also be able to retrieve a definition using the indexer: `string definitionOfApple = dictionary["apple"]`;
+   Note that the .NET Platform already defines a **Dictionary** class, which uses generics and in the real world could be used to do what we’re trying to do here, plus a whole lot more. But we’re trying to get the hang of indexers here, so don’t use that class while doing this challenge.

# Index Initializer Syntax

We’ve talked throughout this book about a lot of ways to initialize things. In Chapter 18 we introduced the simple constructor, where you pass in parameters to get things set up (new Vector(10, -5)), there’s object initializer syntax (Chapter 19) that additionally lets you assign values to the object’s properties on the same line at the same time (new Vector () { X = 10, Y = -5}), there’s collection initializer syntax that is used for setting up an array (Chapter 13) or a collection (Chapter 25) (new Vector[] { new Vector(0, 0), new Vector(10, 5), new Vector(-2, -8)}) and now we’ll introduce one final option.

If a class defines an indexer, you can use index initializer syntax (or an index initializer). Going off of the *Try It Out!* problem above, with your own custom dictionary class, you could fill it up like this:

```
Dictionary dictionary = new Dictionary()
{
	["apple"] = "A particularly delicious pomaceous fruit of the genus Malus.",
	["broccoli"] = "The 7th most flavorless vegetable on the planet."
	// ...
};
```

This gets translated into direct use of the indexer, so the above code could be written like the code below without using index initializer syntax:

```
Dictionary dictionary = new Dictionary();
dictionary["apple"] = "A particularly delicious pomaceous fruit of the genus Malus.";
dictionary["broccoli"] = "The 7th most flavorless vegetable on the planet."
// ...
```

Because index initializer syntax can be used any time the type defines an indexer, and because lots of classes define indexers, there can be quite a few places this can be used. Sometimes index initializer syntax is more readable, while other times it’s not. Choose the option that is most readable.